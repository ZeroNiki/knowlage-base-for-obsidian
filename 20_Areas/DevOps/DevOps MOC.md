---
cssclasses:
  - dashboard
banner: "![[gruv-material-texture.png]]"
---
#  DevOps MOC

> "DevOps — это не инструмент, а культура взаимодействия между разработкой и эксплуатацией."

---

##  Навигация и Основы
> [!info] Общая карта
> - [[DevOps]] (Фундаментальная теория)

##  Runtime & Orchestration
> [!abstract] Контейнеризация и K8s
> - **База:** [[Глубокий технический гайд по контейнеризации]] | [[OCI]]
> - **Docker:** [[Оркестрация]] | [[Docker MOC]] (вся база, Compose, Swarm, Hard Way — внутри)
> - **Kubernetes (K3s):** [[Kubernetes MOC]] (K8s Hard Way, AdvKuberK3s, kubeadm, общие заметки — внутри)
> - **Advanced (без своего MOC):** [[Кворум]], [[Tier III]], [[HA Proxy]], [[High Availability]], [[Kubernetes HA]], [[Сетевая архитектура Kubernetes]]
> - **Ingress и Proxy:** [[Kubernetes Ingress MOC]] (reverse proxy, Gateway API, Cilium, TLS — внутри)

##  Storage
> [!example] Объектное хранилище (S3)
> - **RustFS:** [[RustFS]] (обзор и режимы) | [[RustFS — архитектура и хранение на диске]] | [[S3 API и подпись SigV4]]
> - **Практика:** [[RustFS на стенде — установка и настройка]] | [[Go API для RustFS]]

> [!info] Блочное хранилище в Kubernetes (CSI)
> - **Локальные тома:** [[TopoLVM]] (динамические PV из LVM, Storage Capacity Tracking) | основа: [[LVM]]

##  Outline (стенд)
> [!success] Self-hosted база знаний
> - **Установка:** [[Outline ручная установка с LDAP и Keycloak]] (3 ВМ, nginx + свой CA, OpenLDAP → Keycloak → OIDC)
> - **API:** [[Outline API загрузка Markdown и работа с документами]] (импорт .md, документы, коллекции, массовая загрузка)

##  Infrastructure as Code (IaC)
> [!check] Инструменты автоматизации
> - **Методология:** [[Методологии и инструменты Infrastructure as Code]]
> - **Terraform:** [[Terraform cheatsheet small]]
> - **Ansible:** [[ANSIBLE]], [[Ansible cheetSheet]], [[Ansible Стратегия масштабируемой автоматизации]]
> - **Синтез:** [[Архитектурная битва и синергия Terraform & Ansible]]

##  Lifecycle & CI/CD
> [!tip] Культура и процессы
> - [[CICD]], [[Непрерывная поставка и культура DevOps]]
> - [[Стратегии тестирования в CI-CD]]

##  Messaging & Data
> [!code] Брокеры
> - **Kafka:** [[Kafka]], [[Kafka the def guide]]
> - **RabbitMQ:** [[RabbitMQ]], [[RabbitMQ in depth]]
> - **Comparison:** [[RabbitMQ vs Kafka]]

## ️ Observability & Security
> [!warning] Мониторинг и логи
> - **Мониторинг и логи:** [[Observability MOC]] (Grafana, Prometheus, troubleshooting-кейсы — внутри)
> - **Secrets (без своего MOC):** [[Архитектура HashiCorp Vault|HashiCorp Vault Architecture]], [[Динамические движки секретов в HashiCorp Vault]], [[Интеграция HashiCorp Vault с Kubernetes]], [[Управление идентичностью в HashiCorp Vault]]
> - **Identity / SSO (стенд):** [[Outline ручная установка с LDAP и Keycloak]] (OpenLDAP → Keycloak → OIDC, nginx + свой CA, Vagrant)

## ️ Version Control (Git and GitOps)
> [!done] Гитизация
> - [[GIT Глубокое погружение в архитектуру и процессы]]
> - [[Архитектурный разбор контентно-адресуемой системы]]
> - [[GitOps Overview]]
> - [[Git Expert Cheat Sheet]]
> - [[Архитектура Argo CD]]
> - [[Пошаговое практическое руководство]]
> - [[Синхронизация и управление состоянием в Argo CD]]