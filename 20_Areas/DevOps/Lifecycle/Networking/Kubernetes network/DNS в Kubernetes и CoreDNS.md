---
title: "DNS в Kubernetes и CoreDNS"
aliases:
  - CoreDNS
  - Kubernetes DNS
  - kube-dns
tags:
  - area/devops
  - topic/kubernetes
  - topic/networking
  - topic/dns
  - topic/cka
type: theory
status: draft
created: 2026-11-22
updated: 2026-11-22
---

# DNS в Kubernetes и CoreDNS

> [!abstract] Кратко
> Внутри кластера IP подов и сервисов постоянно меняются, поэтому приложения обращаются друг к другу по именам вида `web.default.svc.cluster.local`. Эти имена отдаёт **CoreDNS**, обычный Deployment в `kube-system`. Записи он не хранит в файлах, а на лету берёт из Kubernetes API. Kubelet прописывает адрес CoreDNS в `/etc/resolv.conf` каждого пода.

---

## 1. Суть на пальцах

Аналогия — справочная служба в большой компании. Сотрудники (поды) постоянно меняют кабинеты, поэтому номера никто не помнит, а звонят в справочную: «соедините с бухгалтерией из отдела default». Справочная не ведёт бумажный список, она смотрит в живую базу отдела кадров (API server). Вопросы про внешние организации пересылает в городскую справку (upstream DNS).

Почему не `/etc/hosts`: в курсе KodeKloud сначала показывают вариант, при котором имена всех подов прописаны в hosts каждого пода. На сотнях подов, которые постоянно пересоздаются, это не работает, нужен централизованный сервер, который сам узнаёт об изменениях. До версии 1.11 эту роль играл kube-dns, теперь CoreDNS.

## 2. Какие имена есть

| Объект | Имя | Ответ |
|---|---|---|
| Service (ClusterIP) | `<svc>.<ns>.svc.cluster.local` | ClusterIP сервиса |
| Headless Service (`clusterIP: None`) | то же имя | IP всех готовых подов за сервисом |
| Под StatefulSet за headless-сервисом | `<pod>.<svc>.<ns>.svc.cluster.local` | IP конкретного пода |
| Под (любой) | `10-244-1-5.<ns>.pod.cluster.local` | IP пода, точки заменены на дефисы. Работает только при `pods insecure` в Corefile |
| Именованный порт сервиса | SRV `_http._tcp.<svc>.<ns>.svc.cluster.local` | порт и имя |

`cluster.local` — это `clusterDomain` из конфига kubelet (см. [[Kubelet]]). Поменять его можно, но почти никто этого не делает.

## 3. Что видит под: `/etc/resolv.conf`

Kubelet генерирует этот файл при создании пода (`dnsPolicy: ClusterFirst`, по умолчанию):

```
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

| Строка | Смысл |
|---|---|
| `nameserver` | ClusterIP сервиса `kube-dns` = `clusterDNS` из `/var/lib/kubelet/config.yaml`. Обычно `.10` в service CIDR |
| `search` | позволяет писать короткие имена. Из ns `default`: `web` → `web.default.svc.cluster.local`. `web.prod` → сначала `web.prod.default.svc...` (не найдётся), потом `web.prod.svc.cluster.local` (найдётся) |
| `ndots:5` | имя, в котором меньше 5 точек, сначала прогоняется через весь `search`, и только потом запрашивается как есть. Поэтому `google.com` из пода — это 3 лишних NXDOMAIN, а потом нужный ответ |

### `dnsPolicy` пода

| Значение | `resolv.conf` в поде |
|---|---|
| `ClusterFirst` (по умолчанию) | CoreDNS + `search` кластера |
| `Default` | как на ноде. Название неудачное: это **не** значение по умолчанию |
| `ClusterFirstWithHostNet` | CoreDNS для подов с `hostNetwork: true`, без этого они получат DNS ноды |
| `None` | пусто, всё задаётся вручную через `spec.dnsConfig` |

## 4. Под капотом

### Путь запроса

```mermaid
flowchart TD
    A["под: curl web.prod"] --> B["resolv.conf<br/>nameserver 10.96.0.10<br/>перебор search"]
    B --> C["Service kube-dns :53<br/>(kube-proxy)"]
    C --> D["под coredns"]
    D --> E{"плагин kubernetes:<br/>имя в cluster.local?"}
    E -->|да| F["ответ из watch на API:<br/>ClusterIP / IP подов"]
    E -->|нет| G["плагин forward →<br/>DNS из /etc/resolv.conf ноды"]
