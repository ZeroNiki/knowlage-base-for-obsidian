---
title: "Gateway API — модель и ресурсы"
aliases:
  - Gateway API
tags:
  - area/devops
  - topic/kubernetes
  - topic/networking
  - topic/gateway-api
type: theory
status: draft
created: 2026-11-01
updated: 2026-11-29
---

# Gateway API — модель и ресурсы

> [!abstract] Кратко
> Gateway API — набор CRD Kubernetes для входящего трафика, преемник Ingress. Вместо одного ресурса с аннотациями конкретного контроллера здесь несколько ресурсов, по одному на каждую роль: кто даёт инфраструктуру, кто открывает порты, кто публикует приложение. Сам API ничего не делает, работу выполняет контроллер, например [[Cilium — архитектура|Cilium]].

---

## 1. Аналогия: аэропорт

- **GatewayClass** — авиакомпания-оператор: «терминалы у нас строит Cilium».
- **Gateway** — терминал с выходами на посадку: IP, порты 80/443, протоколы, сертификаты.
- **HTTPRoute** — табло рейсов: «`app.lab.local` → выход к сервису `demo-svc`».
- **Service** — сам самолёт, то есть поды приложения.

Терминал строит администратор кластера, а табло меняют команды приложений. Каждый правит свой ресурс и не мешает другим.

## 2. Ресурсы и роли

```mermaid
flowchart TD
    GC["GatewayClass<br/>(инфраструктура)<br/>controllerName"] --> GW["Gateway<br/>(администратор кластера)<br/>listeners: порт, протокол, TLS"]
    HR["HTTPRoute<br/>(команда приложения)<br/>hostnames, matches"] -- "parentRefs + sectionName" --> GW
    HR -- "backendRefs" --> SVC["Service"]
    SVC --> P["Pods"]
    RG["ReferenceGrant"] -. "разрешает ссылку<br/>в чужой namespace" .-> SVC
```

Роли по документации Kubernetes: **Infrastructure Provider** (даёт инфраструктуру, например облако), **Cluster Operator** (политики, сетевой доступ, права), **Application Developer** (конфигурация приложения и его сервисов).

| Ресурс | Scope | Кто ведёт | Что описывает |
|---|---|---|---|
| `GatewayClass` | cluster | Infrastructure Provider | какой контроллер обслуживает шлюзы (`spec.controllerName`, у Cilium `io.cilium/gateway-controller`) |
| `Gateway` | namespace | Cluster Operator | экземпляр точки входа: `listeners` (имя, порт, протокол, `hostname`, `tls`) и `allowedRoutes`. Если `addresses` не задан, адрес назначает контроллер. В Cilium его выдаёт LB-IPAM |
| `HTTPRoute` | namespace | Application Developer | правила L7: `hostnames`, `matches` (path, headers, method), `filters` (redirect, rewrite, headers, mirror), `backendRefs` (с `weight` для разделения трафика) |
| `GRPCRoute` | namespace | Application Developer | то же для gRPC. Шлюз обязан поддерживать HTTP/2 без upgrade с HTTP/1 |
| `TLSRoute`, `TCPRoute`, `UDPRoute` | namespace | Application Developer | маршрутизация L4. `TLSRoute` нужен для passthrough по SNI |
| `ReferenceGrant` | namespace | владелец целевого namespace | разрешение ссылаться на объекты в **этом** namespace из другого (Secret, Service) |
| `ListenerSet`, `BackendTLSPolicy` | namespace | | дополнительные listener для Gateway; TLS от шлюза до backend |

> [!info] Каналы и версии
> Документация Kubernetes называет стабильными четыре ресурса: GatewayClass, Gateway, HTTPRoute и GRPCRoute. В бандле **v1.6.3**, который установлен на моём стенде, в канале `standard` с версией `v1` лежат все 10 CRD из таблицы, включая TCPRoute, TLSRoute и UDPRoute (проверено по аннотациям `gateway.networking.k8s.io/channel` у CRD). В более старых источниках TCPRoute и TLSRoute ещё значатся экспериментальными, а ReferenceGrant описан как `v1beta1`. Канал нужно проверять по версии, которая реально установлена:
> `kubectl get crd tlsroutes.gateway.networking.k8s.io -o jsonpath='{.metadata.annotations}'`

## 3. Как маршрут привязывается к Gateway

Для привязки должны совпасть **три условия**:

1. **`parentRefs`** указывает на Gateway, а `sectionName` (если задан) на конкретный listener.
2. **`allowedRoutes`** у listener пускает маршруты из этого namespace (`Same`, `All`, `Selector`). **По умолчанию `Same`**: маршрут из другого namespace без явного `allowedRoutes` не привяжется.
3. **Hostname:** `hostnames` маршрута пересекаются с `hostname` listener. Если у listener `hostname` нет, подходит любой.

