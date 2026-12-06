---
title: "Go API для RustFS"
aliases:
  - rustfs-api
tags:
  - area/devops
  - topic/rustfs
  - topic/go
  - topic/kubernetes
  - topic/docker
type: howto
status: draft
created: 2026-11-01
updated: 2026-11-01
---

# Go API для RustFS

> [!abstract] Кратко
> Небольшой HTTP-сервис на Go (`~/Documents/Training/infra/rustfs-api`), который прячет S3 за простым REST: `PUT /objects/<key>` загрузить, `GET` скачать, `DELETE` удалить, `GET /objects` список. Конфигурация берётся из `.env` или окружения, к RustFS подключается через `minio-go`. Собран в Docker-образ и запущен в кластере за Gateway API как `rustfs-test.lab.local`. Ниже: как устроен код, путь запроса, сборка, манифесты, тесты и известные проблемы.

---

## 1. Зачем прослойка, если у RustFS уже есть S3 API

Аналогия: S3 — склад, где каждый посетитель должен уметь заполнять накладную по форме (подпись SigV4) и знать номер стеллажа (bucket). API — **окошко выдачи**: клиент говорит «положи `report.pdf`», а накладную заполняет и ключи хранит окошко.

| Без API | С API |
|---|---|
| каждому клиенту нужны S3-ключи и SDK | ключи только у сервиса, клиенту хватит `curl` |
| права настраиваются в IAM RustFS | здесь можно добавить свою авторизацию, лимиты, логи |
| клиент знает bucket и endpoint | клиент знает только `https://rustfs-test.lab.local` |

## 2. Структура кода

```
rustfs-api/
├── main.go        # запуск: конфиг → S3-клиент → bucket → HTTP-сервер → graceful shutdown
├── config.go      # .env + переменные окружения → struct Config, проверка обязательных
├── handlers.go    # маршруты и обработчики, перевод ошибок S3 в HTTP-коды
├── go.mod/go.sum  # зависимости: minio-go/v7, godotenv
├── Dockerfile, .dockerignore, build-push.sh
└── manifests/     # deployment.yaml, service.yaml (httproute.yaml пока только на master)
```

Зависимости минимальные: роутер — стандартный `net/http` (Go 1.22+ понимает метод и `{key...}` в шаблоне пути), S3 — официальный `minio-go`, `.env` — `godotenv`.

## 3. Запуск: что делает `main.go`

```mermaid
flowchart TD
    A["loadConfig()<br/>.env → env → проверка"] -->|ошибка → exit 1| X[выход]
    A --> B["minio.New()<br/>endpoint, ключи, path-style"]
    B --> C["ensureBucket()<br/>BucketExists → MakeBucket"]
    C -->|RustFS недоступен → exit 1| X
    C --> D["http.Server.ListenAndServe()<br/>в отдельной goroutine"]
    D --> E{"ждём: ошибка сервера<br/>или SIGTERM/SIGINT"}
    E -->|SIGTERM| F["srv.Shutdown(15s)<br/>доделать текущие запросы"]
```

| Решение | Почему |
|---|---|
| `signal.NotifyContext(..., SIGTERM)` | Kubernetes при удалении пода шлёт SIGTERM. Сервер перестаёт принимать новые запросы и даёт текущим 15 секунд (меньше стандартных 30 секунд `terminationGracePeriodSeconds`) |
| Только `ReadHeaderTimeout`, без `ReadTimeout`/`WriteTimeout` | общий таймаут оборвал бы загрузку большого файла посередине |
| `BucketLookup: minio.BucketLookupPath` | RustFS без `RUSTFS_SERVER_DOMAINS` понимает только path-style |
| `ensureBucket` при старте | bucket создаётся сам. Минус — гонка при двух репликах (раздел 9) |

## 4. Конфигурация (`config.go`)

| Переменная | Обязательна | По умолчанию | Пример |
|---|---|---|---|
| `RUSTFS_ENDPOINT` | да | | `192.168.56.13:9000` (**без** `http://`) |
| `RUSTFS_ACCESS_KEY` / `RUSTFS_SECRET_KEY` | да | | ключи RustFS |
| `RUSTFS_BUCKET` | да | | `files` |
| `RUSTFS_USE_SSL` | нет | `false` | `true` для `s3.lab.local:443` |
| `RUSTFS_REGION` | нет | `us-east-1` | |
| `API_ADDR` | нет | `:8080` | |

