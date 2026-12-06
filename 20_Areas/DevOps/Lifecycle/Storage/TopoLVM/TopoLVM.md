---
title: "TopoLVM"
aliases:
  - topolvm
tags:
  - area/devops
  - topic/kubernetes
  - topic/storage
  - topic/csi
  - topic/lvm
type: theory
status: draft
created: 2026-11-22
updated: 2026-11-22
---

# TopoLVM

> [!abstract] Кратко
> TopoLVM — CSI-драйвер, который динамически создаёт PersistentVolume из локальных дисков ноды через [[LVM]]. Создаёшь PVC, а TopoLVM сам нарезает logical volume нужного размера из volume group на подходящей ноде, форматирует его и монтирует в под. Название означает **Topo**logy-aware **LVM**: драйвер знает, сколько свободного места на каждой ноде.

---

## 1. Какую проблему решает

Локальные диски быстрые, но работать с ними в Kubernetes неудобно:

| Вариант | Минус |
|---|---|
| `hostPath` | размер никак не контролируется, под не привязан к ноде, это не настоящий PV |
| static local PV (`kubernetes.io/no-provisioner`) | PV нужно заранее создавать руками, по одному на каждый диск или раздел |
| `local-path-provisioner` | создаёт папки на общей ФС, поэтому размер PVC не соблюдается и квот нет |
| **TopoLVM** | динамическое создание, у каждого тома свой реальный размер, resize, snapshot |

## 2. Архитектура

```mermaid
flowchart LR
    PVC[PVC] --> CTRL["topolvm-controller<br/>(Deployment)"]
    CTRL --> LV["LogicalVolume<br/>(CRD)"]
    LV --> NODE["topolvm-node<br/>(DaemonSet, нужная нода)"]
    NODE --> LVMD["lvmd<br/>(gRPC)"]
    LVMD --> VG[("VG topolvm-vg<br/>lvcreate / lvextend / lvremove")]
    NODE -. "свободное место" .-> CAP["CSIStorageCapacity"]
    CAP -.-> SCHED[kube-scheduler]
```

| Компонент | Что делает |
|---|---|
| **lvmd** | gRPC-сервис на ноде, который непосредственно вызывает LVM. Работает как отдельный DaemonSet, как systemd-сервис или встроенным в topolvm-node |
| **topolvm-node** | CSI node service: монтирует том в под, публикует свободное место в VG, выполняет объекты `LogicalVolume` |
| **topolvm-controller** | CSI controller service со стандартными sidecar'ами `external-provisioner`, `external-resizer`, `external-snapshotter`. На запрос тома создаёт `LogicalVolume` |
| **LogicalVolume** (CRD) | способ, которым controller сообщает ноде: «создай LV такого размера». Пример того, как работает [[Custom controllers и Operator pattern\|operator pattern]] |

## 3. Как scheduler выбирает ноду

> [!info] Два механизма
> 1. **Storage Capacity Tracking** — стандартный механизм Kubernetes. Драйвер публикует объекты `CSIStorageCapacity` («на node1 в device-class `ssd` свободно 1.8Gi»), и kube-scheduler учитывает их сам. Сейчас рекомендуется этот способ.
> 2. **topolvm-scheduler** — scheduler extender, старый способ. Читает аннотации с ёмкостью на нодах. Встречается в старых установках.

> [!warning] `volumeBindingMode: WaitForFirstConsumer` обязателен
> С `Immediate` том создаётся сразу на какой-нибудь ноде, ещё до того, как выбран под. Если потом под туда не поместится по CPU или памяти, он останется в `Pending`. С `WaitForFirstConsumer` сначала выбирается нода для пода, и только после этого на ней создаётся LV.

Подробнее про планирование: [[Механизмы продвинутого планирования в Kubernetes]].

## 4. Device classes и StorageClass

Device class связывает имя, которое видит Kubernetes, с конкретной VG на ноде. Задаётся в конфиге lvmd:

```yaml
device-classes:
  - name: ssd
    volume-group: topolvm-vg
    default: true
    spare-gb: 1        # сколько оставить свободным в VG
```

StorageClass ссылается на device class через параметр:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: topolvm-provisioner
provisioner: topolvm.io
parameters:
  csi.storage.k8s.io/fstype: xfs
  topolvm.io/device-class: ssd
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

> [!tip] Старый домен
> В старых версиях вместо `topolvm.io` использовался `topolvm.cybozu.com` (и в `provisioner`, и в API-группе CRD). Если встретится такой вариант, это просто старая версия, а не ошибка.

## 5. Возможности и ограничения

**Умеет:**
- Filesystem-тома (ext4, xfs, btrfs) и raw block (`volumeMode: Block`).
- Расширение тома онлайн: меняешь `spec.resources.requests.storage` в PVC.
- Thin provisioning, если в device class указан thin pool.
- Snapshot и клонирование, но только для thin-томов.

> [!warning] Ограничения
> - **Данные живут на одной ноде.** Если нода умирает, данные пропадают, репликации нет. Подходит для приложений, которые сами реплицируют данные: БД с собственной репликацией, Elasticsearch, Kafka, MinIO и подобные.
> - Под жёстко привязан к ноде через `nodeAffinity` в PV. Если нода недоступна, под не переедет.
> - На нодах нужны `lvm2` и заранее созданная VG.
> - Helm-чарт по умолчанию ставит webhook'и с сертификатами через cert-manager. Точные требования нужно смотреть в README чарта для своей версии (не перепроверял).

## 6. Практика: подготовка VG на ноде

Задание из лабы: инициализировать свободный диск `/dev/vdd` как PV и создать на нём VG `topolvm-vg`.

```bash
# 1. Убедиться, что диск свободен: нет разделов, ФС, точек монтирования
lsblk
wipefs /dev/vdd          # без ключей только показывает сигнатуры

# 2. PV на весь диск, без раздела
pvcreate /dev/vdd

# 3. VG: сначала имя, потом список PV
vgcreate topolvm-vg /dev/vdd

# 4. Проверка
pvs                      # у /dev/vdd в колонке VG стоит topolvm-vg
vgs topolvm-vg           # #PV = 1, VSize ≈ размер диска, VFree = VSize
```

> [!success] Критерий готовности
> `VSize` чуть меньше размера диска, потому что часть места занимают метаданные LVM. `VFree` равен `VSize`: LV в группе пока нет, и TopoLVM может распоряжаться всем местом.

> [!tip] Привычка для экзамена
> Сообщение `successfully created` подтверждает только то, что команда отработала. Что получилось именно то, что нужно, показывают `pvs`/`vgs`, поэтому их стоит запускать всегда.

## 7. Связь с CKA

TopoLVM сам на экзамене не встречается, но на нём хорошо отрабатываются темы, которые там есть: `StorageClass`, PV/PVC, `volumeBindingMode`, `allowVolumeExpansion`, `nodeAffinity` у PV, общая схема CSI (controller и node, sidecar'ы).

> [!example] Проверить себя
> После создания PVC и пода:
> - `kubectl get pv <name> -o yaml`: найти `spec.csi.driver`, `spec.csi.volumeHandle` и `spec.nodeAffinity`.
> - На ноде запустить `lvs topolvm-vg` и сравнить: имя LV совпадает с `volumeHandle`.

## Связи
- [[DevOps MOC]]
- [[Kubernetes MOC]]
- [[LVM]]
- [[Механизмы продвинутого планирования в Kubernetes]]
- [[Custom controllers и Operator pattern]]

## Источники
- https://github.com/topolvm/topolvm
- https://github.com/topolvm/topolvm/tree/main/docs
- https://kubernetes.io/docs/concepts/storage/storage-capacity/
- https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode
