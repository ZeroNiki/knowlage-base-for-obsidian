---
title: "nginx stream proxy перед Gateway"
aliases: []
tags:
  - area/devops
  - topic/web-servers
  - topic/networking
  - topic/kubernetes
type: howto
status: draft
created: 2026-11-01
updated: 2026-11-01
---

# nginx stream proxy перед Gateway

> [!abstract] Кратко
> Отдельная ВМ с nginx в режиме `stream` (L4) принимает 80/443. Трафик кластера (`app`, `rustfs-test` и любые другие имена) пересылается как есть на VIP Gateway: TLS там завершает Envoy. Для `s3.lab.local` и `s3-console.lab.local` nginx по SNI отправляет поток на локальную ступень, которая сама расшифровывает TLS и передаёт данные в RustFS (раздел 4). Теория: [[Reverse proxy — L4 и L7]].

---

## 1. Почему `stream`, а не `http`

| | `stream` (выбрано) | `http` |
|---|---|---|
| Что делает | пересылает TCP-байты | разбирает HTTP, создаёт новый запрос |
| TLS | проходит насквозь, его завершает Envoy в Gateway | завершается на proxy, сертификат нужен здесь |
| Маршрутизация | по порту | по `server_name` и `location` |
| Логи | IP, байты, длительность | метод, путь, статус |
| IP клиента в кластере | теряется (поможет только PROXY protocol) | `X-Forwarded-For` |

Маршрутизацией уже занимается Gateway, поэтому proxy не нужен L7 и он не дублирует правила.

## 2. Установка (Ubuntu 22.04)

```bash
sudo apt-get install -y nginx libnginx-mod-stream
ls /etc/nginx/modules-enabled/        # 50-mod-stream.conf появится после установки
```
В Ubuntu модуль `stream` динамический. Он подгружается одним из двух способов, и использовать нужно **только один**:

| Способ | Где | Когда |
|---|---|---|
| `include /etc/nginx/modules-enabled/*.conf;` | стандартный `nginx.conf` из Ubuntu | оставляешь штатный конфиг |
| `load_module modules/ngx_stream_module.so;` | свой минимальный `nginx.conf` | пишешь конфиг с нуля |

Оба сразу дадут ошибку `module "ngx_stream_module" is already loaded`.

## 3. Конфиг: минимальный `nginx.conf`

```nginx
load_module modules/ngx_stream_module.so;   # путь от --prefix=/usr/share/nginx → /usr/lib/nginx/modules

user www-data;          # без этого воркеры запустятся от nobody
events {}               # обязательный блок, даже пустой

stream {
    log_format tcp '$remote_addr [$time_local] $protocol $status '
                   '$bytes_sent $bytes_received $session_time → $upstream_addr';
    access_log /var/log/nginx/stream.log tcp;

    upstream k8s_gw_http  { server 192.168.56.100:80;  }
    upstream k8s_gw_https { server 192.168.56.100:443; }

    server {
        listen 80;
        proxy_pass k8s_gw_http;
        proxy_connect_timeout 5s;
    }

    server {
        listen 443;
        proxy_pass k8s_gw_https;
        proxy_connect_timeout 5s;
    }
}
```

| Директива | Зачем |
|---|---|
| `events {}` | без неё: `[emerg] no "events" section in configuration`. При этом `nginx -t` сначала пишет `syntax is ok`: синтаксис верный, а отсутствие блока обнаруживается следующим этапом |
| `upstream` + IP VIP | это адрес Service Gateway из LB-пула Cilium, а не IP ноды. При смене ноды-лидера IP не меняется |
| `proxy_connect_timeout 5s` | если VIP недоступен, ошибка будет быстро, без долгого ожидания |
| `$status` в `stream` | `200` значит, что сессия прошла. Это не HTTP-код |

> [!warning] Блок `stream` нельзя класть в `conf.d/`
> `conf.d/*.conf` подключается **внутри** `http {}`, а `stream` должен быть на верхнем уровне. Если оставляешь штатный `nginx.conf`, нужен отдельный файл (например, `/etc/nginx/stream.conf`) и `include` на него вне `http`. Ещё нужно удалить `sites-enabled/default`: он тоже слушает `:80`, и будет `bind() ... Address already in use`.

