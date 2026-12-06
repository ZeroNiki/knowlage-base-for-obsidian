---
title: "Cilium и Gateway API на kubeadm"
aliases: []
tags:
  - area/devops
  - topic/kubernetes
  - topic/cilium
  - topic/gateway-api
type: howto
status: draft
created: 2026-11-01
updated: 2026-11-01
---

# Cilium и Gateway API на kubeadm

> [!abstract] Кратко
> Пошагово: kubeadm-кластер без kube-proxy → CRD Gateway API → Cilium через Helm с kube-proxy replacement, Gateway API и L2 Announcements → LB-пул и L2-политика → Gateway, HTTPRoute и тестовое приложение. После каждого шага указано, как проверить результат. Стенд описан в [[Стенд kubeadm с Cilium и proxy]].

---

## 0. Условия

- Ноды подготовлены (swap, модули, sysctl, containerd): это делает Vagrantfile стенда.
- У kubelet задан `--node-ip=192.168.56.x`, иначе он анонсирует IP служебной сети `eth0`.
- Манифесты лежат в git-репозитории стенда, а не в `/root` на ВМ: они переживут `vagrant destroy`.

## 1. Control plane без kube-proxy

```bash
# master
sudo kubeadm init \
  --apiserver-advertise-address=192.168.56.10 \
  --control-plane-endpoint=192.168.56.10 \
  --skip-phases=addon/kube-proxy

mkdir -p ~/.kube && sudo cp /etc/kubernetes/admin.conf ~/.kube/config && sudo chown "$(id -u):$(id -g)" ~/.kube/config
kubeadm token create --print-join-command        # выполнить на worker через sudo
```

| Флаг | Зачем |
|---|---|
| `--apiserver-advertise-address` | без него kubeadm берёт IP интерфейса с маршрутом по умолчанию, то есть DHCP-адрес `eth0`. Сертификат, etcd и все kubeconfig окажутся привязаны к адресу, который меняется |
| `--control-plane-endpoint` | стабильная точка входа в API. Позволит добавить ещё control plane без перевыпуска сертификатов |
| `--skip-phases=addon/kube-proxy` | сервисы будет обслуживать Cilium |

**Проверка:**
```bash
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -ext subjectAltName   # есть 192.168.56.10
kubectl get nodes -o wide       # ноды NotReady, пока нет CNI. Это нормально
```

> [!warning] После каждого `kubeadm reset` + `init`
> Создаётся новый CA. Старый `~/.kube/config` даст `x509: certificate signed by unknown authority`, поэтому `admin.conf` нужно скопировать заново.

## 2. CRD Gateway API

CRD ставятся **до** Cilium: при старте operator проверяет, есть ли они, и только тогда включает контроллер Gateway. Версия должна подходить к версии Cilium: для 1.20.x это v1.6.3.

```bash
GW=https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard
for crd in gatewayclasses gateways httproutes referencegrants grpcroutes \
           backendtlspolicies tlsroutes listenersets tcproutes udproutes; do
  kubectl apply --server-side -f "$GW/gateway.networking.k8s.io_${crd}.yaml"
done
```
**Проверка:** `kubectl get crd | grep gateway.networking.k8s.io` должен показать 10 CRD. В v1.6.3 все они в канале `standard` с версией `v1` (у GatewayClass, Gateway, HTTPRoute и ReferenceGrant также обслуживается `v1beta1`).

## 3. Cilium через Helm

`values.yaml`:
```yaml
kubeProxyReplacement: true
k8sServiceHost: 192.168.56.10      # без kube-proxy агенту нужен прямой адрес API
k8sServicePort: 6443

devices: eth1                       # private network, а не служебный eth0
ipam:
  operator:
    clusterPoolIPv4PodCIDRList: ["10.244.0.0/16"]   # по умолчанию 10.0.0.0/8 перекрывает 10.96.0.0/12

gatewayAPI:
  enabled: true
l2announcements:
  enabled: true
externalIPs:
  enabled: true
k8sClientRateLimit:                 # L2-lease часто обращаются к API
  qps: 20
  burst: 40

rollOutCiliumPods: true             # перезапускать агенты при изменении конфига
operator:
  rollOutPods: true
```

```bash
helm repo add cilium https://helm.cilium.io/ && helm repo update
helm upgrade --install cilium cilium/cilium --version 1.20.4 -n kube-system -f values.yaml
cilium status --wait
```
`--version` указываю всегда, иначе следующий `upgrade` незаметно поставит новую минорную версию.

