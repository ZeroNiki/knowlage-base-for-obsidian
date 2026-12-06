---
title: "NetworkPolicy"
aliases:
  - Network Policy
  - netpol
tags:
  - area/devops
  - topic/kubernetes
  - topic/networking
  - topic/cka
type: theory
status: draft
created: 2026-11-15
updated: 2026-11-22
---

# NetworkPolicy

> [!abstract] Кратко
> По умолчанию в Kubernetes любой Pod может обратиться к любому другому Pod'у в кластере, в любом namespace. NetworkPolicy — это firewall-правила для Pod'ов: от кого Pod принимает трафик (**ingress**) и куда сам может отправлять (**egress**). Kubernetes только хранит эти правила, а исполняет их CNI-плагин.

---

## 1. Суть на пальцах

Представь офисное здание с пропусками. Пока на дверь кабинета не повесили список допуска, войти может кто угодно: так выглядит кластер без политик. Как только список появился, дверь закрыта для всех, кого в нём нет. Если на одну дверь повесили несколько списков, их **объединяют**: человека пропустят, если он есть хотя бы в одном из них.

Из аналогии вытекают три правила, на которых держится всё остальное:

| Правило | Что значит |
|---|---|
| Нет политик — нет ограничений | Pod, который не выбран ни одной политикой, открыт для всех |
| Выбран политикой — изолирован | По направлению из `policyTypes` закрыто всё, что не разрешено явно |
| Только allow, никакого deny | Политики складываются через OR. Запретить то, что разрешила другая политика, нельзя |

## 2. Из чего состоит политика

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: example
  namespace: app            # политика действует только в своём namespace
spec:
  podSelector:              # КОГО защищаем; {} = все Pod'ы namespace
    matchLabels: {app: api}
  policyTypes: [Ingress, Egress]   # какие направления изолировать
  ingress:                  # белый список входящего
    - from:
        - podSelector: {matchLabels: {app: frontend}}
      ports:
        - {protocol: TCP, port: 80}
  egress:                   # белый список исходящего
    - to:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
          podSelector: {matchLabels: {k8s-app: kube-dns}}
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
```

Источник или получатель в `from` / `to` задаётся одним из трёх селекторов:

| Селектор | Кого выбирает |
|---|---|
| `podSelector` | Pod'ы с этими метками **в namespace политики** |
| `namespaceSelector` | все Pod'ы в namespace с этими метками |
| `ipBlock` | диапазон CIDR (обычно трафик снаружи кластера), можно с `except` |

> [!tip] Метка namespace есть всегда
> На каждом namespace автоматически стоит метка `kubernetes.io/metadata.name: <имя>`. Чтобы выбрать namespace по имени, её не нужно добавлять вручную.

### Как решается судьба пакета

```mermaid
flowchart TD
    P[Пакет к Pod'у X] --> Q1{X выбран хотя бы одной<br/>политикой с Ingress?}
    Q1 -- нет --> A1[Пропустить:<br/>Pod не изолирован]
    Q1 -- да --> Q2{Совпал хоть с одним<br/>ingress-правилом<br/>любой из этих политик?}
    Q2 -- да --> A2[Пропустить]
    Q2 -- нет --> D[Отбросить<br/>drop, а не reject]
```

С egress всё так же, только проверяется Pod-отправитель. Для соединения между двумя Pod'ами его должны пропустить **обе** стороны: egress отправителя и ingress получателя.

## 3. AND против OR: один дефис

Это главная ловушка в YAML NetworkPolicy, и её любят на экзамене.

```yaml
from:
  - namespaceSelector: {matchLabels: {team: a}}
    podSelector: {matchLabels: {app: web}}     # один элемент: ns=a И app=web
---
from:
  - namespaceSelector: {matchLabels: {team: a}}
  - podSelector: {matchLabels: {app: web}}     # два элемента: любой Pod из ns=a ИЛИ app=web в своём ns
```

```mermaid
flowchart LR
    subgraph AND["Один элемент списка (AND)"]
        direction TB
        a1["Pod app=web<br/>в ns team=a"] --> ok1[✓]
        a2["Pod app=db<br/>в ns team=a"] --> no1[✗]
        a3["Pod app=web<br/>в ns team=b"] --> no2[✗]
    end
    subgraph OR["Два элемента списка (OR)"]
        direction TB
        b1["Pod app=web<br/>в ns team=a"] --> ok2[✓]
        b2["Pod app=db<br/>в ns team=a"] --> ok3[✓]
        b3["Pod app=web<br/>в своём ns"] --> ok4[✓]
    end
```

`k describe netpol <name>` показывает, как API понял селекторы, и читается проще YAML. Перед проверкой связности сначала смотри в его вывод.

## 4. Под капотом

### Кто что делает

```mermaid
sequenceDiagram
    participant U as kubectl
    participant API as kube-apiserver
    participant E as etcd
    participant F as Felix<br/>(calico-node на каждой ноде)
    participant K as Ядро ноды<br/>(iptables / nftables / eBPF)

    U->>API: create NetworkPolicy
    API->>E: сохранить объект
    Note over API: apiserver ничего не блокирует,<br/>он только хранит правило
    F->>API: watch NetworkPolicy, Pod, Namespace
    API-->>F: событие ADDED
    F->>F: селекторы → список IP Pod'ов<br/>(только Pod'ы своей ноды)
    F->>K: правила на veth-интерфейсах Pod'ов
    Note over K: каждый пакет Pod'а проходит<br/>через эти правила
