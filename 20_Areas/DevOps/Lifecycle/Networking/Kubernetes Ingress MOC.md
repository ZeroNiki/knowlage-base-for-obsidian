---
cssclasses:
  - dashboard
banner: "![[gruv-material-texture.png]]"
---
# Kubernetes Ingress MOC

> Роль: путь трафика снаружи до пода — proxy перед кластером, внешний IP (LB-IPAM + L2), Gateway API на Cilium и Envoy, TLS.

> "Пакет не знает, что такое Kubernetes. Он знает только IP, MAC и порт, а всё остальное — договорённости, которые кто-то должен исполнить."

---

## Путь трафика
> [!info] Кто за что отвечает
> ```mermaid
> flowchart LR
>     C[Клиент] -->|L4| P["proxy<br/>nginx stream"]
>     P -->|ARP → VIP| L2["Cilium L2<br/>LB-IPAM"]
>     L2 --> GW["Gateway<br/>Envoy"]
>     GW -->|HTTPRoute| S[Service]
>     S --> Pod[Pods]
> ```

## Теория
> [!abstract] Как это устроено
> - **Proxy:** [[Reverse proxy — L4 и L7]] | [[Proxy server]] (forward proxy) | [[HA Proxy]]
> - **Gateway API:** [[Gateway API — модель и ресурсы]] | [[Ingress vs Gateway API]] (проблемы Ingress, аннотации, NGF vs Cilium, CKA) | [[Envoy]]
> - **Cilium:** [[Cilium — архитектура]] | [[Cilium LB-IPAM и L2 Announcements]] | [[eBPF]] | [[CNI]]
> - **Основа:** [[Сетевая архитектура Kubernetes]] (Services, Ingress, kube-proxy)
> - **DNS:** [[DNS в Kubernetes и CoreDNS]] (имена сервисов и подов, resolv.conf, Corefile)
> - **Сегментация:** [[NetworkPolicy]] (кто к кому может ходить внутри кластера)

## Практика: мой стенд (kubeadm + Vagrant)
> [!success] Пошагово
> - **Обзор и разбор поломок:** [[Стенд kubeadm с Cilium и proxy]]
> - **Кластер:** [[Cilium и Gateway API на kubeadm]]
> - **Proxy:** [[nginx stream proxy перед Gateway]] (в том числе SNI-маршрутизация на RustFS)
> - **HTTPS:** [[TLS для Gateway API со своим CA]]

## Хранилище за proxy и приложение в кластере
> [!abstract] RustFS + Go API
> - **Теория:** [[RustFS]] | [[RustFS — архитектура и хранение на диске]] | [[S3 API и подпись SigV4]]
> - **Практика:** [[RustFS на стенде — установка и настройка]] (`s3.lab.local`, `s3-console.lab.local`) | [[Go API для RustFS]] (`rustfs-test.lab.local`)

## Практика: другие стенды
> [!example] То же в других условиях
> - **Kubernetes The Hard Way:** [[Gateway API на Cilium (KTHW)]]
> - **k3s + Ingress-NGINX + cert-manager:** [[Архитектурный стандарт Автоматизация жизненного цикла TLS-сертификатов в Kubernetes k3s]]
> - **nginx с TLS на proxy (L7):** [[Outline ручная установка с LDAP и Keycloak]]

## Частые ловушки
> [!warning] Что уже ломалось
> - После `helm upgrade` Cilium не перезапустил агенты, и L2 не работает: [[Cilium — архитектура]]
> - `kubeadm init` взял DHCP-адрес `eth0`: [[Стенд kubeadm с Cilium и proxy]]
> - HTTPS-listener без сертификата при статусе `Programmed=True`: [[Envoy]]
> - nginx `stream` в `conf.d/`, нет `events {}`, `reload` после смены модулей: [[nginx stream proxy перед Gateway]]
> - `/` в access key ломает подпись SigV4, и консоль RustFS не пускает: [[S3 API и подпись SigV4]]
> - `curl: (60)` — хост не доверяет своему CA: [[TLS для Gateway API со своим CA]]
> - Ключи в Docker-образе через `COPY .env`: [[Go API для RustFS]]

---
См. также: [[Kubernetes MOC]] | [[K8s Hard Way MOC]] | [[DevOps MOC]] | [[Networking MOC]]
