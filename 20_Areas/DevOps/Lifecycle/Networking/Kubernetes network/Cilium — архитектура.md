---
title: "Cilium — архитектура"
aliases:
  - Cilium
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

# Cilium — архитектура

> [!abstract] Кратко
> Cilium сам себя описывает как «networking, observability, and security solution with an eBPF-based dataplane». В Kubernetes он работает как CNI на [[eBPF]]: даёт подам IP-адреса и сеть между нодами, может полностью заменить `kube-proxy` и включает Gateway API, L2-анонсы, LoadBalancer IPAM и наблюдаемость (Hubble). Вместо длинных цепочек iptables он загружает в ядро небольшие eBPF-программы, которые работают с хэш-таблицами.

---

## 1. Суть на пальцах

Классический стек похож на письмо, которое проходит через несколько почтовых отделений: `kube-proxy` пишет тысячи правил iptables, и каждый пакет проверяется по ним по очереди. Cilium ставит «сортировщика» прямо у двери: eBPF-программа на интерфейсе смотрит в хэш-таблицу (BPF map) и сразу решает, куда отправить пакет.

## 2. Компоненты

```mermaid
flowchart TD
    subgraph CP["Control plane Cilium"]
        OP["cilium-operator (Deployment)<br/>IPAM: выдаёт ноде PodCIDR<br/>LB-IPAM: выдаёт IP сервисам<br/>Gateway API controller"]
    end
    subgraph Node["Каждая нода"]
        AG["cilium-agent (DaemonSet)<br/>загружает eBPF, ведёт BPF maps,<br/>L2-анонсы, политики"]
        EN["cilium-envoy (DaemonSet)<br/>L7: Gateway API, L7-политики"]
        BPF[("eBPF в ядре<br/>tc / XDP / socket")]
        AG --> BPF
        AG -- "xDS" --> EN
    end
    API[(kube-apiserver)] <--> OP
    API <--> AG
```

| Компонент | Что делает |
|---|---|
| `cilium-agent` | на каждой ноде: CNI для kubelet, загрузка eBPF, сервисы (вместо `kube-proxy`), NetworkPolicy, ответы на ARP для L2-анонсов |
| `cilium-operator` | один на кластер (2 реплики, работает leader): раздаёт PodCIDR нодам, IP для `LoadBalancer`, превращает Gateway/HTTPRoute в конфиг Envoy (`CiliumEnvoyConfig`) |
| `cilium-envoy` | L7-proxy на каждой ноде, отдельный DaemonSet (`external-envoy-proxy: true`) |
| Hubble (`hubble-relay`, `hubble-ui`) | наблюдаемость: потоки трафика, карта сервисов. Включается отдельно, на стенде не установлен |
| `cilium` CLI | утилита администратора: `cilium status`, `cilium connectivity test` |
| `cilium-dbg` | отладка внутри пода агента: `cilium-dbg status`, `cilium-dbg config -a` |

## 3. Ключевые режимы

### IPAM: откуда у пода IP

- **`cluster-pool`** (по умолчанию): operator выдаёт каждой ноде `/24` из общего пула, а агент раздаёт адреса подам на своей ноде.
- Пул задаётся в `ipam.operator.clusterPoolIPv4PodCIDRList`. **По умолчанию это `10.0.0.0/8`**, он перекрывает Service CIDR kubeadm `10.96.0.0/12`. Лучше сразу задать, например, `10.244.0.0/16`.

### Routing: как пакет попадает на другую ноду

| `routing-mode` | Как | Когда |
|---|---|---|
| `tunnel` (VXLAN/Geneve, по умолчанию) | пакет пода упаковывается в UDP между нодами | сеть между нодами ничего не знает о pod CIDR, подходит для лабораторий |
| `native` | пакеты идут как есть, маршруты к pod CIDR должны быть в сети | меньше накладных расходов, нужна настройка маршрутизации |

### kube-proxy replacement

При `kubeProxyReplacement: true` ClusterIP, NodePort и LoadBalancer обслуживает eBPF, а `kube-proxy` не нужен. Для kubeadm это `kubeadm init --skip-phases=addon/kube-proxy`.

| Трафик | Как Cilium балансирует |
|---|---|
| East-west (под → Service внутри кластера) | на уровне сокета: адрес Service подменяется на адрес пода прямо в `connect()`. До NAT по каждому пакету дело не доходит |
| North-south (снаружи → NodePort/LoadBalancer) | eBPF на интерфейсе (tc). Для больших нагрузок есть XDP, DSR и Maglev hashing |

> [!warning] Без kube-proxy агенту нужен прямой адрес API
> ClusterIP `kubernetes` (`10.96.0.1`) обслуживает сам Cilium. После перезагрузки ноды агент не может дойти до API через сервис, который сам ещё не поднял. Поэтому в values обязательно `k8sServiceHost` и `k8sServicePort`, то есть реальный IP и порт apiserver.

### devices

`devices` — интерфейсы, на которых Cilium обслуживает NodePort/LoadBalancer и L2-анонсы. В Vagrant с libvirt это `eth1` (private network), а не `eth0` (служебная NAT-сеть).

## 4. Как Cilium применяет конфиг

```mermaid
flowchart LR
    V[values.yaml] -->|helm upgrade| CM[ConfigMap cilium-config]
    CM -->|читается ТОЛЬКО при старте| AG[cilium-agent]
    CM -->|при старте| OP[cilium-operator]
```

> [!warning] ConfigMap изменился, а агент об этом не знает
> `helm upgrade` меняет `cilium-config`, но работающие поды Cilium его не перечитывают. Новая функция (например, `l2announcements`) включается только после рестарта. Признак в логах агента: `config-drift-checker ... Mismatch found`.
> Как исправить: `kubectl -n kube-system rollout restart ds/cilium deploy/cilium-operator`. Чтобы Helm перезапускал поды сам: `rollOutCiliumPods: true` и `operator.rollOutPods: true`.

## 5. Проверки

```bash
cilium status --wait                                    # общее состояние
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg status   # KubeProxyReplacement, IPAM, Routing
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg config -a | grep -i l2   # реальные значения в агенте
kubectl -n kube-system logs ds/cilium -c cilium-agent | grep "Mismatch found"            # рассинхрон с ConfigMap
cilium connectivity test                                # полный тест. После него остаются ns cilium-test-*
```

## Связи

- [[Kubernetes Ingress MOC]]
- [[Cilium LB-IPAM и L2 Announcements]]
- [[Gateway API — модель и ресурсы]]
- [[Envoy]] | [[eBPF]] | [[CNI]]
- [[Cilium и Gateway API на kubeadm]]: установка на моём стенде
- [[Kubeproxy]]: что заменяет Cilium

## Версии

На 2026-11-01 в README репозитория поддерживаются ветки v1.20 (последний патч `v1.20.4` от 2026-10-23), v1.19 и v1.18. Ветка `main` для продакшена не предназначена. На стенде стоит `1.20.4`.

## Источники

- https://github.com/cilium/cilium: самоописание, возможности, таблица релизов
- https://docs.cilium.io/en/stable/overview/component-overview/
- https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/
- https://docs.cilium.io/en/stable/network/concepts/ipam/cluster-pool/
- https://docs.cilium.io/en/stable/network/concepts/routing/
