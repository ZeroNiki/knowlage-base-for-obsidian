---
title: "Настройка терминала и vim для CKA"
aliases:
  - CKA bashrc
  - CKA vimrc
tags:
  - area/devops
  - topic/kubernetes
  - topic/cka
  - topic/vim
  - topic/bash
type: cheatsheet
status: draft
created: 2026-11-29
updated: 2026-11-29
---

# Настройка терминала и vim для CKA

> [!abstract] Кратко
> Больше всего времени на CKA экономят три вещи: короткие алиасы в `~/.bashrc`, генерация YAML через `--dry-run` вместо набора руками и пара настроек vim под YAML. Здесь всё, что настраивается в первую минуту и используется в каждой задаче. Разбор синтаксиса по темам (RBAC, Helm, Kustomize, CRD) лежит в [[Быстрое решение задач CKA]].

## 1. `~/.bashrc`

```bash
source <(kubectl completion bash)           # определяет функцию __start_kubectl
alias k=kubectl
complete -o default -F __start_kubectl k    # то же автодополнение для алиаса k

export do="--dry-run=client -o yaml"        # k run nginx --image=nginx $do > pod.yaml
export now="--force --grace-period 0"       # k delete po nginx $now

alias kn='kubectl config set-context --current --namespace'   # kn kube-system
```

Применить: `source ~/.bashrc`.

> [!warning] `complete: function '__start_kubectl' not found`
> `complete -F __start_kubectl k` только **регистрирует имя** функции. Саму функцию генерирует `kubectl completion bash`, и её нужно загрузить в shell через `source <(...)`. Если строки `source` нет, при каждом Tab выводится эта ошибка. Порядок важен: `source` должен выполниться раньше первого Tab.
> - Проверка: `type __start_kubectl`.
> - Если появится ошибка `_get_comp_words_by_ref`, значит не подключён пакет `bash-completion` (`/etc/bash_completion`).
> - На экзамене completion обычно уже настроен. Проверьте это командой `type k`. `$do` и `$now` придётся добавить самому.

## 2. Генерация YAML императивными командами

Создавайте манифест командой и правьте готовый файл.

| Что нужно | Команда |
|---|---|
| Pod | `k run web --image=nginx --port=80 $do > pod.yaml` |
| Pod с командой | `k run b --image=busybox $do --command -- sleep 3600` |
| Deployment | `k create deploy web --image=nginx --replicas=3 $do` |
| Service | `k expose deploy web --port=80 --target-port=8080 --type=NodePort $do` |
| ConfigMap / Secret | `k create cm cfg --from-literal=k=v`, `k create secret generic s --from-literal=p=x` |
| Job / CronJob | `k create job j --image=busybox -- sleep 10`, `k create cronjob c --image=busybox --schedule="*/5 * * * *" -- date` |
| RBAC | `k create sa`, `k create role r --verb=get,list --resource=pods`, `k create rolebinding rb --role=r --serviceaccount=ns:sa` |
| Ingress | `k create ingress ing --class=nginx --rule="host/path=svc:80" --annotation key=value` |

Изменить ресурс на месте без открытия YAML:

```bash
k set image deploy/web nginx=nginx:1.27
k scale deploy web --replicas=5
k rollout undo deploy/web
k label po web tier=frontend
k annotate ing web key=value
```

Проверить права: `k auth can-i list pods --as=system:serviceaccount:dev:sa1 -n dev`.

## 3. Справка без браузера

```bash
k explain pod.spec.containers.livenessProbe        # поля и описание
k explain pod.spec --recursive | less              # всё дерево полей
k api-resources                                    # короткие имена: po, deploy, svc, cm, pvc, sc, sa, netpol, ing, ds, sts, no
k create role -h                                   # в help есть блок Examples
```

> [!tip] Examples быстрее документации
> `k <команда> -h | grep -A20 Examples`. Для CRD (например, Gateway API) `explain` тоже работает: `k explain httproute.spec.rules --recursive`.

## 4. Vim под YAML

```vim
" ~/.vimrc
set expandtab tabstop=2 shiftwidth=2 softtabstop=2
set autoindent number
```

| Опция | Зачем |
|---|---|
| `expandtab` | вставляет пробелы вместо табов: YAML не принимает табы |
| `tabstop` / `softtabstop` = 2 | Tab и Backspace работают с шагом 2 пробела |
| `shiftwidth=2` | шаг для `>` и `<` |
| `autoindent` | новая строка начинается с тем же отступом, что и предыдущая |
| `number` | номера строк: удобно искать `error at line 23` |

| Действие | Клавиши |
|---|---|
| Сдвинуть блок вправо / влево | `V`, выделить `j`/`k`, потом `>` / `<`. Повтор через `.` |
| Сдвинуть 5 строк сразу | `5>>` |
| Вставка без «лесенки» отступов | `:set paste`, вставить, `:set nopaste` |
| Перейти на строку 23 | `:23` или `23G` |
| Удалить / скопировать / вставить строку | `dd` / `yy` / `p` |
| Удалить всё от курсора до конца файла | `dG` |
| Заменить текст внутри кавычек | `ci"` |
| Замена по всему файлу | `:%s/old/new/g` |
| Отмена / повтор | `u` / `Ctrl+r` |
| Поиск | `/image`, дальше `n` / `N` |

## 5. Bash-навигация

| Клавиши | Что делают |
|---|---|
| `Ctrl+r` | поиск по истории команд |
| `Alt+.` | вставить последний аргумент предыдущей команды |
| `!!` | повторить прошлую команду (`sudo !!`) |
| `Ctrl+a` / `Ctrl+e` | в начало / конец строки |
| `Ctrl+w` | удалить слово слева |
| `Ctrl+l` | очистить экран, работает в любой раскладке |

## 6. Отладка и вывод

```bash
k get po -A -o wide --show-labels
k get po -l app=web -w                                   # следить за изменениями
k get events -n dev --sort-by=.lastTimestamp
k logs web -c sidecar --previous                         # лог упавшего контейнера
k get no -o jsonpath='{.items[*].status.addresses[0].address}'
k get po -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName
k get ing web -o jsonpath='{.metadata.annotations}'      # все аннотации объекта
```

> [!info] Точки в ключе для jsonpath
> В `jsonpath` точка разделяет уровни вложенности, поэтому точки внутри ключа аннотации или метки нужно экранировать:
> `k get ing web -o jsonpath='{.metadata.annotations.nginx\.ingress\.kubernetes\.io/rewrite-target}'`

## 7. Экзаменационные нюансы

- В начале каждой задачи указана команда `kubectl config use-context ...`. Копируйте её и выполняйте всегда.
- В терминале удалённого рабочего стола копирование и вставка работают через `Ctrl+Shift+C` / `Ctrl+Shift+V`.
- После `apply` сразу проверяйте результат: `k get`, `k describe`, `status.conditions`.
- Ключи меток и аннотаций копируйте из условия, не набирайте по памяти.

## Связи
- [[Kubernetes MOC]]
- [[Быстрое решение задач CKA]]: синтаксис по темам и разбор ошибок
- [[K8s CLI Cheat Sheet]]
- [[Ingress vs Gateway API]]: как найти и проверить аннотацию Ingress

## Источники
- https://kubernetes.io/docs/reference/kubectl/quick-reference/
- https://kubernetes.io/docs/tasks/tools/included/optional-kubectl-configs-bash-linux/
- `kubectl create ingress --help`: флаг `--annotation`
