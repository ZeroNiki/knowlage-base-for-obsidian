---
title: "iptables"
aliases:
  - netfilter
  - conntrack
tags:
  - area/computer-science
  - topic/networking
  - topic/linux
  - topic/firewall
type: theory
status: draft
created: 2026-11-21
updated: 2026-11-21
---

# iptables

> [!abstract] Кратко
> iptables — firewall и NAT в ядре Linux (netfilter). Пакет проходит через цепочки правил, правила проверяются сверху вниз до первого совпадения. На iptables построены Docker и kube-proxy: Service в Kubernetes — это DNAT-правила в таблице `nat`.

## Таблицы и цепочки

**Таблица** отвечает за тип работы, **цепочка** за момент, когда правило срабатывает.

| Таблица | Зачем | Цепочки |
|---|---|---|
| `filter` (по умолчанию) | пропустить или выбросить | `INPUT`, `FORWARD`, `OUTPUT` |
| `nat` | подменить адрес | `PREROUTING`, `POSTROUTING`, `OUTPUT` |

| Цепочка | Какие пакеты |
|---|---|
| `PREROUTING` | все входящие, **до** решения о маршруте (здесь DNAT) |
| `INPUT` | адресованные **самой** машине |
| `FORWARD` | **транзитные**: пришли на один интерфейс, уходят в другой (router) |
| `OUTPUT` | созданные самой машиной |
| `POSTROUTING` | все исходящие, **после** решения о маршруте (здесь SNAT и MASQUERADE) |

Путь пакета:

```mermaid
flowchart LR
  IN(["пакет пришёл"]) --> PRE["PREROUTING<br/>nat: DNAT"]
  PRE --> R{"маршрут:<br/>кому?"}
  R -- "мне" --> INP["INPUT<br/>filter"]
  INP --> P["процесс"]
  P --> OUTC["OUTPUT"]
  R -- "дальше" --> FWD["FORWARD<br/>filter"]
  OUTC --> POST["POSTROUTING<br/>nat: SNAT, MASQUERADE"]
  FWD --> POST
  POST --> OUT(["пакет ушёл"])
```

## Как проверяются правила

- Сверху вниз. **Первое** совпавшее правило с действием `ACCEPT`, `DROP` или `REJECT` решает судьбу пакета, дальше правила не смотрятся.
- Если не совпало ни одно правило, срабатывает **policy** цепочки (`ACCEPT` или `DROP`).
- Порядок важен: если `DROP` для всех стоит выше `ACCEPT` для одного адреса, `ACCEPT` никогда не сработает.

## Действия: DROP и REJECT

| Действие | Что делает | Что видит клиент |
|---|---|---|
| `ACCEPT` | пропускает | соединение работает |
| `REJECT` | выбрасывает и **отвечает** об этом | сразу `Connection refused` (или ICMP unreachable) |
| `DROP` | выбрасывает **молча** | ждёт до таймаута, `curl` возвращает код 28 |

> [!info] Refused без firewall
> `Connection refused` бывает и без iptables. Если на порту никто не слушает (например, процесс слушает `127.0.0.1`, а пакет пришёл на `10.10.2.20`), ядро само отвечает на SYN пакетом RST. В `tcpdump` это `Flags [R.]`.

При DROP ядро клиента повторяет SYN (примерно через 1, 2, 4 секунды), поэтому счётчик правила растёт на несколько пакетов за одну попытку.

## Синтаксис правила

```
sudo iptables -A INPUT -p tcp -s 10.10.1.10 --dport 8080 -j ACCEPT
              │  │     │      │             │            └ действие
              │  │     │      │             └ порт назначения
              │  │     │      └ source; без -s значит «любой», ! -s значит «не этот»
              │  │     └ протокол
              │  └ цепочка
              └ -A в конец; -I в начало
```

Другие полезные параметры: `-d` (destination), `-i` (входящий интерфейс), `-o` (исходящий интерфейс), `-t nat` (таблица).

## Команды

```bash
sudo iptables -L INPUT -n -v --line-numbers    # правила, счётчики pkts, номера
sudo iptables -t nat -L POSTROUTING -n -v      # правила таблицы nat
sudo iptables -A INPUT ...                     # добавить в конец
sudo iptables -I INPUT ...                     # вставить в начало
sudo iptables -R INPUT 1 ...                   # заменить правило номер 1
sudo iptables -D INPUT 2                       # удалить правило номер 2
sudo conntrack -L -p icmp                      # таблица отслеживаемых соединений
```

