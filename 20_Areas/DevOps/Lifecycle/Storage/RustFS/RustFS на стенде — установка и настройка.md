---
title: "RustFS на стенде — установка и настройка"
aliases: []
tags:
  - area/devops
  - topic/rustfs
  - topic/vagrant
  - topic/web-servers
type: howto
status: draft
created: 2026-11-01
updated: 2026-11-01
---

# RustFS на стенде — установка и настройка

> [!abstract] Кратко
> Отдельная ВМ `rustfs` (192.168.56.13) в Vagrant-стенде. RustFS 1.0.4 в режиме SNSD работает как systemd-сервис, конфигурация в `/etc/default/rustfs`. Снаружи доступен через proxy по доменам `s3.lab.local` (API) и `s3-console.lab.local` (консоль) с TLS. Приложения из кластера ходят напрямую на `192.168.56.13:9000`. Ниже — что настроено, как проверить и на чём уже споткнулись.

---

## 1. Где RustFS на стенде

```mermaid
flowchart LR
    H["хост / браузер"] -->|"https s3.lab.local<br/>https s3-console.lab.local"| P["proxy 192.168.56.12<br/>nginx: SNI + TLS"]
    P -->|"HTTP :9000"| R["rustfs 192.168.56.13<br/>RustFS 1.0.4"]
    P -->|"HTTP :9001"| R
    K["поды rustfs-test<br/>в кластере"] -->|"HTTP :9000 напрямую"| R
    R --> D[("/data/rustfs0")]
```

| Кто | Как подключается | Почему так |
|---|---|---|
| Человек (консоль), `aws` с хоста | `https://s3-console.lab.local`, `https://s3.lab.local` через proxy | TLS, понятные имена, один вход |
| Приложения в кластере | `192.168.56.13:9000`, HTTP | внутренняя сеть, без лишнего звена и без доверия к CA внутри контейнера |

## 2. ВМ

В `Vagrantfile` одна строка в `NODES`. Своего provisioner у ВМ нет, выполняются только общие шаги (`common.sh`, terminfo):

```ruby
"rustfs" => { ip: "192.168.56.13", cpus: 1, memory: 1024, role: "storage" },
```
После добавления ноды на старых ВМ нужно обновить `/etc/hosts`: `vagrant provision master worker proxy --provision-with common`.

## 3. Как установлен RustFS

| Что | Где |
|---|---|
| Бинарь | `/usr/local/bin/rustfs` (`rustfs --version` → `1.0.4`) |
| Сервис | `rustfs.service`: `Type=notify`, `EnvironmentFile=-/etc/default/rustfs`, `Restart=always`, `LimitNOFILE=1048576` и защитные `Protect*` |
| Конфиг | `/etc/default/rustfs` (`600 root`) |
| Данные | `/data/rustfs0` |
| Логи | `/var/log/rustfs/` (уровень `error`), плюс `journalctl -u rustfs` |

`/etc/default/rustfs` (ключи скрыты):
```bash
RUSTFS_ACCESS_KEY=<hex, 20 символов>
RUSTFS_SECRET_KEY=<hex, 40 символов>
RUSTFS_VOLUMES="/data/rustfs0"       # один каталог → режим SNSD
RUSTFS_ADDRESS=":9000"               # S3 API
RUSTFS_CONSOLE_ADDRESS=":9001"       # консоль
RUSTFS_CONSOLE_ENABLE=true
RUSTFS_OBS_LOGGER_LEVEL=error
RUSTFS_OBS_LOG_DIRECTORY="/var/log/rustfs/"
```

| Переменная | Флаг | Зачем |
|---|---|---|
| `RUSTFS_VOLUMES` | аргумент `<VOLUMES>` | каталоги с данными. От их количества зависит режим |
| `RUSTFS_SERVER_DOMAINS` | `--server-domains` | включает virtual-hosted-style. **Не задан**: работает только path-style |
| `RUSTFS_TLS_PATH` | `--tls-path` | TLS на самом RustFS. **Не задан**: TLS завершает proxy |
| `RUSTFS_REGION` | `--region` | регион для подписи. Клиенты используют `us-east-1` |

`EnvironmentFile` читается только при старте, поэтому после правки нужен `sudo systemctl restart rustfs`.

## 4. Ключи root

