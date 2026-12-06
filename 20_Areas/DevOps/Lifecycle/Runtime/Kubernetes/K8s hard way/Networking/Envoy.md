---
title: "Envoy"
aliases: []
tags:
  - area/devops
  - topic/kubernetes
  - topic/networking
type: theory
status: draft
created: 2023-12-28
updated: 2026-11-01
---

# Envoy

> [!abstract] Кратко
> Envoy — L4/L7-proxy, который настраивается не файлом, а по API (xDS) от внешнего control plane. Поэтому на нём построены Istio, Cilium Gateway API и многие service mesh: контроллер пересчитывает конфиг и отправляет его в Envoy без перезапуска. В Cilium именно Envoy исполняет `Gateway` и `HTTPRoute`.

---

## 1. Модель конфигурации

Аналогия: Envoy — сортировочный центр. **Listener** — ворота приёма, **filter chain** — конвейер проверок на воротах, **route** — правило «посылки с адресом X на линию Y», **cluster** — линия отгрузки к группе получателей, **endpoint** — конкретный получатель.

```mermaid
flowchart LR
    L["Listener<br/>0.0.0.0:443"] --> FC["Filter chain<br/>match по SNI<br/>TLS: сертификат"]
    FC --> HCM["HTTP connection manager"]
    HCM --> R["Route<br/>Host: app.lab.local<br/>path: /"]
    R --> C["Cluster<br/>default/demo-svc:80"]
    C --> E1["Endpoint 10.244.1.165"]
    C --> E2["Endpoint 10.244.1.204"]
```

| Объект | За что отвечает | Чему соответствует в Gateway API |
|---|---|---|
| Listener | адрес и порт, где Envoy принимает соединения | `Gateway.spec.listeners[]` |
| Filter chain | выбор обработки по SNI/IP, TLS-контекст с сертификатом | `listeners[].hostname`, `tls.certificateRefs` |
| Route | соответствие host/path/headers → cluster, редиректы | `HTTPRoute.rules` |
| Cluster | группа backend, балансировка, таймауты, health checks | `backendRefs` → Service |
| Endpoint | IP:port конкретного пода | EndpointSlice сервиса |

## 2. xDS: конфиг по API

Envoy получает каждый слой из отдельного API: LDS (listeners), RDS (routes), CDS (clusters), EDS (endpoints), SDS (secrets, сертификаты). Control plane шлёт изменения, Envoy применяет их на лету, не разрывая уже установленные соединения.

## 3. Envoy в Cilium

```mermaid
flowchart LR
    GW["Gateway + HTTPRoute"] -->|operator| CEC["CiliumEnvoyConfig"]
    CEC -->|agent, xDS| EN["cilium-envoy (DaemonSet)"]
    VIP["трафик на LB IP"] -->|eBPF перенаправляет| EN
    EN --> PODS["поды backend"]
```

- Cilium создаёт Service `cilium-gateway-<имя>` типа LoadBalancer. Его endpoint — заглушка `192.192.192.192:9999`: настоящего пода за ним нет, трафик на этот IP eBPF перехватывает и отдаёт локальному Envoy.
- Сертификаты из `certificateRefs` operator синхронизирует в namespace `cilium-secrets` (имена `cilium-sync-secret-<hash>`), а Envoy получает их через SDS.

> [!warning] HTTPS без сертификата
> Если у listener `protocol: HTTPS`, но нет `tls.certificateRefs`, Envoy не может завершить TLS и **сбрасывает соединение** на ClientHello. `curl` выдаёт `exit=35`, а nginx перед ним пишет `recv() failed (104: Connection reset by peer)`. При этом статус Gateway может показывать `Programmed=True`.

## 4. Отладка

```bash
kubectl get ciliumenvoyconfig -A                         # во что превратился Gateway
kubectl -n kube-system logs ds/cilium-envoy | tail       # ошибки Envoy
kubectl -n cilium-secrets get secret                     # синхронизированные сертификаты
```

## Связи

- [[Kubernetes Ingress MOC]]
- [[Cilium — архитектура]] | [[Gateway API — модель и ресурсы]]
- [[Reverse proxy — L4 и L7]]
- [[K8s Hard Way MOC]]

## Источники

- https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/arch_overview
- https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol
- https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/
