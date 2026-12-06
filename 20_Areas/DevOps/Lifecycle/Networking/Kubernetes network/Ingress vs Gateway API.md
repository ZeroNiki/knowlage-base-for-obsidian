---
title: "Ingress vs Gateway API"
aliases:
  - Ingress или Gateway API
  - NGINX Gateway Fabric vs Cilium
tags:
  - area/devops
  - topic/kubernetes
  - topic/networking
  - topic/gateway-api
  - topic/cka
type: theory
status: draft
created: 2026-11-29
updated: 2026-11-29
---

# Ingress vs Gateway API

> [!abstract] Кратко
> Ingress описывает только маршрутизацию HTTP по host и path плюс TLS. Всё остальное каждый контроллер добавлял через свои аннотации, поэтому конфигурация не переносится и не проверяется. Gateway API переносит эти возможности в типизированные поля API и делит один объект на ресурсы по ролям. Устройство самих ресурсов описано в [[Gateway API — модель и ресурсы]].

## 1. Проблемы Ingress

1. **Узкая спецификация.** В стандарте есть только host, path, TLS и backend. Rewrite, таймауты, canary, заголовки, CORS делаются аннотациями, и у каждого контроллера они свои.
2. **Аннотации — это строки без схемы.** kube-apiserver не проверяет ни ключ, ни значение. Если в имени аннотации опечатка, ошибки не будет, просто ничего не произойдёт. При смене контроллера все аннотации приходится переписывать.
3. **Один объект на всех.** Порты, TLS и маршруты приложения лежат в одном ресурсе. Права администратора и разработчика нормально не разделить.
4. **Только HTTP(S).** TCP, UDP и gRPC в спецификации нет. В ingress-nginx TCP пробрасывают через отдельный ConfigMap.
5. **Ingress API заморожен.** В документации kubernetes.io написано, что новых возможностей в нём не будет, и рекомендуется Gateway API. Ресурс не deprecated и продолжает работать.

> [!warning] Не проверено
> SIG Network объявила о прекращении развития проекта ingress-nginx. Точные сроки нужно сверить с блогом kubernetes.io.

## 2. Сравнение на задачах

| Задача | Ingress (ingress-nginx) | Gateway API |
|---|---|---|
| Rewrite пути | аннотация `nginx.ingress.kubernetes.io/rewrite-target` | filter `URLRewrite` |
| Добавить заголовок | аннотация или configuration-snippet | filter `RequestHeaderModifier` |
| Canary 90/10 | второй Ingress с аннотациями `canary`, `canary-weight` | `weight` у двух `backendRefs` в одном правиле |
| Маршрут по заголовку или методу | аннотации | `matches.headers`, `matches.method` |
| TCP / gRPC | ConfigMap / аннотации | `TCPRoute`, `GRPCRoute` |
| Проверка | никакой, ошибка видна только по поведению | схема CRD + `status.conditions` у маршрута |
| Справка в терминале | нет, аннотации не входят в схему | `k explain httproute.spec --recursive` |

```yaml
# canary 90/10 без аннотаций
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web
spec:
  parentRefs:
  - name: main-gw
  hostnames: ["app.local"]
  rules:
  - matches:
    - path: {type: PathPrefix, value: /}
    backendRefs:
    - {name: web-v1, port: 80, weight: 90}
    - {name: web-v2, port: 80, weight: 10}
```

## 3. Аннотации Ingress: как найти и проверить

> [!info] Механизм
> Имя аннотации определяет ingress controller, а не Kubernetes. `k explain ing.metadata.annotations` покажет только `map[string]string`. Полный список поддерживаемых аннотаций есть только в документации конкретного контроллера.

Если документации нет под рукой, а Ingress ещё не создан:

```bash
# 1. Какой контроллер, а значит какой префикс (nginx.ingress.kubernetes.io/, ingress.cilium.io/ ...)
k get ingressclass
k get po -A | grep -i -e ingress -e traefik -e cilium

# 2. Готовые примеры в живых объектах
k get ing -A -o yaml | grep -A10 'annotations:'

# 3. Не изменён ли префикс флагом контроллера
k get deploy -n ingress-nginx ingress-nginx-controller -o yaml | grep -A20 'args:'   # --annotations-prefix

# 4. Создать и проверить результат, а не только то, что объект создался
k create ingress web --class=nginx --rule="app.local/api=api-svc:80" \
  --annotation nginx.ingress.kubernetes.io/rewrite-target=/ $do > ing.yaml
k exec -n ingress-nginx deploy/ingress-nginx-controller -- cat /etc/nginx/nginx.conf | grep -n rewrite
```

