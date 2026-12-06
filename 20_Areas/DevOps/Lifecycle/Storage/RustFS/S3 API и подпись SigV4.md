---
title: "S3 API и подпись SigV4"
aliases:
  - SigV4
  - S3 API
tags:
  - area/devops
  - topic/s3
  - topic/object-storage
  - topic/security
type: theory
status: draft
created: 2026-11-01
updated: 2026-11-01
---

# S3 API и подпись SigV4

> [!abstract] Кратко
> S3 API — набор HTTP-запросов, которыми работают с объектным хранилищем: `PUT` положить, `GET` забрать, `DELETE` удалить, `GET ?list-type=2` получить список. Его понимают Amazon S3, RustFS, MinIO и Ceph. Каждый запрос **подписывается** ключами по алгоритму AWS Signature V4, и сервер по подписи проверяет, кто ты и не подменили ли запрос. Отсюда же частые ошибки: «не тот стиль адреса», «плохой символ в ключе», «часы разошлись».

---

## 1. Основные понятия

| Понятие | Что это | Пример |
|---|---|---|
| Bucket | контейнер объектов, верхний уровень | `files` |
| Key | полное имя объекта внутри bucket | `docs/2026/hello.txt` |
| Prefix | начало ключа. Им имитируют «папки» | `docs/2026/` |
| ETag | идентификатор содержимого. Для простой загрузки — md5, для multipart — `md5-N` | `"e32f…"` / `"5b9d…-19"` |
| Metadata | `Content-Type` и пользовательские `x-amz-meta-*` | `text/plain` |
| Multipart upload | загрузка большого объекта частями (5 MiB – 5 GiB каждая) | `minio-go` режет по 16 MiB |
| Presigned URL | ссылка с подписью внутри, действует ограниченное время | отдать файл без ключей |

| Операция | HTTP |
|---|---|
| Список buckets | `GET /` |
| Список объектов | `GET /<bucket>?list-type=2&prefix=docs/` |
| Положить | `PUT /<bucket>/<key>` |
| Забрать | `GET /<bucket>/<key>` (с `Range` — часть файла) |
| Метаданные | `HEAD /<bucket>/<key>` |
| Удалить | `DELETE /<bucket>/<key>` (удаление несуществующего ключа не ошибка) |

## 2. Path-style и virtual-hosted-style

Где в адресе указан bucket:

| Стиль | Адрес | Нужен DNS/сертификат |
|---|---|---|
| **Path-style** | `https://s3.lab.local/files/docs/a.txt` | одно имя `s3.lab.local` |
| **Virtual-hosted** | `https://files.s3.lab.local/docs/a.txt` | wildcard DNS `*.s3.lab.local` и сертификат на него |

- AWS SDK и Terraform по умолчанию используют virtual-hosted.
- RustFS без `RUSTFS_SERVER_DOMAINS` понимает **только path-style** (так написано в `rustfs server --help`).
- Сертификат `*.lab.local` покрывает `s3.lab.local`, но не `files.s3.lab.local`: wildcard действует только на один уровень. Поэтому на стенде используется path-style: в Go API `BucketLookup: minio.BucketLookupPath`, в клиентах `force_path_style` / `s3_use_path_style`.

## 3. SigV4 на пальцах

Аналогия: **письмо с печатью**. Секретный ключ — это печать. Ты ставишь оттиск на письмо (запрос). Сервер, у которого есть копия печати, ставит свой оттиск на полученное письмо и сравнивает. Совпало — письмо от тебя, и по дороге его никто не правил. Саму печать (secret key) **никогда** не отправляют.

```mermaid
sequenceDiagram
    participant C as Клиент
    participant S as RustFS
    C->>C: canonical request = метод + путь + query + заголовки + hash(тела)
    C->>C: string to sign = алгоритм + время + scope + hash(canonical request)
    C->>C: signing key = HMAC(HMAC(HMAC(HMAC("AWS4"+SECRET, дата), регион), "s3"), "aws4_request")
    C->>C: signature = HMAC(signing key, string to sign)
    C->>S: Authorization: AWS4-HMAC-SHA256 Credential=AK/20261101/us-east-1/s3/aws4_request, SignedHeaders=..., Signature=...
    S->>S: по AK находит SECRET, повторяет те же шаги
    S-->>C: подпись совпала → 200, нет → 403
```

Что из этого важно:

| Деталь | Следствие |
|---|---|
| В заголовке передаётся `Credential=<ACCESS_KEY>/<дата>/<регион>/s3/aws4_request` | части разделены `/`. **Если `/` есть в access key, сервер разберёт поле неправильно** |
| В подпись входят время (`X-Amz-Date`) и дата в scope | часы клиента и сервера должны совпадать (допуск около 15 минут), иначе `RequestTimeTooSkewed` / `403` |
| В подпись входит регион | регион клиента должен совпадать с регионом сервера (`us-east-1` по умолчанию) |
| В подпись входит хэш тела (`x-amz-content-sha256`) | прокси не должен менять тело и подписанные заголовки. L4-proxy безопасен, L7 может сломать подпись |
| Secret не передаётся | в secret key символы `/` и `+` формально допустимы, а в access key — нет |

> [!warning] Случай со стенда: `login failed` в консоли
> Ключи сгенерировали через `openssl rand -base64 24`: 32 символа, среди них `/` и `+`. Ключи в файле и в процессе совпадали, часы были синхронизированы, но:
> - консоль: `InvalidAccessKeyId` (в логе сервера);
> - `aws s3api list-buckets`: `Invalid SigV4 authorization header`.
>
> Причина: `/` в access key. Как исправить: `openssl rand -hex 10` (access) и `openssl rand -hex 20` (secret). Hex даёт только `0-9a-f`.
> **Правило:** ключи S3 генерировать через `-hex`, а не `-base64`.

## 4. Коды ошибок и что они значат

| Код | Типичная причина |
|---|---|
| `InvalidAccessKeyId` | такого access key нет (опечатка, старый ключ, `/` в ключе) |
| `SignatureDoesNotMatch` | неверный secret, другой регион, proxy изменил запрос |
| `AccessDenied` + `Signature is required` | запрос без подписи (например, `curl` к `:9000/` или к консоли без логина) |
| `RequestTimeTooSkewed` | часы разошлись |
| `NoSuchBucket` / `NoSuchKey` | нет bucket / объекта (`404`) |
| `BucketAlreadyOwnedByYou` | bucket уже есть (например, гонка двух реплик при старте) |

## 5. Инструменты

```bash
# AWS CLI (подходит для любого S3)
nix shell nixpkgs#awscli2 -c env AWS_ACCESS_KEY_ID=… AWS_SECRET_ACCESS_KEY=… AWS_DEFAULT_REGION=us-east-1 \
  aws --endpoint-url https://s3.lab.local s3 ls s3://files/

# curl умеет подписывать сам (--aws-sigv4), но старые версии (7.81 в Ubuntu 22.04) подписывают S3 не полностью.
# Для проверки ключей надёжнее aws или SDK.
```

## Связи

- [[RustFS]] | [[RustFS — архитектура и хранение на диске]]
- [[RustFS на стенде — установка и настройка]]
- [[Go API для RustFS]]
- [[Reverse proxy — L4 и L7]]: почему L4-proxy не ломает подпись

## Источники

- https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-authenticating-requests.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html
- `rustfs server --help`, раздел `--server-domains`