```

1. **apiserver и etcd** хранят объект. Валидация проверяет только схему: опечатка в метке селектора ошибкой не будет, политика просто ни с чем не совпадёт.
2. **Исполняет CNI-плагин**, точнее его агент на каждой ноде. В лабе это Calico, и правила пишет компонент **Felix** внутри Pod'а `calico-node`. В Cilium то же самое делает `cilium-agent` через eBPF, см. [[Cilium — архитектура]].
3. **Селекторы превращаются в IP.** Felix находит Pod'ы, подходящие под `podSelector` / `namespaceSelector`, и собирает их IP в наборы (ipset или аналог). Когда появляется новый Pod с нужной меткой, Felix по watch-событию добавляет его IP в набор. Политику переписывать не нужно.
4. **Правила вешаются на veth Pod'а.** У каждого Pod'а есть пара veth: один конец внутри Pod'а (`eth0`), другой на ноде (`cali<hash>`). Правила привязаны к стороне ноды, поэтому изнутри Pod'а их не обойти.
5. **Соединения отслеживаются (conntrack).** Первый пакет соединения проверяется по политикам. Ответы и последующие пакеты ядро узнаёт по таблице conntrack и пропускает сразу. Поэтому для ответного трафика отдельные правила не нужны. А если удалить политику посреди уже идущего соединения, оно может продолжить жить.

### Цепочки Calico в режиме iptables

Режим dataplane задаётся в `Installation` (`spec.calicoNetwork.linuxDataplane`). Если поле не указано (как в лабе), используется режим по умолчанию — iptables. Felix создаёт цепочки с префиксом `cali-`:

| Цепочка | Назначение |
|---|---|
| `cali-tw-<iface>` | **to workload**: трафик, входящий в Pod (ingress) |
| `cali-fw-<iface>` | **from workload**: трафик, исходящий из Pod'а (egress) |
| `cali-pi-<policy>` | ingress-правила конкретной политики |
| `cali-po-<policy>` | egress-правила конкретной политики |

Пакет к Pod'у проходит так: `cali-tw-caliXXX` → проверка conntrack (уже установленное соединение пропускается сразу) → по очереди `cali-pi-*` всех политик, выбравших Pod → если ни одна не поставила метку «разрешено», в конце стоит `DROP`.

> [!warning] Не проверено на живом кластере
> Имена цепочек взяты из документации Calico. Когда лаба запущена, сверь на ноде, где живёт Pod: `sudo iptables-save | grep -E '^:cali-(tw|fw|pi|po)-'`. Если цепочек нет, значит dataplane nftables (`sudo nft list ruleset | grep cali`) или eBPF.

### Почему drop, а не reject

Отбрасывание молчаливое: клиент не получает ни RST, ни ICMP, а ждёт до таймаута. В диагностике это видно сразу:

| Симптом | Скорее всего |
|---|---|
| `wget: download timed out` | пакет отброшен NetworkPolicy (или нет маршрута) |
| `Connection refused` | пакет дошёл, но порт никто не слушает. NetworkPolicy ни при чём |
| `bad address 'api'` | не работает DNS. Часто это egress-политика, которая не пускает к CoreDNS на 53 |

## 5. Как потрогать руками

Песочница, не связанная с заданиями лабы:

```bash
k create ns np-play
k -n np-play run web --image=nginx:1.27-alpine --labels=app=web --expose --port=80
k -n np-play run client --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- -T 3 web
```

Без политик придёт HTML nginx. Затем создай в `np-play` политику `podSelector: {}` + `policyTypes: [Ingress]` без блока `ingress`. Шаблон есть в доке: Concepts → Network Policies → «Default deny all ingress traffic». Повтори `wget`: должен быть `download timed out` через 3 секунды.

```bash
k -n np-play describe netpol
k -n np-play get po -o wide          # на какой ноде web — там смотреть iptables
k delete ns np-play
```

## 6. Частые ошибки

> [!warning] На чём ломаются
> - **Egress ломает DNS.** Разрешил egress только к `api:80` и забыл UDP/TCP 53 к `kube-dns` в `kube-system`. Ошибка будет `bad address`, а не таймаут.
> - **Перепутаны AND и OR** в `from` / `to`: лишний или недостающий дефис.
> - **`podSelector` в `from` ищет Pod'ы только в namespace политики.** Чтобы пустить Pod из другого namespace, нужен `namespaceSelector` (в том же элементе, если нужно AND).
> - **`ports` относится к порту Pod'а (`targetPort`), а не Service.** Если Service слушает 80 и пересылает на 8080, в политике должен стоять 8080.
> - **CNI без поддержки политик** (например, чистый flannel): объект создаётся без ошибок и ничего не блокирует.

## 7. Проверь себя

1. В namespace две политики на `app=api`: одна разрешает ingress от `app=frontend`, вторая — default deny на все Pod'ы. Пройдёт ли запрос от `frontend` к `api`, и почему?
2. Политика `policyTypes: [Egress]` на `frontend` разрешает egress только к `app=api` на порт 80. `wget http://api` не работает. Что ещё нужно разрешить и на каком порту?
3. Почему для ответа `api` → `frontend` не нужно egress-правило на `api`?

## Связи
- [[Kubernetes Ingress MOC]] | [[Kubernetes MOC]]
- [[Сетевая архитектура Kubernetes]] | [[CNI]] | [[Cilium — архитектура]] | [[eBPF]]
- [[DNS в Kubernetes и CoreDNS]] (почему egress без 53 даёт `bad address`)
- [[Безопасность Podов и рабочих нагрузок в Kubernetes]] (слой «сетевая сегментация»)
- [[Быстрое решение задач CKA]]

## Источники
- https://kubernetes.io/docs/concepts/services-networking/network-policies/
- https://docs.tigera.io/calico/latest/network-policy/get-started/kubernetes-policy/kubernetes-network-policy
- https://docs.tigera.io/calico/latest/reference/felix/
