---
cssclasses:
  - dashboard
banner: "![[gruv-material-texture.png]]"
---
# 🧩 Kubernetes MOC

> "Kubernetes не запускает код сам — он описывает, в каком состоянии мир должен быть, и без устали приводит его к этому состоянию."

---

## AdvKuberK3s
> [!abstract] Продвинутый K3s и экосистема инструментов
> - [[AdvKuberK3s MOC]]

## K8s Hard Way
> [!info] Ручная установка "the hard way"
> - [[K8s Hard Way MOC]]

## KubeADM
> [!check] Эксплуатация production-кластера через kubeadm
> - **Etcd:** [[Администрирование etcd]]
> - **RBAC:** [[Практическая с RBAC]]
> - **Control Plane:** [[Управление компонентами control plane]]
> - **Установка:** [[Установка и Troubleshooting]]

## CKA
> [!todo] Подготовка к экзамену
> - **Скорость:** [[Быстрое решение задач CKA]] | [[Настройка терминала и vim для CKA]]
> - **Сеть:** [[NetworkPolicy]] | [[DNS в Kubernetes и CoreDNS]] | [[Ingress vs Gateway API]]
> - **Расширение API:** [[Custom controllers и Operator pattern]]
> - **Storage:** [[TopoLVM]] (StorageClass, CSI, WaitForFirstConsumer на примере LVM)

## Resizing
> [!tip] Автомасштабирование
> - [[HPA]] | [[VPA]]

## Мой кластер
> [!success] Практика: собственный кластер на kubeadm
> - **Отчёт:** [[Стенд kubeadm с Cilium и proxy]]
> - **Сеть и вход:** [[Kubernetes Ingress MOC]] | [[Cilium и Gateway API на kubeadm]] | [[nginx stream proxy перед Gateway]] | [[TLS для Gateway API со своим CA]]
> - **Компоненты:** [[RustFS на стенде — установка и настройка]] | [[Go API для RustFS]] (приложение в кластере)

## Общие заметки
> [!example] Базовые концепты и сравнения
> - [[K8s это]] | [[Дополнительная информация о Kubernetes]] | [[Usage]] | [[Аттрибуты из манифеста на примере]] | [[Механизмы продвинутого планирования в Kubernetes]] | [[Стратегии развертывания]] | [[Docker Compose vs Kubernetes]]

---
См. также: [[DevOps MOC]]