**Проверка:**
```bash
kubectl get nodes                                    # Ready
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg status | grep -E 'KubeProxyReplacement|IPAM'
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg config -a | grep EnableL2Announcements   # true
kubectl get gatewayclass cilium                      # ACCEPTED True
```

> [!warning] `helm upgrade` без перезапуска подов
> Если `rollOutCiliumPods` не включён, после каждого `helm upgrade` нужно выполнять `kubectl -n kube-system rollout restart ds/cilium deploy/cilium-operator`. Иначе агенты продолжат работать со старым конфигом. Подробнее в [[Cilium — архитектура]].

## 4. LB-пул и L2-политика

```yaml
# lb-ip-pool.yaml
apiVersion: cilium.io/v2alpha1
kind: CiliumLoadBalancerIPPool
metadata:
  name: lab-pool
spec:
  blocks:
    - start: 192.168.56.100
      stop: 192.168.56.110
---
# l2-announcement-policy.yaml
apiVersion: cilium.io/v2alpha1
kind: CiliumL2AnnouncementPolicy
metadata:
  name: lab-l2
spec:
  interfaces:
    - ^eth1$
  loadBalancerIPs: true
```
**Проверка:** `kubectl get ciliumloadbalancerippool`: `CONFLICTING False`. Как это устроено: [[Cilium LB-IPAM и L2 Announcements]].

## 5. Gateway

```yaml
# gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main-gw
  namespace: default
spec:
  gatewayClassName: cilium
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
```
Listener `https` добавляется **вместе с сертификатом**: [[TLS для Gateway API со своим CA]]. HTTPS без `certificateRefs` сбрасывает соединения.

**Проверка:**
```bash
kubectl get gateway main-gw                   # ADDRESS 192.168.56.100, PROGRAMMED True
kubectl get svc cilium-gateway-main-gw        # LoadBalancer, EXTERNAL-IP из пула
kubectl -n kube-system get lease | grep l2announce   # HOLDER: одна из нод
```

## 6. Тестовое приложение и HTTPRoute

```yaml
# demo.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels: { app: demo }
  template:
    metadata:
      labels: { app: demo }
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - { name: http, containerPort: 80 }
          readinessProbe:
            httpGet: { path: /, port: http }
          resources:
            requests: { cpu: 50m, memory: 32Mi }
            limits: { memory: 64Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: demo-svc
  namespace: default
spec:
  selector: { app: demo }
  ports:
    - { name: http, port: 80, targetPort: http }
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: demo
  namespace: default
spec:
  parentRefs:
    - name: main-gw
      sectionName: http
  hostnames: [app.lab.local]
  rules:
    - matches:
        - path: { type: PathPrefix, value: / }
      backendRefs:
        - name: demo-svc
          port: 80
```

**Цепочка, где всё должно совпасть:** `parentRefs` → Gateway/listener, `backendRefs.name/port` → Service, `selector` → labels подов, `targetPort: http` → имя порта контейнера.

**Проверка:**
```bash
kubectl get endpointslice -l kubernetes.io/service-name=demo-svc   # 2 адреса подов
kubectl get httproute demo -o jsonpath='{range .status.parents[*].conditions[*]}{.type}={.status} {end}'   # Accepted=True ResolvedRefs=True
curl -H 'Host: app.lab.local' http://192.168.56.100/      # 200
curl http://192.168.56.100/                               # 404: Host не совпал, и это правильно
```

## 7. Уборка после `cilium connectivity test`

Тест оставляет неймспейсы `cilium-test-*` с подами:
```bash
kubectl get ns | grep cilium-test
kubectl delete ns cilium-test-1 cilium-test-ccnp1 cilium-test-ccnp2   # имена из вывода выше
```

## Связи

- [[Kubernetes Ingress MOC]]
- [[Стенд kubeadm с Cilium и proxy]]
- [[Cilium — архитектура]] | [[Cilium LB-IPAM и L2 Announcements]] | [[Gateway API — модель и ресурсы]]
- [[nginx stream proxy перед Gateway]]: следующий шаг
- [[Gateway API на Cilium (KTHW)]]: то же на стенде Kubernetes The Hard Way

## Источники

- https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/
- https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/
- https://docs.cilium.io/en/stable/network/l2-announcements/
- https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/
