---
title: "Custom controllers и Operator pattern"
aliases:
  - Custom controller
  - Operator pattern
  - Kubernetes operator
  - Operator Framework
  - OLM
  - Operator SDK
tags:
  - area/devops
  - topic/kubernetes
  - topic/crd
  - topic/cka
type: theory
status: draft
created: 2026-11-15
updated: 2026-11-15
---

# Custom controllers и Operator pattern

> [!abstract] Кратко
> CRD учит Kubernetes **хранить** новый тип объектов, а custom controller учит его **что-то с ними делать**. Без controller'а объект `Backup` просто лежит в etcd, и ни один бэкап не снимается. Operator — это CRD плюс controller, в который зашиты знания администратора конкретного приложения.

> [!info] Что уже есть в базе
> Цикл сверки встроенных controller'ов (WATCH → OBSERVE → DIFF → ACT) описан в [[Kube-controller-manager]]. Здесь разобрано то, чего там нет: свой controller, связь с CRD, устройство изнутри (informer, workqueue) и operator.

---

## 1. Суть на пальцах

CRD — это новый бланк заявки в бухгалтерии: «заявка на бэкап, поля: расписание, срок хранения». Бухгалтерия начинает принимать и подшивать такие заявки. Controller — это сотрудник, который регулярно открывает папку и сверяет: заявок на бэкап три, а настроенных задач две, значит, нужно настроить третью. Если сотрудника нет, заявки копятся, и ничего не происходит.

## 2. Из чего состоит связка

| Часть | Что делает | Где живёт |
|---|---|---|
| CRD | добавляет в API новый kind и схему | объект в etcd, обслуживает kube-apiserver |
| Custom Resource (CR) | конкретная заявка: `spec` = чего хочу, `status` = что получилось | объект в etcd |
| Controller | читает CR и создаёт или меняет обычные ресурсы | обычный Deployment в кластере со своим ServiceAccount и RBAC |

```mermaid
flowchart LR
    CRD["CRD<br/>backups.lab.example.com"] -. "регистрирует kind" .-> API[kube-apiserver]
    U[kubectl apply<br/>Backup nightly] --> API
    API <--> E[(etcd)]
    C["Controller<br/>Pod в кластере"] -- "watch Backup" --> API
    C -- "create CronJob<br/>ownerReference → Backup" --> API
    C -- "patch status" --> API
    API --> CJ[CronJob nightly-backup]
    CJ --> J[Job → Pod]
```

Controller **не встроен** в kube-controller-manager. Это обычная программа (обычно на Go), которая работает в Pod'е и общается с apiserver как клиент, точно так же, как `kubectl`.

## 3. Под капотом: informer, workqueue, reconcile

В Go всё это дают библиотеки `client-go` и `controller-runtime` (на ней построены Kubebuilder и Operator SDK).

```mermaid
sequenceDiagram
    participant API as kube-apiserver
    participant I as Informer<br/>(LIST + WATCH)
    participant Cache as Локальный кэш
    participant Q as Workqueue
    participant R as Reconcile(key)

    I->>API: LIST backups (один раз)
    I->>API: WATCH backups (постоянно)
    API-->>I: событие MODIFIED nightly
    I->>Cache: обновить объект
    I->>Q: положить ключ "lab-crd/nightly"
    Q->>R: выдать ключ worker'у
    R->>Cache: прочитать Backup (spec)
    R->>API: что реально есть? (CronJob)
    R->>API: create / update / delete
    R->>API: записать status
    alt ошибка
        R->>Q: вернуть ключ с backoff
    end
```

1. **Informer** один раз делает `LIST`, потом держит `WATCH`. Объекты лежат в локальном кэше, поэтому controller не нагружает apiserver запросами `GET` на каждое действие.
2. **Event handler** кладёт в **workqueue** только ключ `namespace/name`, без самого объекта и без описания, что изменилось. Если пришло несколько событий подряд для одного ключа, в очереди он окажется один раз.
3. **Reconcile(key)** выполняется одинаково на любое событие:
   - достать CR из кэша, это желаемое состояние;
   - посмотреть, что существует на самом деле;
   - устранить разницу;
   - записать результат в `status`.
4. **Ошибка — повтор.** Ключ возвращается в очередь с нарастающей задержкой. Кроме того, периодически выполняется полный resync.

