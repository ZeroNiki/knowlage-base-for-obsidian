---
title: "Стенд kubeadm с Cilium и proxy"
aliases:
  - Отчёт о построении кластера
tags:
  - area/devops
  - topic/kubernetes
  - topic/vagrant
  - topic/cilium
  - topic/gateway-api
type: howto
status: draft
created: 2026-11-01
updated: 2026-11-01
---

# Стенд kubeadm с Cilium и proxy

> [!abstract] Кратко
> Отчёт о лабораторном стенде: четыре ВМ на Vagrant + libvirt. Кластер kubeadm из master и worker, CNI Cilium без kube-proxy, приложения публикуются через Gateway API, внешний IP выдают LB-IPAM и L2 Announcements. Перед кластером отдельная ВМ с nginx (L4 proxy, маршрутизация по SNI), рядом ВМ с объектным хранилищем RustFS, а в кластере работает Go API к нему. Что хотел, что сделал, что сломалось и что осталось.

---

## 1. Цель

Собрать руками путь трафика «клиент → proxy → кластер → под» и разобрать каждое звено. Vagrantfile только готовит ОС, а `kubeadm init/join`, Cilium и nginx делаю руками.

## 2. Топология

```mermaid
flowchart LR
    H["Хост NixOS<br/>192.168.56.1"] -->|":80 / :443"| P["proxy 192.168.56.12<br/>nginx stream<br/>SNI → куда"]
    P -->|"app / rustfs-test .lab.local<br/>TCP как есть"| VIP(("VIP 192.168.56.100<br/>L2: отвечает worker"))
    P -->|"s3 / s3-console .lab.local<br/>TLS снят на proxy"| RF["rustfs 192.168.56.13<br/>RustFS :9000 / :9001"]
    VIP --> GW["Gateway main-gw<br/>cilium-envoy"]
    GW -->|"app.lab.local"| SVC["demo-svc → pods demo"]
    GW -->|"rustfs-test.lab.local"| API["rustfs-test-svc → pods Go API"]
    API -->|"HTTP :9000 напрямую"| RF
    subgraph K8s["kubeadm-кластер"]
        M["master 192.168.56.10<br/>control plane"]
        W["worker 192.168.56.11"]
        VIP
        GW
        SVC
        API
    end
```

| ВМ | IP (`eth1`, сеть `k8s-lab`) | CPU / RAM | Роль |
|---|---|---|---|
| master | 192.168.56.10 | 2 / 3 GB | control plane, `cilium-agent`, `cilium-envoy` |
| worker | 192.168.56.11 | 2 / 2 GB | нагрузка, сейчас держит L2-lease VIP |
| proxy | 192.168.56.12 | 1 / 1 GB | nginx `stream`, точка входа снаружи, маршрутизация по SNI |
| rustfs | 192.168.56.13 | 1 / 1 GB | RustFS 1.0.4 (SNSD): [[RustFS на стенде — установка и настройка]] |

| Домен (все → proxy) | Куда ведёт | TLS завершает |
|---|---|---|
| `app.lab.local` | Gateway → `demo-svc` | Envoy в кластере |
| `rustfs-test.lab.local` | Gateway → Go API | Envoy в кластере |
| `s3.lab.local` | RustFS :9000 | nginx на proxy |
| `s3-console.lab.local` | RustFS :9001 | nginx на proxy |

| Сеть | CIDR |
|---|---|
| ВМ (private network) | 192.168.56.0/24 |
| Служебная сеть Vagrant (`eth0`, DHCP, NAT) | 192.168.121.0/24 |
| Pod CIDR (Cilium cluster-pool) | 10.244.0.0/16 |
| Service CIDR | 10.96.0.0/12 |
| LB-пул | 192.168.56.100–110 |

Box `generic/ubuntu2204`, Kubernetes `v1.34.13`, containerd `2.2.1`, Cilium `1.20.4`, Gateway API CRD `v1.6.3`, nginx `1.18.0`.

## 3. Репозиторий и Vagrantfile

Репозиторий: `~/Documents/Training/infra`, ветка `main`, без remote.

| Коммит | Дата | Что внесено |
|---|---|---|
| `d15c58c` First | 2026-10-31 | `Vagrantfile`, `scripts/common.sh`, `scripts/k8s.sh`, `scripts/proxy.sh` |
| `78f96d8` FIX: setting up networking | 2026-10-31 | `DNSSEC=no` в `common.sh` |
| `c0c9068` Add nginx proxy | 2026-11-01 | `nginx/nginx.conf` |
| `9c613b7` Update CA | 2026-11-01 | provisioner terminfo в `Vagrantfile`, `scripts/xterm-ghostty.terminfo`, `lab-pki/`, `rustfs-api/`, `.vagrant/` |
| `2e6a504` Add dockerfile and script for building | 2026-11-01 | `rustfs-api/Dockerfile`, `.dockerignore`, `build-push.sh` |
| не закоммичено | | нода `rustfs` в `Vagrantfile`, `rustfs-api/manifests/` |

