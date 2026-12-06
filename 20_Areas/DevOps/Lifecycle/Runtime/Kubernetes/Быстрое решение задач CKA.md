---
title: "Быстрое решение задач CKA"
aliases:
  - CKA best practices
  - CKA speed tips
tags:
  - area/devops
  - topic/kubernetes
  - topic/cka
  - topic/helm
  - topic/kustomize
  - topic/crd
type: cheatsheet
status: draft
created: 2026-11-14
updated: 2026-11-29
---

# Быстрое решение задач CKA

> [!abstract] Кратко
> Как решать задачи CKA быстрее. Источник — разбор моей `~/.bash_history` в CKA Lab (уровень Cluster Architecture: RBAC, aggregated ClusterRole, securityContext, Helm, Kustomize, CRD). Решения почти всегда были верные, а время уходило на **угадывание синтаксиса**: флагов, позиционных аргументов, путей в `explain`.

## Три главных правила

> [!tip] Закрывают почти все ошибки из истории
> 1. **Имя ресурса — первый позиционный аргумент**: `k run NAME`, `k create rolebinding NAME`, `helm install NAME CHART`. Не `k run po NAME`, не `--name`, не `--set release=`.
> 2. **Флаги не угадывать.** Смотреть блок Examples: `k create <что> --help | head -30`. Флаги там в единственном числе: `--resource`, `--group`, `--verb`.
> 3. **`-k` и `kustomize` принимают каталог, `explain` — полный путь от `pod.`**

## Подготовка терминала (первые 30 секунд)

```bash
export do="--dry-run=client -o yaml"          # k run x --image=y $do > pod.yaml
echo 'set ts=2 sw=2 et ai' >> ~/.vimrc        # отступы 2 пробела в YAML
k config set-context --current --namespace=<ns>   # в начале каждого задания, чтобы не писать -n
```

| Привычка | Замена |
|---|---|
| `clear` (и `сдуфк` в русской раскладке) | `Ctrl+L` — работает в любой раскладке и посреди набора |
| `k get po -w` и смотреть глазами | `k wait --for=condition=Ready pod/<name> --timeout=90s`, `k rollout status deploy/<name>` |
| `-n <ns>` в каждой команде | `set-context --current --namespace` один раз |

Полная настройка `.bashrc`, `.vimrc` и приёмы vim: [[Настройка терминала и vim для CKA]].

## kubectl explain

```bash
k explain pod.spec.containers.securityContext --recursive   # всё дерево одной командой
k explain pod.spec.securityContext | grep -i root
```

> [!warning] Типичные промахи
> - `spec.containers...` без `pod.` в начале — ошибка.
> - `capability` вместо `capabilities` — путь должен совпадать с именем поля точь-в-точь.
> - `| capability` без `grep` — это pipe в несуществующую команду.

## RBAC

```bash
k -n <ns> create sa deployer
k -n <ns> create role deploy-manager --verb=get,list,watch,create,update,patch,delete --resource=deployments.apps
k -n <ns> create rolebinding deployer-binding --role=deploy-manager --serviceaccount=<ns>:deployer
k auth can-i list pods -n <ns> --as=system:serviceaccount:<ns>:deployer
```

`create role` выдаёт **все** `--verb` на **все** `--resource` разом. Если для pods нужны другие глаголы, чем для deployments, выполни `$do > role.yaml`, допиши второе правило в файл и сделай `apply` (или `k edit`).

### Aggregated ClusterRole

> [!info] Механизм
> Метка ставится на источник, селектор — на «корзину», как у Pod и Service. Controller сам копирует `rules` из всех ролей с меткой в роль с `aggregationRule`. Встроенные `admin`/`edit`/`view` собраны так же.

