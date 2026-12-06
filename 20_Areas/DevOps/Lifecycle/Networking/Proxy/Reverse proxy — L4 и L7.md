---
title: "Reverse proxy — L4 и L7"
aliases:
  - Reverse proxy
  - Обратный прокси
tags:
  - area/devops
  - topic/networking
  - topic/web-servers
  - topic/tls
type: theory
status: draft
created: 2026-11-01
updated: 2026-11-01
---

# Reverse proxy — L4 и L7

> [!abstract] Кратко
> Reverse proxy принимает соединения от клиентов вместо backend-серверов и пересылает их дальше. Главное решение при его настройке — на каком уровне он работает: L4 (пересылает TCP-байты как есть) или L7 (читает HTTP и может маршрутизировать по hostname и path). От этого зависят, где завершается TLS и видит ли backend настоящий IP клиента.

---

## 1. Forward и reverse: кого прячет прокси

Аналогия: forward proxy похож на секретаря клиента, он ходит в интернет от имени сотрудника. Reverse proxy похож на ресепшн компании: снаружи видно только его, а кто внутри обрабатывает запрос, клиент не знает.

| | Forward proxy | Reverse proxy |
|---|---|---|
| Кого представляет | клиента | сервер |
| Кто настраивает | клиент (браузер, `HTTP_PROXY`) | владелец сервиса |
| Зачем | фильтрация, анонимность, кэш исходящего трафика | одна точка входа, балансировка, TLS, защита backend |
| Пример | корпоративный Squid | nginx, HAProxy, Envoy перед приложениями |

Про forward proxy с пользовательской стороны: [[Proxy server]].

## 2. L4 и L7

```mermaid
flowchart LR
    C[Клиент] -->|TCP + TLS| P4["L4 proxy<br/>видит IP:port"]
    P4 -->|те же байты| B4[Backend<br/>сам расшифровывает TLS]
    C2[Клиент] -->|TCP + TLS| P7["L7 proxy<br/>расшифровывает TLS,<br/>читает HTTP"]
    P7 -->|новый HTTP-запрос| B7[Backend]
```

| | L4 (TCP/UDP) | L7 (HTTP) |
|---|---|---|
| Что видит | IP, порт, байты потока. Из TLS только SNI в ClientHello | метод, путь, заголовки, cookie, тело |
| Маршрутизация | по порту (и по SNI в режиме `ssl_preread`) | по hostname, path, заголовкам |
| TLS | обычно пропускает насквозь (passthrough) | обычно завершает у себя (termination) |
| IP клиента для backend | теряется, нужен PROXY protocol | передаётся в `X-Forwarded-For` |
| Стоимость | дёшево, протокол не важен (HTTP, SSH, PostgreSQL) | дороже: разбор каждого запроса |
| В nginx | блок `stream {}` | блок `http {}` |

> [!tip] Как выбрать
> Если за proxy стоит ещё один «умный» L7-компонент (Ingress, Gateway API), то proxy достаточно L4: маршрутизацию сделает тот, кто стоит дальше. Если proxy сам решает, какому приложению отдать запрос, нужен L7.

## 3. Где завершать TLS

| Режим | Где сертификат | Плюсы | Минусы |
|---|---|---|---|
| **Passthrough** | только на backend | proxy не держит ключи, шифрование до конца | proxy не видит HTTP: нет L7-логов и маршрутизации по path |
| **Termination** | на proxy | одна точка для сертификатов, L7-маршрутизация | от proxy до backend трафик открытый |
| **Re-encrypt** | на proxy и на backend | L7-функции и шифрование внутри | два набора сертификатов |

**SNI** (Server Name Indication) — имя хоста, которое клиент открытым текстом передаёт в TLS ClientHello. Благодаря ему L4-proxy может разводить TLS-трафик по разным backend, не расшифровывая его, а сервер выбирает нужный сертификат.

## 4. Настоящий IP клиента

Proxy открывает **своё** соединение к backend, поэтому backend видит адрес proxy.

- **L7:** proxy добавляет заголовок `X-Forwarded-For: <ip клиента>`. Backend должен доверять ему только от известных proxy, иначе заголовок легко подделать.
- **L4:** заголовков нет. Используется **PROXY protocol**: перед данными proxy отправляет короткую строку с исходным адресом. Обе стороны должны его поддерживать, иначе backend получит «мусор» в начале потока.

## 5. Что ещё обычно делает reverse proxy

- **Балансировка:** round-robin, least connections, hash по IP.
- **Health checks:** в nginx open source они пассивные: `max_fails` / `fail_timeout`, сервер исключается после ошибок. Активные проверки есть в nginx Plus, HAProxy, Envoy.
- **Таймауты:** connect, чтение и простой соединения. Для L4 важен `proxy_timeout`: долгие соединения (WebSocket, gRPC streaming) рвутся при простое дольше него.

## Связи

- [[Kubernetes Ingress MOC]]
- [[nginx stream proxy перед Gateway]]: практика L4-proxy перед кластером
- [[HA Proxy]]: те же режимы L4/L7 в HAProxy
- [[Proxy server]]: forward proxy
- [[Envoy]]: L7-proxy внутри Gateway API

## Источники

- https://nginx.org/en/docs/stream/ngx_stream_proxy_module.html
- https://nginx.org/en/docs/http/ngx_http_proxy_module.html
- https://www.haproxy.org/download/2.8/doc/proxy-protocol.txt