## 4. Маршрутизация по SNI: RustFS рядом с кластером

**Задача:** на одном `:443` обслуживать и кластер, и RustFS, который стоит на отдельной ВМ.

**Аналогия:** сортировщик читает адрес на конверте (SNI), не вскрывая его. Письма в кластер он отправляет как есть. Письма для `s3.lab.local` он вскрывает сам (у него есть ключ `*.lab.local`) и передаёт содержимое в RustFS по внутренней сети.

```mermaid
flowchart LR
    C[клиент] -->|"TLS :443"| P{"server :443<br/>ssl_preread on<br/>map по SNI"}
    P -->|"default<br/>(app, rustfs-test, ...)"| GW["192.168.56.100:443<br/>Envoy расшифровывает"]
    P -->|"s3.lab.local"| T1["server 127.0.0.1:8443 ssl<br/>nginx расшифровывает"]
    P -->|"s3-console.lab.local"| T2["server 127.0.0.1:8444 ssl"]
    T1 -->|HTTP| R1["192.168.56.13:9000"]
    T2 -->|HTTP| R2["192.168.56.13:9001"]
```

Рабочий конфиг на proxy (2026-11-01):

```nginx
stream {
    log_format tcp '$remote_addr [$time_local] $protocol $status '
                   '$bytes_sent $bytes_received $session_time → $upstream_addr '
                   'sni=$ssl_preread_server_name';
    # access_log /var/log/nginx/stream.log tcp;   ← в рабочем конфиге этой строки сейчас НЕТ

    upstream rustfs_api_tls     { server 127.0.0.1:8443; }
    upstream rustfs_console_tls { server 127.0.0.1:8444; }
    upstream rustfs_api         { server 192.168.56.13:9000; }
    upstream rustfs_console     { server 192.168.56.13:9001; }
    upstream k8s_gw_http        { server 192.168.56.100:80; }
    upstream k8s_gw_https       { server 192.168.56.100:443; }

    map $ssl_preread_server_name $tls_backend {
        s3.lab.local          rustfs_api_tls;
        s3-console.lab.local  rustfs_console_tls;
        default               k8s_gw_https;
    }

    server { listen 80;  proxy_pass k8s_gw_http;  proxy_connect_timeout 5s; }

    server {
        listen 443;
        ssl_preread on;               # прочитать SNI из ClientHello, не расшифровывая
        proxy_pass $tls_backend;      # имя upstream из map
        proxy_connect_timeout 5s;
    }

    server {
        listen 127.0.0.1:8443 ssl;    # только localhost: снаружи недоступен
        ssl_certificate     /etc/nginx/ssl/lab.crt;   # *.lab.local
        ssl_certificate_key /etc/nginx/ssl/lab.key;   # 600 root
        ssl_protocols       TLSv1.2 TLSv1.3;          # в 1.18 по умолчанию разрешены и TLSv1/1.1
        proxy_pass rustfs_api;
        proxy_connect_timeout 5s;
    }
    # 127.0.0.1:8444 ssl — то же для консоли → rustfs_console
}
```

| Приём | Зачем |
|---|---|
| Две ступени (`:443` → `127.0.0.1:8443`) | один `listen` не может одновременно передавать трафик насквозь и расшифровывать его. Внешний только сортирует, внутренний расшифровывает |
| `map` + `proxy_pass $var` | если значение переменной совпадает с именем `upstream`, поток уходит туда. `default` сохраняет старое поведение для всех остальных имён |
| IP в `upstream`, а не `rustfs` | nginx разрешает имена один раз при старте. IP надёжнее и нагляднее |
| L4, а не `http {}` | нет `client_max_body_size` и буферизации тела: большие объекты S3 проходят без настройки. Подпись SigV4 не ломается, потому что nginx не меняет запрос |
| Модули | в Ubuntu `libnginx-mod-stream` уже есть `ngx_stream_ssl_preread_module`, `ngx_stream_ssl_module` и `ngx_stream_map_module` (проверено по `strings` в `.so`) |