| Путь | Что там |
|---|---|
| `Vagrantfile`, `scripts/` | подготовка ВМ (таблица ниже) |
| `nginx/nginx.conf` | конфиг proxy. **Устаревшая копия**: в ней нет `events {}`, `user` и SNI-маршрутизации, а в `load_module module/...` опечатка (нужно `modules/`). Рабочая версия на ВМ: [[nginx stream proxy перед Gateway]] |
| `lab-pki/` | CA и сертификат `*.lab.local`: [[TLS для Gateway API со своим CA]] |
| `rustfs-api/` | Go API для RustFS и его манифесты: [[Go API для RustFS]] |

> [!warning] В коммит `9c613b7` попали секреты
> `lab-pki/ca.key`, `lab-pki/tls.key` и SSH-ключи ВМ `.vagrant/machines/*/libvirt/private_key`. Файла `.gitignore` в корне нет. Remote нет, поэтому ключи никуда не ушли, но они останутся в истории, пока её не перепишут.

| Скрипт | Ноды | Что делает |
|---|---|---|
| `scripts/common.sh` | все | `DNSSEC=no` для resolved, базовые пакеты, `/etc/hosts` |
| `scripts/k8s.sh` | master, worker | swap off, `overlay` / `br_netfilter`, sysctl, containerd с `SystemdCgroup = true`, kubelet/kubeadm/kubectl `1.34` + `apt-mark hold`, `--node-ip` |
| `scripts/proxy.sh` | proxy | `curl`, `netcat`. nginx не ставится |
| (нет скрипта, роль `storage`) | rustfs | только общие шаги. RustFS ставится вручную |
| provisioner `terminfo` | все | описание терминала `xterm-ghostty` в `/etc/terminfo` |

## 4. Порядок сборки

1. `vagrant up`
2. Control plane: `kubeadm init --apiserver-advertise-address=192.168.56.10 --control-plane-endpoint=192.168.56.10 --skip-phases=addon/kube-proxy`, затем `kubeadm join` на worker.
3. Cilium и Gateway API: [[Cilium и Gateway API на kubeadm]].
4. nginx на proxy: [[nginx stream proxy перед Gateway]].
5. HTTPS: [[TLS для Gateway API со своим CA]].
6. RustFS на отдельной ВМ и его домены через proxy: [[RustFS на стенде — установка и настройка]].
7. Go API в кластере: [[Go API для RustFS]].

## 5. Что сломалось и как починил

| # | Симптом | Причина | Исправление |
|---|---|---|---|
| 1 | `apt` в ВМ: `Ign:` на всех зеркалах | box включает `DNSSEC=yes`, resolved: `DNSSEC validation failed: missing-key` | drop-in `/etc/systemd/resolved.conf.d/lab.conf` с `DNSSEC=no` в `common.sh` |
| 2 | `clear`: `'xterm-ghostty': unknown terminal type` | в Ubuntu нет terminfo ghostty | `infocmp -x xterm-ghostty` на хосте, `tic -x -o /etc/terminfo` в ВМ |
| 3 | `x509: certificate is valid for ... 192.168.121.69, not 192.168.56.10` | `kubeadm init` без `--apiserver-advertise-address` взял IP `eth0` (DHCP). После перезапуска ВМ IP меняется, и кластер ломается | `kubeadm reset` + `init` с явным адресом и `--control-plane-endpoint` |
| 4 | VIP выдан, но `ip neigh` на proxy `FAILED`, lease нет | `helm upgrade` включил `l2announcements` в ConfigMap, а агенты не перезапустились (`EnableL2Announcements: false`) | `rollout restart`, в values `rollOutCiliumPods: true` |
| 5 | HTTPRoute `ResolvedRefs=False BackendNotFound` | не было `demo-svc` | Deployment + Service `demo-svc` |
| 6 | pod CIDR `10.0.0.0/8` перекрывал Service CIDR | у Cilium такой `cluster-pool` по умолчанию | `ipam.operator.clusterPoolIPv4PodCIDRList: ["10.244.0.0/16"]` |
| 7 | `nginx: [emerg] no "events" section` | `nginx.conf` целиком заменили своим, без `events {}` | добавить `events {}` и `user www-data;` |
| 8 | nginx работает, а `systemctl` показывает `failed (core-dump)` | `reload` при смене модулей и блоков верхнего уровня → `SEGV`, затем nginx запустили вручную | `nginx -s quit`, `systemctl start nginx`. При смене модулей использовать `restart` (исправлено) |
| 9 | `proxy:443`: `curl exit=35` | у listener `https` нет `certificateRefs` | Secret `lab-tls` + `tls.mode: Terminate`: [[TLS для Gateway API со своим CA]] (исправлено) |
| 10 | `kubectl` под `vagrant`: `x509: certificate signed by unknown authority` | `~/.kube/config` скопирован от прошлого кластера | снова скопировать `admin.conf` после каждого `kubeadm init` |
| 11 | Консоль RustFS: `login failed`, в логе `InvalidAccessKeyId` | ключи из `openssl rand -base64`, в access key есть `/`, а он ломает разбор SigV4 | ключи из `openssl rand -hex`: [[S3 API и подпись SigV4]] (исправлено) |
| 12 | Deployment API не применяется | `containerPort` на уровне контейнера, а не в `ports[]`: `unknown field` | `ports: [{name: http, containerPort: 8080}]` (исправлено) |
| 13 | (было бы) `503` от Envoy | Service `targetPort: 80`, а приложение слушает `8080` | `targetPort: http` по имени порта (исправлено, endpoints на `8080`) |
| 14 | `curl: (60) unable to get local issuer certificate` | хост не доверяет `Lab Root CA` | `security.pki.certificateFiles = [ ./lab-ca.crt ]` (исправлено) |
| 15 | Ключи RustFS внутри образа `nikkizero/rustfs-api:test` | `COPY .env` в Dockerfile | Secret + `envFrom` ([[Go API для RustFS]]). **Открыто** |