```

### Объекты CoreDNS в кластере (kubeadm)

| Объект | Имя |
|---|---|
| Deployment | `coredns` в `kube-system`, обычно 2 реплики |
| Service | `kube-dns`: имя осталось от kube-dns ради совместимости, селектор `k8s-app=kube-dns` |
| ConfigMap | `coredns`, ключ `Corefile` |
| RBAC | ClusterRole `system:coredns`: чтение Services, EndpointSlices, Namespaces, Pods |

### Corefile по умолчанию (kubeadm)

```
.:53 {
    errors
    health { lameduck 5s }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {   # зона кластера: ответы из API
       pods insecure                                   # записи вида 10-244-1-5.ns.pod...
       fallthrough in-addr.arpa ip6.arpa
       ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf                         # всё остальное — наверх
    cache 30
    loop                                               # ловит зацикливание запросов
    reload                                             # перечитывает Corefile при изменении ConfigMap
    loadbalance
}
```

> [!info] Почему у CoreDNS `dnsPolicy: Default`
> Поды CoreDNS получают `resolv.conf` **ноды**. Поэтому `forward . /etc/resolv.conf` отправляет запросы в DNS ноды, а не в самих себя.

## 5. Как потрогать руками

```bash
kubectl -n kube-system get deploy,svc -l k8s-app=kube-dns
kubectl -n kube-system get cm coredns -o yaml

kubectl run dnstest --image=busybox:1.28 --rm -it --restart=Never -- sh
#   внутри: cat /etc/resolv.conf
#           nslookup kubernetes
#           nslookup kubernetes.default.svc.cluster.local
#           nslookup google.com

grep -A1 clusterDNS /var/lib/kubelet/config.yaml   # на ноде: совпадает с ClusterIP svc kube-dns?
kubectl -n kube-system logs -l k8s-app=kube-dns    # loop, upstream timeout, RBAC
```

> [!success] Что должно получиться
> `nameserver` в поде = ClusterIP `kube-dns` = `clusterDNS` в kubelet. `nslookup kubernetes` возвращает первый адрес service CIDR (обычно `10.96.0.1`). Внешние имена резолвятся через `forward`.

> [!tip] Почему `busybox:1.28`
> В новых версиях busybox `nslookup` плохо работает с `search`-доменами и выдаёт ложные ошибки. KodeKloud и документация Kubernetes используют именно этот тег.

## 6. Частые ошибки

> [!warning] Что ломается
> - **Короткое имя из другого namespace.** `curl web` работает только внутри того же ns. Для сервиса из `prod` нужно `web.prod` или полное имя. Частая ловушка на экзамене в заданиях «сделай `nslookup` и запиши ответ в файл».
> - **CoreDNS в `CrashLoopBackOff` с `Loop ... detected`.** На ноде systemd-resolved, и `/etc/resolv.conf` указывает на `127.0.0.53`. CoreDNS форвардит «сам в себя» (localhost внутри пода), плагин `loop` его останавливает. Решение: kubelet отдаёт подам `/run/systemd/resolve/resolv.conf` (параметр `resolvConf` в конфиге kubelet). kubeadm обычно настраивает это сам.
> - **Поправил ConfigMap и ждёшь мгновенного эффекта.** Kubelet обновляет смонтированный ConfigMap с задержкой до минуты, потом `reload` перечитывает его. Если Corefile с ошибкой, CoreDNS продолжает работать со старым конфигом и пишет ошибку в лог. Быстрее: `kubectl -n kube-system rollout restart deploy coredns` и сразу смотреть логи.
> - **Egress-политика без порта 53.** Под получает `bad address`, а не таймаут. Подробнее в [[NetworkPolicy]].

## 7. Проверь себя

1. Под в ns `dev` делает `nslookup db.prod`. Какие полные имена и в каком порядке попробует резолвер, и на каком шаге придёт ответ?
2. Почему у подов CoreDNS `dnsPolicy: Default`, а не `ClusterFirst`? Что сломается, если поменять?

## Связи
- [[Kubernetes Ingress MOC]] | [[Kubernetes MOC]]
- [[DNS]] (DNS в целом) | [[Сетевая архитектура Kubernetes]] | [[NetworkPolicy]]
- [[Kubelet]] (`clusterDNS`, `clusterDomain`) | [[Kubernetes The Hard Way v2]] (кластер без CoreDNS)
- [[Быстрое решение задач CKA]]

## Источники
- https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/
- https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/
- https://coredns.io/plugins/kubernetes/
- https://coredns.io/plugins/loop/