> [!warning]
> На удалённой машине не меняй policy `INPUT` на `DROP` и не трогай порт 22: потеряешь ssh. Правила iptables живут до reboot, если их не сохранить.

## NAT: MASQUERADE и conntrack

MASQUERADE подменяет source пакета на адрес интерфейса, через который пакет уходит. Получатель видит router, а не настоящего отправителя.

```bash
# router: пакеты из 10.10.1.0/24, уходящие в eth2, выходят с адресом eth2
sudo iptables -t nat -A POSTROUTING -s 10.10.1.0/24 -o eth2 -j MASQUERADE
```

```mermaid
sequenceDiagram
  participant C as client 10.10.1.10
  participant R as router
  participant S as server 10.10.2.20
  C->>R: src 10.10.1.10 → dst 10.10.2.20
  Note over R: POSTROUTING: src → 10.10.2.254<br/>запись в conntrack
  R->>S: src 10.10.2.254 → dst 10.10.2.20
  S->>R: src 10.10.2.20 → dst 10.10.2.254
  Note over R: conntrack: dst → 10.10.1.10
  R->>C: src 10.10.2.20 → dst 10.10.1.10
```

Обратную подмену router делает сам по таблице **conntrack**:

```
icmp src=10.10.1.10 dst=10.10.2.20 ...  src=10.10.2.20 dst=10.10.2.254 ...
     └──── туда, как отправил client ┘  └──── обратно, как ответит server ┘
```

Когда приходит ответ на `10.10.2.254`, router по этой записи возвращает dst на `10.10.1.10`.

> [!tip] Почему у NAT-правила маленький счётчик
> Через таблицу `nat` проходит только **первый** пакет соединения. Остальные пакеты подменяются по записи conntrack, мимо правил. Один ping или один curl дают +1.

## Случай из лабы: NAT ломает фильтрацию по IP

1. На server было правило: к `8080` пускать только `10.10.1.10` (client), остальных `DROP`.
2. С server убрали маршрут в сеть client, а на router включили MASQUERADE.
3. Ping стал работать: server отвечает на `10.10.2.254`, это его собственная сеть, маршрут не нужен.
4. `curl` перестал работать: server видит source `10.10.2.254` вместо `10.10.1.10`. Правило `ACCEPT` не совпадает, срабатывает `DROP` (счётчик `DROP` растёт, у `ACCEPT` нет).
5. Если на server разрешить `10.10.2.254`, server уже не отличит client от самого router: у обоих теперь один адрес.
6. Правильное место для фильтра — router, цепочка `FORWARD`. Она срабатывает **до** `POSTROUTING`, и в ней ещё виден настоящий source:
   ```bash
   sudo iptables -A FORWARD -d 10.10.2.20 -p tcp --dport 8080 ! -s 10.10.1.10 -j DROP
   ```
   Собственные пакеты router идут через `OUTPUT`, а не через `FORWARD`, поэтому это правило их не трогает.

```mermaid
flowchart LR
  C["client<br/>src 10.10.1.10"] --> F["router: FORWARD<br/>src ещё 10.10.1.10<br/>фильтр здесь"]
  F --> P["router: POSTROUTING<br/>MASQUERADE<br/>src → 10.10.2.254"]
  P --> S["server: INPUT<br/>видит только 10.10.2.254"]
```

> [!example] Вывод
> Фильтровать по IP отправителя можно только **до** того места, где этот IP подменяют. После NAT все клиенты выглядят одинаково. В Kubernetes то же самое: если трафик проходит через SNAT, pod-получатель видит IP ноды, а не pod-отправителя.

## Связи
- [[Networking MOC]]
- [[NAT (Network Address Translation)]]
- [[ARP]]
- [[IP адреса и маски подсети]]
- [[Kubeproxy]]
- [[Сетевой стек Docker]]
- [[NetworkPolicy]]

## Источники
- `man 8 iptables`, `man 8 iptables-extensions`, `man 8 conntrack`
- [netfilter.org](https://www.netfilter.org/documentation/)
- Linux networking lab, задания 05–07: `~/Documents/Training/Networking`