- `godotenv.Load()` **не перезаписывает** переменные, которые уже есть в окружении. Значит, переменные из Kubernetes (`env`/`envFrom`) главнее файла.
- Если `.env` нет, это не ошибка (`errors.Is(err, fs.ErrNotExist)`), конфиг берётся из окружения.
- Список недостающих переменных собирается в срез, а не в map: порядок в сообщении об ошибке всегда одинаковый.

**Какой `RUSTFS_ENDPOINT` выбрать:**

| Где запущен API | Значение | `USE_SSL` |
|---|---|---|
| под в кластере / Docker на хосте | `192.168.56.13:9000` | `false` |
| хост, через proxy | `s3.lab.local:443` | `true` (CA должен быть доверенным) |
| на самой ВМ `rustfs` | `localhost:9000` | `false` |

`localhost` в контейнере означает сам контейнер, а не RustFS.

## 5. Маршруты и путь запроса

| Метод и путь | Обработчик | S3-операция | Ответ |
|---|---|---|---|
| `GET /healthz` | `health` | `BucketExists` (таймаут 3 с) | `200` / `503` |
| `GET /objects?prefix=` | `list` | `ListObjects` (recursive) | JSON-массив |
| `PUT /objects/{key...}` | `upload` | `PutObject` | `201` + JSON |
| `GET /objects/{key...}` | `download` | `GetObject` + `Stat` | `200` / `206` / `404` |
| `DELETE /objects/{key...}` | `remove` | `RemoveObject` | `204` |

`{key...}` забирает остаток пути, поэтому ключ может содержать `/` (`docs/2026/a.txt`).

```mermaid
sequenceDiagram
    participant C as curl
    participant P as proxy (L4)
    participant E as Envoy (Gateway)
    participant A as под rustfs-api
    participant R as RustFS
    C->>P: PUT https://rustfs-test.lab.local/objects/a.txt (TLS)
    P->>E: TCP как есть (SNI → default → кластер)
    E->>E: TLS terminate, HTTPRoute rustfs-test
    E->>A: HTTP :8080
    A->>R: PUT /files/a.txt (SigV4, потоком)
    R-->>A: 200 ETag
    A-->>C: 201 {"key":"a.txt","size":…,"etag":…}
```

### Почему так написаны обработчики

| Приём | Зачем |
|---|---|
| `PutObject(…, r.Body, r.ContentLength, …)` | тело запроса **потоком** уходит в RustFS, файл целиком в память не грузится. При неизвестной длине (`-1`) `minio-go` загружает частями (multipart) |
| `GetObject` + `obj.Stat()` | `GetObject` ленивый: «нет такого ключа» становится известно только при первом обращении. `Stat()` проверяет это заранее и даёт размер и `Content-Type` |
| `http.ServeContent(w, r, key, modTime, obj)` | `minio.Object` умеет `Seek`, поэтому бесплатно работают `Range` (докачка, `206`), `If-Modified-Since`, `Content-Length` |
| `fail()`: `NoSuchKey → 404`, `NoSuchBucket → 503`, остальное `502` | клиент получает понятный код, а подробности S3 идут в лог, а не наружу |
| `omitzero` у `last_modified` | `PutObject` это поле не возвращает. Без тега в ответе было бы `0001-01-01` |

## 6. Сборка образа

`Dockerfile` — multi-stage:
1. `golang:1.26-alpine`: `go mod download` (кэш BuildKit), `CGO_ENABLED=0 go build -trimpath -ldflags="-s -w"` — статический бинарь без отладочной информации.
2. `alpine:3.20`: `ca-certificates`, `tzdata`, пользователь `app`, `USER app`, `EXPOSE 8080`.

`build-push.sh`: `docker build` → `docker tag nikkizero/rustfs-api:test` → `docker push`.

> [!warning] `.env` внутри образа
> Сейчас в Dockerfile есть `COPY --chown=app:app .env /app/.env`. В образ попадают ключи RustFS. Любой, кто может сделать `docker pull` (а репозитории Docker Hub по умолчанию обычно публичные), прочитает их: `docker run --rm --entrypoint cat … /app/.env`.
> **Как правильно:** убрать `COPY .env`, добавить `.env` в `.dockerignore`, передавать переменные через Secret (`envFrom`). Код к этому готов.