Если не совпало хотя бы одно, маршрут не привяжется. Проверяется по `status.listeners[].attachedRoutes`.

Документация называет это **двусторонней моделью доверия**: маршрут сам выбирает Gateway через `parentRefs`, а Gateway через `allowedRoutes` решает, какие маршруты принять.

> [!tip] `PathPrefix` сравнивает путь по сегментам
> `PathPrefix: /app` подходит для `/app` и `/app/x`, но **не** для `/application`: сравнение идёт по сегментам пути между `/`, а не по символам. Некоторые статьи (например, k8s.info) утверждают обратное, это не так.

> [!warning] Два маршрута на одном listener
> Если два HTTPRoute с одинаковым hostname и path висят на одном listener, побеждает один по правилам приоритета, и результат неочевиден. Пример: редирект HTTP → HTTPS и приложение. Привязывай их к разным listener через `sectionName`: см. [[TLS для Gateway API со своим CA]].

## 4. TLS в Gateway

| `tls.mode` | Протокол listener | Что происходит | Маршрут |
|---|---|---|---|
| `Terminate` | `HTTPS` / `TLS` | шлюз расшифровывает TLS сертификатом из `certificateRefs` | `HTTPRoute` |
| `Passthrough` | `TLS` | шлюз смотрит только SNI и отдаёт поток backend без расшифровки | `TLSRoute` |

- Сертификат хранится как Secret типа `kubernetes.io/tls`.
- Secret в другом namespace требует `ReferenceGrant`.
- Без `certificateRefs` HTTPS-listener работать не будет, даже если контроллер показывает `Programmed=True`. В Cilium это видно как сброс соединения на ClientHello.

## 5. Статусы: как читать

Каждый ресурс пишет `status.conditions`. Это первое место, куда смотреть при отладке.

| Где | Condition | Что значит `False` |
|---|---|---|
| GatewayClass | `Accepted` | контроллер не взял класс: не установлен или не включён |
| Gateway | `Accepted`, `Programmed` | конфиг не принят или не применён в data plane (нет IP, Envoy не настроен) |
| Gateway listener | `ResolvedRefs` | нет сертификата или нет прав на него |
| HTTPRoute (по каждому parent) | `Accepted` | не привязался: см. три условия выше |
| HTTPRoute | `ResolvedRefs` | backend не найден (`BackendNotFound`) или нет `ReferenceGrant` (`RefNotPermitted`). Ошибка не молчаливая, причина пишется в статус |

```bash
kubectl get gateway <gw> -o jsonpath='{range .status.listeners[*]}{.name} attached={.attachedRoutes}{"\n"}{end}'
kubectl get httproute <r> -o jsonpath='{range .status.parents[*].conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
```

## 6. Gateway API и Ingress

| | Ingress | Gateway API |
|---|---|---|
| Ресурсы | один `Ingress` | `GatewayClass` + `Gateway` + `*Route` |
| Протоколы | HTTP/HTTPS | HTTP, gRPC, TLS, TCP, UDP |
| Расширения | аннотации конкретного контроллера | поля спецификации (`filters`, `matches`): header matching, веса трафика, mirroring |
| Разделение ролей | нет | инфраструктура / кластер / приложение |
| Маршруты из разных namespace | нет | да, через `allowedRoutes` и `ReferenceGrant` |

Про Ingress и Services: [[Сетевая архитектура Kubernetes]]. Подробное сравнение, аннотации и реализации NGF и Cilium: [[Ingress vs Gateway API]].

## 7. Версии CRD

CRD Gateway API не входят в Kubernetes, их ставят отдельно. Версию нужно брать **ту, под которую собран контроллер**: для Cilium 1.20.x это Gateway API v1.6.3. Таблица соответствия есть в документации Cilium, в разделе Gateway API Support.

## Связи

- [[Kubernetes Ingress MOC]]
- [[Cilium и Gateway API на kubeadm]]: практика на моём стенде
- [[Gateway API на Cilium (KTHW)]]: практика на стенде Kubernetes The Hard Way
- [[Envoy]]: data plane, который исполняет Gateway в Cilium
- [[Cilium LB-IPAM и L2 Announcements]]: откуда у Gateway внешний IP

## Источники

- https://kubernetes.io/docs/concepts/services-networking/gateway/: роли, ресурсы, `allowedRoutes` по умолчанию `Same`
- https://gateway-api.sigs.k8s.io/
- https://gateway-api.sigs.k8s.io/concepts/api-overview/
- https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/
- https://k8s.info/docs/advanced/gateway-api: обзор с примерами. Осторожно: устаревшие каналы (TCPRoute/TLSRoute как experimental, ReferenceGrant `v1beta1`) и неверное описание `PathPrefix`
