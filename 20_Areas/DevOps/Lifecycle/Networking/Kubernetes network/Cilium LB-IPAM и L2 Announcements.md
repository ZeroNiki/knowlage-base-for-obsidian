---
title: "Cilium LB-IPAM и L2 Announcements"
aliases:
  - LB-IPAM
  - L2 Announcements
tags:
  - area/devops
  - topic/kubernetes
  - topic/networking
  - topic/cilium
type: theory
status: draft
created: 2026-11-01
updated: 2026-11-01
---

# Cilium LB-IPAM и L2 Announcements

> [!abstract] Кратко
> В облаке IP для Service типа `LoadBalancer` выдаёт облачный балансировщик. На железе и в Vagrant этим занимаются две функции Cilium: **LB-IPAM** выбирает IP из пула и записывает его в Service, а **L2 Announcements** заставляет одну из нод отвечать на ARP за этот IP, чтобы трафик из локальной сети пришёл в кластер. Вместе они заменяют MetalLB.

---

## 1. Две независимые задачи

Аналогия: LB-IPAM — это администрация, которая присвоила дому номер. L2 Announcements — это человек, который выходит к почтальону, когда тот спрашивает «кто живёт в доме №100?». Номер может быть присвоен, но если никто не выходит, почту не доставят.

| | LB-IPAM | L2 Announcements |
|---|---|---|
| Кто делает | `cilium-operator` | `cilium-agent` на нодах |
| Ресурс | `CiliumLoadBalancerIPPool` | `CiliumL2AnnouncementPolicy` |
| Результат | `status.loadBalancer.ingress[].ip` у Service (`EXTERNAL-IP`) | нода отвечает на ARP-запросы своим MAC |
| Включение | работает, если есть хотя бы один пул | `l2announcements.enabled: true` + **рестарт агентов** |
| Если не работает | `EXTERNAL-IP <pending>` | IP выдан, но в `ip neigh` у соседей `FAILED` |

## 2. Как трафик доходит до VIP

```mermaid
sequenceDiagram
    participant P as proxy (192.168.56.12)
    participant W as worker (держит lease)
    participant M as master
    P->>P: нужен 192.168.56.100, MAC неизвестен
    P-->>W: ARP: who-has 192.168.56.100? (broadcast)
    P-->>M: ARP: who-has 192.168.56.100? (broadcast)
    W->>P: ARP reply: 192.168.56.100 is-at <MAC eth1 worker>
    Note over M: молчит, lease не у него
    P->>W: TCP SYN на 192.168.56.100:80
    W->>W: eBPF: LoadBalancer → Envoy / поды (могут быть на другой ноде)
```

- Отвечает **только одна** нода, та, что держит Lease. Поэтому весь входящий трафик сервиса идёт через неё, и это не балансировка между нодами.
- С `externalTrafficPolicy: Cluster` (так по умолчанию у Service от Gateway) нода передаёт трафик дальше на любую ноду, где есть backend.

## 3. Lease: кто отвечает и как переключается

Для каждого сервиса агенты выбирают лидера через Kubernetes Lease `cilium-l2announce-<namespace>-<service>` в `kube-system`.

| Параметр | По умолчанию | Смысл |
|---|---|---|
| `l2announcements.leaseDuration` | 15s | столько lease считается действующим без продления |
| `l2announcements.leaseRenewDeadline` | 5s | за это время лидер должен успеть продлить |
| `l2announcements.leaseRetryPeriod` | 2s | как часто кандидаты пробуют забрать lease |

Если нода-лидер упала, примерно через `leaseDuration` lease забирает другая нода. Она отправляет gratuitous ARP, и соседи обновляют MAC в своих ARP-таблицах.

> [!tip] Нагрузка на API
> Каждый lease продлевается запросами к apiserver раз в несколько секунд, а при многих сервисах это много запросов. Поэтому в документации рекомендуют поднять лимиты клиента: `k8sClientRateLimit.qps` / `burst`.

## 4. Ресурсы

```yaml
apiVersion: cilium.io/v2alpha1
kind: CiliumLoadBalancerIPPool
metadata:
  name: lab-pool
spec:
  blocks:
    - start: 192.168.56.100        # диапазон из той же L2-сети, что и ноды,
      stop: 192.168.56.110         # но вне адресов, занятых Vagrant/DHCP
---
apiVersion: cilium.io/v2alpha1
kind: CiliumL2AnnouncementPolicy
metadata:
  name: lab-l2
spec:
  interfaces:
    - ^eth1$                       # regex. Интерфейс должен входить и в devices
  loadBalancerIPs: true
  # nodeSelector / serviceSelector: можно ограничить ноды и сервисы
```

> [!warning] Требования
> - Включён `kubeProxyReplacement`.
> - Интерфейс из `interfaces` есть в `devices` агента.
> - Пул лежит в той же L2-сети (тот же broadcast-домен), что и клиенты: ARP не проходит через маршрутизатор.

## 5. Диагностика по шагам

```bash
kubectl get svc -A | grep LoadBalancer                 # 1. IP выдан? (<pending> → смотри пул)
kubectl get ciliumloadbalancerippool                   #    CONFLICTING=False, IPS AVAILABLE > 0
kubectl -n kube-system get lease | grep l2announce     # 2. есть lease и HOLDER?
kubectl -n kube-system exec ds/cilium -c cilium-agent -- \
  cilium-dbg config -a | grep EnableL2Announcements    # 3. в агенте true? (false → rollout restart)
ip neigh show 192.168.56.100                           # 4. на клиенте: MAC ноды-лидера, а не FAILED
```

## Связи

- [[Kubernetes Ingress MOC]]
- [[Cilium — архитектура]]: почему нужен рестарт агентов после `helm upgrade`
- [[Gateway API — модель и ресурсы]]: Gateway получает IP именно так
- [[Cilium и Gateway API на kubeadm]]: практика

## Источники

- https://docs.cilium.io/en/stable/network/lb-ipam/
- https://docs.cilium.io/en/stable/network/l2-announcements/