> [!tip] Level-triggered, а не edge-triggered
> Reconcile не спрашивает «что изменилось?», он спрашивает «как должно быть и как есть сейчас?». Поэтому controller переживает пропущенные события, свои рестарты и ручные правки: при следующем проходе он всё равно приведёт мир к `spec`. Отсюда требование: reconcile должен быть **идемпотентным**, то есть повторный запуск без изменений ничего не делает.

### Механизмы, которыми controller пользуется

| Механизм | Зачем |
|---|---|
| `metadata.ownerReferences` | созданный CronJob помечается «принадлежит Backup/nightly». Удалишь Backup — garbage collector удалит и CronJob |
| `metadata.finalizers` | не даёт удалить CR, пока controller не уберёт внешнее (бакет в S3, DNS-запись). Пока finalizer висит, `k delete` ждёт |
| `status` subresource | разделение ответственности: пользователь пишет `spec`, controller пишет `status` |
| leader election (`Lease`) | при двух репликах controller'а работает одна, вторая ждёт, как у [[Kube-controller-manager]] |
| RBAC | controller работает от своего ServiceAccount, права выдаются ClusterRole, см. [[RBAC]] |

## 4. Operator pattern

Operator = CRD + custom controller, в который зашиты знания администратора конкретного приложения: как развернуть кластер PostgreSQL, как сделать failover, как обновиться без простоя, как снять бэкап.

| | Controller | Operator |
|---|---|---|
| Что знает | общая логика (метка на namespace, копия Secret) | эксплуатация конкретного приложения |
| Свои CRD | не обязательно | почти всегда |
| Примеры | встроенные: ReplicaSet, Deployment, Job | `tigera-operator` (Calico), cert-manager, CloudNativePG, Prometheus Operator |

Любой operator — это controller, но не любой controller — operator.

### Operator Framework

Набор open-source инструментов вокруг operator'ов. Аналогия: Operator SDK — это IDE и шаблон проекта, OLM — пакетный менеджер вроде `apt`, OperatorHub.io — репозиторий пакетов.

```mermaid
flowchart LR
    Dev[Разработчик] -- "operator-sdk init / create api" --> SDK[Operator SDK<br/>каркас на controller-runtime]
    SDK -- "make bundle" --> B["Bundle<br/>CSV + CRD + RBAC"]
    B --> Cat["Каталог<br/>OperatorHub.io / свой"]
    Cat -- CatalogSource --> OLM[OLM в кластере]
    Admin[Админ] -- Subscription --> OLM
    OLM -- "InstallPlan → CSV" --> Op[Operator Deployment]
    Op -- reconcile --> CR[Custom Resources]
```

**Operator SDK** — CLI, который генерирует проект. Informer, workqueue и leader election уже есть в каркасе (Kubebuilder + `controller-runtime`), а сам пишешь только `Reconcile`.

| Тип operator'а | Логика | Когда подходит |
|---|---|---|
| Go | код | полная свобода: failover, бэкапы, внешние API |
| Ansible | роли и playbook'и на каждый reconcile | у команды уже есть Ansible-автоматизация |
| Helm | chart: CR превращается в values | быстро обернуть chart. Только install и upgrade, без «умной» эксплуатации |

```bash
operator-sdk init --domain lab.example.com --repo example.com/backup-op
operator-sdk create api --group backup --version v1 --kind Backup --resource --controller
make manifests     # CRD и RBAC генерируются из Go-типов
make install run   # CRD в кластер, controller запускается локально
make deploy        # controller как Deployment в кластере
```

Поля `Spec` и `Status` из `api/v1/backup_types.go` становятся схемой CRD.

**OLM (Operator Lifecycle Manager)** — operator, который ставит и обновляет другие operator'ы: следит за каналами (`stable`, `alpha`), зависимостями и конфликтами CRD.

| Ресурс OLM (v0) | Аналогия с `apt` |
|---|---|
| `CatalogSource` | репозиторий в `sources.list` |
| `Subscription` | «хочу пакет X из канала stable, обновлять так-то» |
| `InstallPlan` | список того, что будет установлено, его можно подтверждать вручную |
| `ClusterServiceVersion` (CSV) | конкретная версия operator'а: Deployment, RBAC, какими CRD он владеет |
| `OperatorGroup` | в каких namespace operator следит за CR |