```bash
k create clusterrole lab-monitoring --aggregation-rule="rbac.lab.io/aggregate-to-monitoring=true"
k create clusterrole lab-node-reader --verb=get,list,watch --resource=nodes
k label clusterrole lab-node-reader rbac.lab.io/aggregate-to-monitoring=true
k create clusterrolebinding ops-monitoring --clusterrole=lab-monitoring --group=ops
k auth can-i list nodes --as=x --as-group=ops
k get clusterrole lab-monitoring -o yaml      # rules должны появиться сами
```

| Ошибка из истории | Правильно |
|---|---|
| метка на обеих ролях, селектора нет | метка на источнике, `aggregationRule` на корзине |
| `--resources=node`, `--groups=ops` | `--resource=nodes`, `--group=ops` |
| `create ... --force` / `--replace` | таких флагов нет: `delete` + `create` или `k edit` |
| `aggregated-to-...` по памяти | ключ метки копировать из условия |

## securityContext

```bash
k run secure -n <ns> --image=busybox:1.36 $do --command -- sleep 3600 > pod.yaml
```

> [!warning] Два поля, которые легко забыть
> - `runAsUser: 1000` задаёт, *под кем* запускать. **Запрет** root — отдельное поле `runAsNonRoot: true`.
> - `capabilities.add` без `drop: ["ALL"]` только **добавляет** к стандартному набору runtime. «Только X» = `drop: ["ALL"]` + `add: ["X"]`.

- После `--command` обязательно `--`, иначе kubectl читает аргументы команды как свои флаги.
- `securityContext` у работающего Pod менять нельзя. Сразу: `k replace --force -f pod.yaml` (namespace возьмётся из файла; `k delete po x` без `-n` ищет в `default`).
- Готовый YAML: страница доки «Configure a Security Context for a Pod or Container».

## Helm

```bash
helm show values ./chart | grep -nE '^[a-zA-Z]|  type:'     # ключи верхнего уровня одним взглядом
helm install shop ./chart -n <ns> --set replicaCount=2 --set service.type=NodePort --dry-run=server
helm upgrade shop ./chart -n <ns> --reuse-values --set image.tag=1.27-alpine
helm get values shop -n <ns>                                 # с какими values живёт release
```

> [!warning] Ловушки Helm
> - На неизвестные ключи `--set` helm **не ругается**, а молча их игнорирует. Ключи брать из `helm show values`, вложенность писать через точку.
> - `-f` — это файл values, а не chart. `--name` — синтаксис Helm 2.
> - `helm upgrade` без флагов **сбрасывает** values к значениям chart'а. Чтобы сохранить прошлые — `--reuse-values`.
> - `--dry-run=server` не проверяет, что namespace существует: опечатку `lab-help` он пропустил. Вывод сверять глазами: `NAME`, `NAMESPACE`, `replicas`, `type`.

## Kustomize

```bash
k kustomize overlays/prod          # просмотр (не `kustomize build`, не путь к файлу)
k diff -k overlays/prod            # что изменится
k apply -k overlays/prod           # применить
```

Для типовых правок есть встроенные поля, patch не нужен:

```yaml
namespace: lab-kustomize
namePrefix: prod-
resources:
  - ../../base            # путь считается от каталога этого kustomization.yaml
labels:
  - pairs:                # элемент списка — объект с pairs, а не строка "k=v"
      env: prod
replicas:
  - name: web             # имя из base, а не prod-web
    count: 3
images:
  - name: nginx           # имя образа, а не контейнера
    newTag: "1.27-alpine"
```

| Ошибка из истории | Правильно |
|---|---|
| `kubectl kustomize build ...` | `build` есть только у отдельного бинарника `kustomize` |
| `k apply -f overlays/prod/kustomization.yaml` | `k apply -k overlays/prod` |
| рендер в `dep.yaml` + `apply -f` | лишний шаг, хватает `apply -k` |
| JSON6902-patch ради `replicas` | поле `replicas:`; patch оставить для env, resources и прочего без трансформера |
| `commonLabels` | `labels` + `pairs`: не трогает selector'ы (если не задан `includeSelectors: true`) |

## CRD