## 7. Манифесты в кластере (как сейчас работает)

| Ресурс | Ключевое |
|---|---|
| Deployment `rustfs-test` | 2 реплики, `nikkizero/rustfs-api:test`, порт `http: 8080`, `readinessProbe` → `/healthz`, `livenessProbe` → `tcpSocket`, `requests 50m/32Mi`, `limits 128Mi`. **Без `envFrom`**: конфиг берётся из `.env` в образе |
| Service `rustfs-test-svc` | `ClusterIP`, `port 80` → под `8080` |
| HTTPRoute `rustfs-test` | `sectionName: https`, `rustfs-test.lab.local` → `rustfs-test-svc:80` |

Почему **liveness — `tcpSocket`, а не `/healthz`**: `/healthz` проверяет RustFS. Если RustFS упадёт, kubelet начнёт перезапускать здоровые поды API, а это не поможет. Readiness на `/healthz` правильная: под без связи с хранилищем просто убирается из Service.

Как должно быть с Secret:
```bash
kubectl create secret generic rustfs-api-env --from-env-file=rustfs-api/.env
```
```yaml
          envFrom:
            - secretRef: { name: rustfs-api-env }
```

## 8. Тесты

```bash
API=https://rustfs-test.lab.local
curl -s $API/healthz                                               # {"status":"ok"}
echo hi | curl -s -T - -H 'Content-Type: text/plain' $API/objects/docs/a.txt   # 201
curl -s "$API/objects?prefix=docs/"                                # список
curl -s -H 'Range: bytes=0-1' -w ' %{http_code}\n' $API/objects/docs/a.txt     # hi 206
head -c 300M /dev/urandom > /tmp/big.bin && curl -s -T /tmp/big.bin $API/objects/big.bin
curl -s -o /tmp/big.out $API/objects/big.bin && cmp /tmp/big.bin /tmp/big.out && echo IDENTICAL
curl -s -X DELETE -w '%{http_code}\n' $API/objects/docs/a.txt      # 204
```
После загрузки 300 MiB на диске RustFS видно 19 частей по 16 MiB: см. [[RustFS — архитектура и хранение на диске]].

## 9. Известные проблемы и что с ними делать

| # | Проблема | Последствие | Решение |
|---|---|---|---|
| 1 | `.env` с ключами в образе | утечка ключей через registry | Secret + `envFrom`, `.env` в `.dockerignore`. Если образ публичный — сменить ключи |
| 2 | API ходит с root-ключами RustFS | взлом API = полный доступ к хранилищу | отдельный пользователь RustFS с политикой только на bucket `files` |
| 3 | Тег `:test` перезаписывается, `imagePullPolicy: IfNotPresent` | после нового `push` ноды запускают старый образ | тег по `git rev-parse --short HEAD` или `imagePullPolicy: Always` |
| 4 | Две реплики одновременно создают bucket | одна получает `BucketAlreadyOwnedByYou` и один раз перезапускается | создать bucket заранее или считать «уже есть» успехом |
| 5 | Таймаут маршрута Envoy | у Envoy по умолчанию 15 с на маршрут. Если Cilium это не переопределяет, долгие загрузки через Gateway оборвутся с `504`. На стенде через Gateway я это не проверял | `rules[].timeouts.request` в HTTPRoute, если упрёшься |
| 6 | `build-push.sh` без `set -euo pipefail` | при неудачной сборке запушится старый образ | добавить строгий режим и кавычки |
| 7 | `httproute.yaml` есть только на master | манифест не в git | хранить все манифесты в `rustfs-api/manifests/` |

## Связи

- [[RustFS]] | [[RustFS на стенде — установка и настройка]] | [[S3 API и подпись SigV4]]
- [[Gateway API — модель и ресурсы]] | [[Cilium и Gateway API на kubeadm]]
- [[Стенд kubeadm с Cilium и proxy]]
- [[Image]] | [[Docker MOC]]

## Источники

- https://github.com/minio/minio-go
- https://pkg.go.dev/net/http#ServeMux: шаблоны `METHOD /path/{name...}`
- https://pkg.go.dev/net/http#ServeContent
- https://github.com/joho/godotenv