> [!info] OLM v1
> Новое поколение OLM использует другие ресурсы: `ClusterExtension`, `ClusterCatalog`. Детали я не проверял. Перед установкой сверься с документацией.

**OperatorHub.io** — публичный каталог. Capability level показывает, насколько operator «умный»:

| Уровень | Название | Что умеет |
|---|---|---|
| 1 | Basic Install | установка и настройка |
| 2 | Seamless Upgrades | обновление operator'а и приложения |
| 3 | Full Lifecycle | бэкап, восстановление, failover |
| 4 | Deep Insights | метрики, алерты, логи |
| 5 | Auto Pilot | сам масштабирует и лечит |

> [!tip] Для CKA
> Насколько я знаю, на экзамене operator ставят через Helm или `kubectl apply` манифестов, без OLM и SDK. Порядок действий: поставить → `k get crd` → `k explain <kind>.spec` → создать CR → проверить `status` и логи operator'а.

> [!warning] Ошибки с Operator Framework
> - **Путать OLM и operator.** OLM только ставит и обновляет operator, работу PostgreSQL-operator'а он не делает.
> - **Ставить один operator через OLM и через Helm одновременно.** У одних CRD получаются два владельца, и при обновлении возникает конфликт.
> - **Считать Helm-operator полноценным.** Он не сделает failover или бэкап, он только выполняет `helm upgrade` при изменении CR.

## 5. Как потрогать руками

В CKA Lab Calico ставится через настоящий operator, `tigera-operator`:

```bash
k get crd | grep operator.tigera.io                 # CRD, которые принёс operator
k get installation default -o yaml | less           # CR: spec задал provision, status пишет operator
k -n calico-system get ds calico-node -o jsonpath='{.metadata.ownerReferences}{"\n"}'
k -n tigera-operator logs deploy/tigera-operator --tail=20
```

Что увидишь:
- в `ownerReferences` DaemonSet'а `calico-node` стоит `kind: Installation`: его создал operator;
- в логах есть строки про reconcile.

Обратная сторона — CRD без controller'а. `Backup` из задания arch-06 через `k get backups -A` виден, но ни Pod'а, ни CronJob'а не появляется, потому что reconcile никто не делает.

## 6. Частые ошибки

> [!warning] На чём ломаются
> - **Думать, что CRD сам что-то делает.** CRD — это только схема и хранилище. CR создался, но ничего не происходит? Сначала проверь Pod controller'а и его логи.
> - **Править руками то, чем управляет operator.** Если поменять `calico-node` через `k edit`, operator откатит правку при следующем reconcile. Менять нужно CR (`Installation`).
> - **Нет RBAC у controller'а.** В логах будет `forbidden`, а CR останется без результата и без `status`.
> - **Удаление висит.** Почти всегда причина в `finalizers`, а controller, который должен их снять, не работает. Снимать finalizer руками можно только тогда, когда понимаешь, какие внешние ресурсы останутся «сиротами».

## 7. Проверь себя

1. Controller лежал 10 минут. За это время создали три Backup и удалили один CronJob. Почему после рестарта controller всё приведёт в порядок, хотя события он пропустил?
2. Ты удаляешь Backup `nightly`, а `k delete` висит. На какое поле metadata посмотришь первым и почему?
3. Почему в workqueue кладётся только ключ, а не объект с описанием изменения?
4. Чем Helm-based operator отличается от обычного `helm install` того же chart'а, если смотреть со стороны reconcile?
5. Как через OLM запретить operator'у обновляться без твоего подтверждения: какой ресурс и какое поле?

## Связи
- [[Kubernetes MOC]]
- [[Kube-controller-manager]] (цикл сверки встроенных controller'ов)
- [[Kubeapi]] | [[ETCD]] | [[RBAC]]
- [[Быстрое решение задач CKA]] (как писать CRD)
- [[Архитектура Argo CD]] (Argo CD тоже controller: `Application` — это CR)

## Источники
- https://kubernetes.io/docs/concepts/architecture/controller/
- https://kubernetes.io/docs/concepts/extend-kubernetes/operator/
- https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/
- https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/
- https://github.com/kubernetes/sample-controller
- https://sdk.operatorframework.io/docs/
- https://olm.operatorframework.io/docs/
- https://operatorhub.io/