> [!info] Суть
> CRD добавляет в API новый kind: kube-apiserver начинает принимать, валидировать по OpenAPI-схеме и хранить в etcd объекты этого типа. Императивной команды нет, CRD всегда пишется YAML'ом. Быстрее всего не писать с нуля, а скопировать пример из доки.

### Быстрый путь (2–3 минуты)

1. Дока: Tasks → «Extend the Kubernetes API with CustomResourceDefinitions», найти `crontab`. Пример `crontabs.stable.example.com` уже содержит string-поле (`cronSpec`) и integer с `minimum: 1` (`replicas`, раздел Validation).
2. Вставить без «лесенки» отступов: `:set paste` → вставка → `:set nopaste`, или heredoc `cat > crd.yaml <<'EOF'`.
3. Заменить имена разом: `:%s/crontab/backup/g`, потом глазами проверить kind (CamelCase), `shortNames`, `metadata.name`.
4. `k apply -f crd.yaml && k wait --for=condition=Established crd/<plural>.<group>`.
5. Перед объектом спросить у API:
   ```bash
   k api-resources | grep <plural>    # точные apiVersion и kind
   k explain <kind>.spec              # имена полей, типы, REQUIRED
   ```

### Соответствие условия и полей

| В условии | Поле |
|---|---|
| kind | `spec.names.kind`: единственное число, CamelCase (`Backup`, не `Backups`) |
| plural / singular / short name | `spec.names.plural` / `singular` (kind строчными) / `shortNames: [..]` |
| group | `spec.group`; `metadata.name` = `<plural>.<group>` строго |
| namespaced | `spec.scope: Namespaced` (регистр важен: `Namespaced` / `Cluster`) |
| version served/storage | `versions[].served`, `storage` (`storage: true` ровно у одной) |
| поле required | список **имён** у родителя: `required: [schedule]` |
| integer, minimum N | `type: integer`, `minimum: N` у самого поля |

Скелет схемы, который стоит помнить: на каждом уровне `type: object` + `properties`, `required` у родителя.

```yaml
openAPIV3Schema:
  type: object
  properties:
    spec:
      type: object
      required: [schedule]
      properties:
        schedule: {type: string}
        retention: {type: integer, minimum: 1}
```

### Объект нового типа

```yaml
apiVersion: lab.example.com/v1   # <group>/<version>, не просто v1
kind: Backup
metadata: {name: nightly, namespace: lab-crd}
spec:
  schedule: "0 2 * * *"          # кавычки: * в YAML — alias
  retention: 7
```

> [!warning] Ошибки из моих попыток
> - `scope: namespaced` — нужен `Namespaced`.
> - `type: intenger` — `integer`.
> - `required: [string]` — в `required` имена полей, а не типы.
> - `required: [schedule, retention]`, хотя по условию обязательно только одно поле. Делать ровно то, что написано.
> - `apiVersion: v1` у объекта → `no matches for kind ... in version "v1"`: `v1` без группы — это core API.
> - `shedule` — опечатка. Ловится через `k explain <kind>.spec` или ошибкой `Required value`.

Проверка валидации: применить копию объекта с `retention: 0` → `should be greater than or equal to 1`. Если объект создался, `minimum` стоит не на том уровне.

## Связи
- [[Kubernetes MOC]]
- [[Практическая с RBAC]]
- [[HELM]] | [[Kustomize Cheat Sheet]] | [[K8s CLI Cheat Sheet]]
- [[Настройка терминала и vim для CKA]]
- [[Безопасность Podов и рабочих нагрузок в Kubernetes]] | [[Управление доступом к API Kubernetes]]
- [[ИИ для подготовки к CKA]]
- [[Custom controllers и Operator pattern]] (что оживляет CRD) | [[NetworkPolicy]]

## Источники
- https://kubernetes.io/docs/reference/access-authn-authz/rbac/#aggregated-clusterroles
- https://kubernetes.io/docs/tasks/configure-pod-container/security-context/
- https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/
- https://helm.sh/docs/helm/helm_upgrade/
- https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/