Новое имя под `*.lab.local`:
- **в кластер:** на proxy ничего менять не нужно, имя попадёт в `default`. Нужны только запись в `networking.hosts` и HTTPRoute;
- **не в кластер:** строка в `map`, при необходимости ещё `upstream` и ступень с `ssl`, затем `nginx -t && systemctl reload nginx`.

Ограничения:
- `:80` по имени не разделить (в L4 нет `Host`), весь HTTP идёт в кластер. Для `*.lab.local` Gateway отвечает `301` на HTTPS, поэтому S3-клиентам сразу задавай `https://`.
- Клиент без SNI попадёт в `default`.
- В RustFS виден IP proxy, а не клиента.
- Сертификат `*.lab.local` лежит в двух местах: Secret `lab-tls` в кластере и `/etc/nginx/ssl/` на proxy. Продлевать нужно в обоих.

## 5. Применение: `reload` или `restart`

```bash
sudo nginx -t && sudo systemctl reload nginx
```
- **`reload`** перечитывает конфиг, старые воркеры доделывают текущие соединения. Годится для правки `upstream`, `server` и т.п.
- **`restart`** — если менялся набор модулей (`load_module`) или блоки верхнего уровня (`http` ↔ `stream`). На стенде такой `reload` закончился падением главного процесса (`SEGV`).

> [!warning] nginx, запущенный вручную, systemd не видит
> Если после падения запустить `nginx` руками, порты будут заняты, а `systemctl is-active nginx` покажет `failed`. Тогда `systemctl reload` не применит новый конфиг, а `restart` не сможет занять порты.
> Как исправить: `sudo nginx -s quit && sudo systemctl start nginx`.
> Как проверить: `ps -o pid,ppid,cmd -C nginx` и PID из `/run/nginx.pid` должны совпадать с `Main PID` в `systemctl status nginx`.

## 6. Проверка

```bash
systemctl is-active nginx                           # active
sudo ss -ltnp | grep -E ':(80|443|8443|8444) '      # 80, 443 + две внутренние ступени на 127.0.0.1
ip neigh show 192.168.56.100                        # MAC ноды-лидера, не FAILED
curl -H 'Host: app.lab.local' http://127.0.0.1/     # 200
# с хоста:
curl -o /dev/null -w '%{http_code}\n' https://app.lab.local/          # 200, через Gateway
curl -o /dev/null -w '%{http_code}\n' https://s3.lab.local/health     # 200, через ступень 8443 в RustFS
sudo tail /var/log/nginx/stream.log                 # только если включён access_log, см. раздел 4
```

| Симптом | Где искать |
|---|---|
| `connect() failed` в `error.log` | VIP не отвечает: [[Cilium LB-IPAM и L2 Announcements]] |
| `404` от Envoy | не передан или не совпал `Host` / нет HTTPRoute |
| `recv() failed (104: Connection reset by peer)` на 443 | у listener `https` нет сертификата: [[TLS для Gateway API со своим CA]] |

## 7. На будущее

- **Реальный IP клиента:** `proxy_protocol on;` в `server` и поддержка PROXY protocol на стороне Gateway.
- **Долгие соединения** (WebSocket, gRPC streaming): `proxy_timeout` в `stream` по умолчанию `10m`. Сессия без трафика дольше этого будет закрыта.
- **Отказоустойчивость:** proxy — единая точка отказа. Дальше это решается двумя proxy + keepalived (VRRP): [[High Availability]].

## Связи

- [[Kubernetes Ingress MOC]]
- [[Стенд kubeadm с Cilium и proxy]]
- [[Reverse proxy — L4 и L7]]
- [[HA Proxy]]
- [[RustFS на стенде — установка и настройка]]

## Источники

- https://nginx.org/en/docs/stream/ngx_stream_ssl_preread_module.html
- https://nginx.org/en/docs/stream/ngx_stream_map_module.html
- https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html

- https://nginx.org/en/docs/stream/ngx_stream_core_module.html
- https://nginx.org/en/docs/stream/ngx_stream_proxy_module.html
- https://nginx.org/en/docs/ngx_core_module.html#load_module
- https://nginx.org/en/docs/control.html