> [!tip] Общий урок
> На Vagrant + libvirt у каждой ВМ два интерфейса, и маршрут по умолчанию идёт через служебный `eth0`. Любой компонент, который «сам выбирает IP», выберет не тот. Адрес нужно задавать явно везде: kubelet `--node-ip`, `--apiserver-advertise-address`, `k8sServiceHost`, `devices` и `interfaces` у Cilium.

## 6. Проверка, что стенд работает

```bash
kubectl get nodes -o wide                          # Ready, INTERNAL-IP 192.168.56.x
cilium status
kubectl -n kube-system get lease | grep l2announce # HOLDER есть
curl -H 'Host: app.lab.local' http://192.168.56.12/   # 200, Welcome to nginx!
curl https://app.lab.local/                           # 200 (CA доверен системой)
curl https://rustfs-test.lab.local/healthz            # {"status":"ok"}: Gateway → API → RustFS
curl -o /dev/null -w '%{http_code}\n' https://s3.lab.local/health                       # 200: proxy → RustFS
curl -o /dev/null -w '%{http_code}\n' https://s3-console.lab.local/rustfs/console/      # 200
```

## 7. Состояние (проверено 2026-11-01)

| Пункт | Состояние | Как проверено |
|---|---|---|
| HTTPS через proxy | сделано | `curl --cacert lab-pki/ca.crt` → `200`. Listener `https` с `lab-tls`, `attachedRoutes=1` |
| Редирект HTTP → HTTPS | сделано | `301` → `https://app.lab.local:443/` (маршрут `http-to-https`) |
| nginx под systemd | сделано | `systemctl is-active nginx` = `active`, `MainPID` совпадает с `/run/nginx.pid` |
| `sites-enabled/default` на proxy | остался | сейчас не мешает, потому что в `nginx.conf` нет блока `http` |
| Манифесты кластера в git | нет | всё ещё лежат в `/root/cluster/cilium` на master, там же пустой `httproute-demo.yaml` и рабочий `httroute-demo.yaml` |
| `kubectl` под `vagrant` | не работает | в `~/.kube/config` CA от прошлого кластера |
| `nginx/nginx.conf` в репозитории | устарел | отличается от рабочего конфига на proxy (нет SNI-маршрутизации) |
| Секреты в истории git | есть | см. предупреждение в разделе 3 |
| Доверие к CA на хосте | сделано | `security.pki.certificateFiles` в `configuration.nix`, `curl https://rustfs-test.lab.local/healthz` → `200` без `--cacert` |
| RustFS и домены `s3*.lab.local` | работает | `/health` и консоль → `200` через proxy. Ключи hex 20/40 |
| Go API `rustfs-test` | работает | 2/2 Ready, endpoints `:8080`, HTTPRoute на `https` |
| Ключи RustFS в образе API | открыто | Deployment без `envFrom`, конфиг из `.env` в образе. Тег `:test` с `IfNotPresent` |
| `httproute.yaml` API в git | нет | есть только в `/root/cluster/manifests` на master |

## Связи

- [[Kubernetes Ingress MOC]]
- [[Kubernetes MOC]]
- [[Установка и Troubleshooting]]: kubeadm в целом
- [[RustFS]] | [[RustFS на стенде — установка и настройка]] | [[Go API для RustFS]]
