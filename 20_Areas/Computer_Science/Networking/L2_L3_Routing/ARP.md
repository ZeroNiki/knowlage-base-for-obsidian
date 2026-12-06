---
title: "ARP"
aliases:
  - Address Resolution Protocol
tags:
  - area/computer-science
  - topic/networking
  - topic/linux
type: theory
status: draft
created: 2026-11-21
updated: 2026-11-21
---

# ARP

> [!abstract] Кратко
> ARP находит MAC-адрес по IP-адресу внутри одной сети. Машина спрашивает «у кого IP X? ответьте мне», владелец адреса присылает свой MAC. В чужую сеть ARP-запрос не уходит, поэтому для удалённых адресов машина ищет MAC шлюза, а не MAC получателя.

## IP и MAC: кто за что отвечает

| Адрес | Уровень | Отвечает на вопрос | Меняется по пути? |
|---|---|---|---|
| IP | L3 | кому пакет **в итоге** | нет, от отправителя до получателя одинаковый |
| MAC | L2 | какой сетевой карте **в этой сети** отдать кадр | да, на каждом router |

Аналогия: IP — адрес на конверте, MAC — имя курьера на текущем участке. Конверт переходит от курьера к курьеру, а адрес на нём не меняется.

## Как машина выбирает, чей MAC искать

```mermaid
flowchart TD
  A["Пакет на dst IP"] --> B{"dst IP в моей сети?<br/>(строка proto kernel)"}
  B -- да --> C["ARP: who-has dst IP"]
  B -- нет --> D["Маршрут: via шлюз"]
  D --> E["ARP: who-has IP шлюза"]
  C --> F["Кадр: dst MAC = получатель"]
  E --> G["Кадр: dst MAC = шлюз,<br/>dst IP = получатель"]
```

## Пример из лабы: client → server через router

Топология: client `10.10.1.10` в `netlab-a`, router `10.10.1.254` и `10.10.2.254`, server `10.10.2.20` в `netlab-b`.

Один и тот же ICMP-запрос на двух участках (`tcpdump -e`):

| Участок | src MAC | dst MAC | src IP | dst IP |
|---|---|---|---|---|
| client → router (`netlab-a`) | client | **router eth1** | `10.10.1.10` | `10.10.2.20` |
| router → server (`netlab-b`) | router eth2 | **server** | `10.10.1.10` | `10.10.2.20` |

ARP-запросы:

| Где | Запрос | Кто спрашивает → про кого |
|---|---|---|
| `netlab-a` | `who-has 10.10.1.254 tell 10.10.1.10` | client → router (шлюз) |
| `netlab-b` | `who-has 10.10.2.20 tell 10.10.2.254` | router → server (переслать request) |
| `netlab-b` | `who-has 10.10.2.254 tell 10.10.2.20` | server → router (отправить reply) |

> [!info] Вывод
> В `ip neigh` на client нет записи для `10.10.2.20`: на L2 client общается только с router.

## Как читать tcpdump -e

```
52:54:00:20:b7:20 > 52:54:00:2d:af:2a, ethertype IPv4 ...: 10.10.1.10 > 10.10.2.20: ICMP echo request
└ src MAC           └ dst MAC                                └ src IP     └ dst IP
```

- `Request who-has A tell B`: B спрашивает MAC адреса A.
- `Reply A is-at MAC`: ответ владельца A.
- Если dst MAC в запросе `ff:ff:ff:ff:ff:ff`, запрос broadcast (первый раз). Если в нём конкретный MAC, это unicast-перепроверка уже известной, но устаревшей записи (`STALE`).

## ARP-таблица: состояния

| Состояние | Значение |
|---|---|
| `REACHABLE` | MAC подтверждён недавно |
| `STALE` | запись старая, при следующей отправке её перепроверят |
| `DELAY`, `PROBE` | идёт перепроверка |
| `FAILED` | на ARP-запрос никто не ответил |
| `INCOMPLETE` | запрос отправлен, ответа пока нет |

## Команды

```bash
ip neigh                              # ARP-таблица
sudo ip neigh flush dev eth1          # очистить записи интерфейса
sudo tcpdump -eni eth1 'arp or icmp'  # -e показывает MAC, -n не резолвит имена
ip -br link                           # MAC своих интерфейсов
```

> [!warning] Типичная ошибка
> Имена интерфейсов на разных машинах совпадают, а сети за ними разные. `eth1` на server и `eth1` на router подключены к разным сетям. Перед захватом смотри в приглашение (`root@router`) и в `ip -br addr`.

> [!tip] Почему не видно ARP
> Если MAC уже есть в таблице, ARP-запроса не будет. Очисти таблицу на той машине, **которая отправляет** кадр (`ip neigh flush`), и повтори.

## Связи
- [[Networking MOC]]
- [[MAC адрес]]
- [[IP адреса и маски подсети]]
- [[IP Маршрутизация]]
- [[Ethernet]]
- [[OSI model]]

## Источники
- [RFC 826: ARP](https://www.rfc-editor.org/rfc/rfc826)
- `man 8 ip-neighbour`
- Linux networking lab, задание 04: `~/Documents/Training/Networking`