> [!tip] На экзамене
> Имя аннотации обычно даётся в условии. Пример `minimal-ingress` на странице **Ingress** на kubernetes.io уже содержит `nginx.ingress.kubernetes.io/rewrite-target: /`.

## 4. Реализации: NGINX Gateway Fabric и Cilium

Gateway API — только спецификация. YAML у реализаций почти одинаковый, отличается `gatewayClassName`. Разница в том, где и чем проксируется трафик.

```mermaid
flowchart LR
    subgraph NGF["NGINX Gateway Fabric"]
        C1[Клиент] --> S1["Service<br/>LB / NodePort"] --> N["Pod с nginx<br/>(Deployment)"] --> P1[Pod приложения]
    end
    subgraph CIL["Cilium"]
        C2[Клиент] --> S2["Service<br/>cilium-gateway-&lt;name&gt;"] --> E["eBPF → Envoy<br/>на узле"] --> P2[Pod приложения]
    end
```

| | NGINX Gateway Fabric | Cilium |
|---|---|---|
| Прокси | nginx | [[Envoy]] |
| Где работает прокси | отдельные Pod'ы (Deployment) | на каждом узле (`cilium-envoy`) |
| Зависимость от CNI | работает с любым CNI | Cilium должен быть CNI, нужны `kubeProxyReplacement=true` и `gatewayAPI.enabled=true` |
| Внешний IP | Service, который настраивают сами | Service LoadBalancer создаётся сам, IP выдаёт [[Cilium LB-IPAM и L2 Announcements\|LB-IPAM]] или облако |
| GatewayClass / controllerName | `nginx` | `cilium` / `io.cilium/gateway-controller` |
| Расширения сверх спецификации | свои CRD-политики (`ClientSettingsPolicy`, `NginxProxy`, snippets) | `CiliumEnvoyConfig`, L7-правила в `CiliumNetworkPolicy` |
| Наблюдаемость | логи и метрики nginx | Hubble, L7-потоки |

> [!warning] Не проверено
> Названия CRD-расширений NGF и то, что в последних версиях NGF создаёт по Deployment с nginx на каждый Gateway, записаны по памяти. Сверить с документацией нужной версии.

> [!example] Мой стенд
> На kubeadm-стенде стоит реализация Cilium: [[Cilium и Gateway API на kubeadm]]. nginx там стоит **снаружи** как L4 stream proxy ([[nginx stream proxy перед Gateway]]) и Gateway API не реализует.
> ```bash
> k get gatewayclass -o wide
> k get svc -A | grep cilium-gateway
> k get po -n kube-system -l k8s-app=cilium-envoy -o wide
> ```

## 5. Что будет на CKA

В curriculum **v1.37** (`cncf/curriculum`, проверено 2026-11-29) в домене Services & Networking (20%) есть оба пункта: «Use the Gateway API to manage Ingress traffic» и «Know how to use Ingress controllers and Ingress resources». Конкретная реализация (NGF, Cilium, Envoy Gateway) в curriculum **не указана**: на экзамене она уже установлена, класс смотреть через `k get gatewayclass`.

Типичные задачи:
- `Gateway` с HTTP или HTTPS listener (TLS через Secret в `certificateRefs`);
- `HTTPRoute` к Service по host и path;
- перевести существующий Ingress на Gateway + HTTPRoute с тем же поведением;
- разделить трафик по `weight` или маршрутизировать по заголовку.

> [!tip] Как решать быстрее
> - Реализация на экзамене не важна. Имя класса берите из кластера командой `k get gatewayclass`.
> - Императивной команды `k create httproute` нет, YAML пишется руками. Поля смотрите через `k explain gateway.spec.listeners`, `k explain httproute.spec.rules --recursive`.
> - После `apply`: `k describe gateway` (`Programmed`), `k describe httproute` (`Accepted`, `ResolvedRefs`).
> - Не используйте CRD конкретной реализации, если их не требует условие.
> - Входит ли gateway-api.sigs.k8s.io в список разрешённых ресурсов экзамена, нужно проверить на странице CKA у Linux Foundation.

## Связи
- [[Kubernetes Ingress MOC]]
- [[Gateway API — модель и ресурсы]]: ресурсы, привязка маршрутов, TLS, статусы
- [[Сетевая архитектура Kubernetes]]: Services и Ingress
- [[Cilium — архитектура]] | [[Envoy]]
- [[Настройка терминала и vim для CKA]]

## Источники
- https://kubernetes.io/docs/concepts/services-networking/ingress/
- https://kubernetes.io/docs/concepts/services-networking/gateway/
- https://gateway-api.sigs.k8s.io/
- https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/
- https://docs.nginx.com/nginx-gateway-fabric/
- https://github.com/cncf/curriculum