```bash
NEW_AK=$(openssl rand -hex 10)
NEW_SK=$(openssl rand -hex 20)
sudo sed -i -E -e "s|^RUSTFS_ACCESS_KEY=.*|RUSTFS_ACCESS_KEY=${NEW_AK}|" \
               -e "s|^RUSTFS_SECRET_KEY=.*|RUSTFS_SECRET_KEY=${NEW_SK}|" /etc/default/rustfs
sudo systemctl restart rustfs
```
> [!warning] Только `-hex`
> `-base64` даёт `/` и `+`. Символ `/` в access key ломает разбор подписи SigV4, и вход в консоль не проходит. Подробно: [[S3 API и подпись SigV4]].

## 5. Проверки на самой ВМ

```bash
systemctl is-active rustfs                          # active
sudo ss -ltnp | grep -E ':900[01] '                 # rustfs на 9000 и 9001
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9000/health              # 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9001/rustfs/console/    # 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9000/                    # 403: без подписи, это нормально
rustfs info build                                   # версия и сборка
```

## 6. Домены через proxy

На proxy nginx в режиме `stream` по SNI отправляет `s3.lab.local` и `s3-console.lab.local` на локальные ступени с TLS (сертификат `*.lab.local`), а оттуда трафик идёт на `192.168.56.13:9000/9001`. Всё остальное по-прежнему уходит в кластер. Конфиг и объяснение: [[nginx stream proxy перед Gateway]], раздел про SNI.

На хосте (NixOS):
```nix
networking.hosts."192.168.56.12" = [ "app.lab.local" "s3.lab.local" "s3-console.lab.local" "rustfs-test.lab.local" ];
security.pki.certificateFiles = [ ./lab-ca.crt ];
```
Имена указывают на **proxy**, а не на `192.168.56.13`. Иначе запрос пойдёт мимо TLS.

## 7. Консоль

- Адрес: `https://s3-console.lab.local/rustfs/console/`. На корне `/` будет `403`.
- Логин: `RUSTFS_ACCESS_KEY`, пароль: `RUSTFS_SECRET_KEY` из `/etc/default/rustfs`.
- После входа консоль получает временный STS-ключ (он появляется в `.rustfs.sys/config/iam/sts/`).
- Для приложений лучше создать в консоли отдельного пользователя с политикой на нужный bucket, а root оставить для администрирования.

## 8. Проверка S3 с хоста

```bash
nix shell nixpkgs#awscli2 -c env AWS_ACCESS_KEY_ID=<ak> AWS_SECRET_ACCESS_KEY=<sk> AWS_DEFAULT_REGION=us-east-1 \
  aws --endpoint-url https://s3.lab.local s3api list-buckets
```

## 9. Что уже ломалось

| Симптом | Причина | Исправление |
|---|---|---|
| Консоль: `login failed`, в логе `InvalidAccessKeyId` | `/` в access key (ключи из `openssl rand -base64`) | ключи из `openssl rand -hex`, `restart` |
| `curl http://…:9001/` → `403`, `HEAD` → `501` | консоль живёт по пути `/rustfs/console/` | открывать полный путь |
| `curl http://…:9000/` → `403 Signature is required` | S3 API без подписи не отвечает | это нормально. Для проверки живости есть `/health` |
| `curl: (60) unable to get local issuer certificate` на `https://*.lab.local` | хост не доверяет `Lab Root CA` | `security.pki.certificateFiles`, `nh os switch` |
| Новая нода не видна старым по имени `rustfs` | `/etc/hosts` формируется при provisioning | `vagrant provision … --provision-with common` |

## 10. Ограничения стенда

- **SNSD:** нет избыточности. Умер диск ВМ — пропали данные. Расширить на месте нельзя.
- **1 GB RAM** у ВМ. Для тестов хватает, под нагрузкой стоит увеличить.
- **Прямой доступ** `192.168.56.13:9000/9001` открыт для всей сети `k8s-lab`. Его можно ограничить фаерволом: пускать только proxy и ноды кластера.
- **Ключи root** используются приложением (см. [[Go API для RustFS]]). Лучше выделить отдельного пользователя.

## Связи

- [[RustFS]] | [[RustFS — архитектура и хранение на диске]] | [[S3 API и подпись SigV4]]
- [[Go API для RustFS]]
- [[Стенд kubeadm с Cilium и proxy]]
- [[nginx stream proxy перед Gateway]]
- [[TLS для Gateway API со своим CA]]

## Источники

- https://docs.rustfs.com/en/installation/linux
- https://docs.rustfs.com/en/administration/console
- `rustfs server --help`, `rustfs info --help` на ВМ (1.0.4)
