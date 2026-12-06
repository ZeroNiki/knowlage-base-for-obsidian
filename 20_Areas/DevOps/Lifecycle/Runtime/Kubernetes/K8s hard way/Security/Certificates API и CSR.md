---
title: "Certificates API и CSR"
aliases:
  - CertificateSigningRequest
  - Certificates API
tags:
  - area/devops
  - topic/kubernetes
  - topic/security
  - topic/cka
type: theory
status: draft
created: 2026-11-07
updated: 2026-11-07
---

# Certificates API и CSR

> [!abstract] Кратко
> Certificates API (`certificates.k8s.io/v1`) позволяет выпустить пользователю сертификат, подписанный CA кластера, не давая никому доступа к ключу CA. Пользователь присылает запрос (`CertificateSigningRequest`), админ одобряет его, а подписывает `kube-controller-manager`.

## Зачем это нужно

В Kubernetes нет базы пользователей. «Пользователь» — это просто сертификат, подписанный CA кластера: `CN` становится username, `O` — группой (подробнее в [[Управление доступом к API Kubernetes]]).

Без Certificates API админу пришлось бы заходить на control plane и вручную подписывать сертификат через `openssl x509 -req -CA ca.crt -CAkey ca.key ...`. Это неудобно и опасно: ключ CA (`/etc/kubernetes/pki/ca.key`) — самое ценное в кластере. С тем, у кого он есть, можно выпустить себе сертификат с любыми правами.

> [!info] Аналогия
> CSR — это заявление на пропуск. Сотрудник пишет заявление со своими данными (CSR), начальник ставит визу (`approve`), бюро пропусков печатает и выдаёт пропуск (`kube-controller-manager` подписывает). Печать бюро (ключ CA) при этом никому не передаётся.

## Как это работает

```mermaid
sequenceDiagram
    participant U as Пользователь (akshay)
    participant A as Админ (kubectl)
    participant API as kube-apiserver
    participant KCM as kube-controller-manager

    U->>U: openssl genrsa → akshay.key
    U->>U: openssl req → akshay.csr
    U->>A: передаёт akshay.csr (ключ остаётся у себя)
    A->>API: kubectl apply CertificateSigningRequest
    Note over API: CONDITION: Pending
    A->>API: kubectl certificate approve akshay
    Note over API: CONDITION: Approved
    KCM->>API: подписывает ключом CA, пишет status.certificate
    Note over API: CONDITION: Approved,Issued
    A->>API: kubectl get csr akshay -o jsonpath=...
    A->>U: передаёт akshay.crt
```

Главное:
- **Приватный ключ не покидает машину пользователя.** Наружу уходит только CSR: в нём лежат публичный ключ и данные (`CN`, `O`), подписанные этим ключом.
- **Одобрение и подпись — это два разных шага.** `approve` только меняет `status.conditions`. Подписывает контроллер `csrsigning` внутри `kube-controller-manager`.
- **`kube-controller-manager` подписывает ключом CA**, путь к которому задаётся флагами:

| Флаг `kube-controller-manager` | Что задаёт |
|---|---|
| `--cluster-signing-cert-file` | сертификат CA, которым подписываются CSR (в kubeadm `/etc/kubernetes/pki/ca.crt`) |
| `--cluster-signing-key-file` | ключ этого CA (`/etc/kubernetes/pki/ca.key`) |
| `--cluster-signing-duration` | максимальный срок жизни выпускаемых сертификатов (по умолчанию `8760h`, 1 год) |

> [!tip] Где посмотреть на kubeadm-кластере
> ```bash
> grep cluster-signing /etc/kubernetes/manifests/kube-controller-manager.yaml
> ```

## Поля объекта CertificateSigningRequest

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: akshay
spec:
  request: <base64 от akshay.csr одной строкой>
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400   # необязательно, минимум 600
  usages:
  - client auth
```

| Поле | Смысл |
|---|---|
| `spec.request` | содержимое `.csr` в base64 **без переносов строк** (`base64 -w 0`) |
| `spec.signerName` | кто должен подписать запрос. Начиная с `v1` поле обязательное |
| `spec.usages` | для чего сертификат: `client auth`, `server auth`, `digital signature`, `key encipherment` |
| `spec.expirationSeconds` | желаемый срок жизни. Signer может его урезать, но не продлить сверх `--cluster-signing-duration` |
| `status.conditions` | `Approved` / `Denied` / `Failed` |
| `status.certificate` | готовый сертификат в base64. Появляется после подписи |

> [!warning] Частые ошибки в YAML
> - `base64` без `-w 0` переносит строку каждые 76 символов, и YAML ломается.
> - В `request` кладут `.key` вместо `.csr`. Проверь, что файл начинается с `-----BEGIN CERTIFICATE REQUEST-----`.
> - Для `kube-apiserver-client` в `usages` обязательно должен быть `client auth`. С `server auth` API отклонит объект.

## Встроенные signer'ы

| `signerName` | Для кого | Автоодобрение |
|---|---|---|
| `kubernetes.io/kube-apiserver-client` | клиенты API: пользователи, утилиты | никогда, только вручную |
| `kubernetes.io/kube-apiserver-client-kubelet` | клиентские сертификаты kubelet (`CN=system:node:<имя>`, `O=system:nodes`) | может автоматически одобряться (TLS bootstrap) |
| `kubernetes.io/kubelet-serving` | serving-сертификаты kubelet (HTTPS на `:10250`) | никогда |
| `kubernetes.io/legacy-unknown` | наследие `v1beta1` | `kube-controller-manager` их не подписывает |

Для задач CKA почти всегда нужен `kubernetes.io/kube-apiserver-client`.

## Команды

```bash
# 1. Пользователь: ключ и CSR
openssl genrsa -out akshay.key 2048
openssl req -new -key akshay.key -subj "/CN=akshay/O=devs" -out akshay.csr

# 2. Админ: содержимое для spec.request
base64 -w 0 akshay.csr

# 3. Создать объект и посмотреть статус
kubectl apply -f akshay-csr.yaml
kubectl get csr                      # CONDITION: Pending

# 4. Принять решение
kubectl certificate approve akshay   # → Approved,Issued
kubectl certificate deny agent-smith # → Denied
kubectl delete csr agent-smith

# 5. Изучить подозрительный запрос
kubectl get csr agent-smith -o yaml  # смотри spec.groups, spec.username, spec.usages

# 6. Забрать сертификат
kubectl get csr akshay -o jsonpath='{.status.certificate}' | base64 -d > akshay.crt
openssl x509 -in akshay.crt -noout -subject -enddate
```

> [!warning] Что проверять перед `approve`
> Смотри, какой `Subject` запрошен внутри CSR. Если в `O` стоит `system:masters`, это запрос на полные права администратора в обход RBAC: такой CSR отклоняют (`deny`). Расшифровать CSR из объекта можно так:
> ```bash
> kubectl get csr agent-smith -o jsonpath='{.spec.request}' | base64 -d | openssl req -noout -subject
> ```

## После выпуска: kubeconfig и права

Сам по себе сертификат даёт только аутентификацию («кто ты»). Пока нет RBAC-правил, любой запрос вернёт `Forbidden`.

```bash
# Добавить пользователя и контекст в kubeconfig
kubectl config set-credentials akshay \
  --client-key=akshay.key --client-certificate=akshay.crt --embed-certs=true
kubectl config set-context akshay@kubernetes --cluster=kubernetes --user=akshay

# Дать права и проверить
kubectl create role developer --verb=get,list --resource=pods -n dev
kubectl create rolebinding akshay-developer --role=developer --user=akshay -n dev
kubectl auth can-i list pods -n dev --as akshay
```

> [!info] Жизнь CSR-объекта
> Объекты CSR удаляются автоматически: одобренные и отклонённые через 1 час, зависшие в `Pending` через 24 часа. Сертификат при этом продолжает работать до своего `NotAfter`. Отозвать его нельзя, остаётся только убрать права через RBAC.

## Самопроверка

1. Какой компонент подписывает сертификат после `approve` и какими флагами задаётся его CA?
2. Почему в Certificates API пользователю не нужно передавать админу свой `.key`?
3. Что случится с CSR, у которого `signerName: kubernetes.io/kube-apiserver-client` и `usages: [server auth]`?
4. Сертификат выпущен, но `kubectl get pods --as akshay` возвращает `Forbidden`. Что пропущено?
5. Как понять, что CSR просит права `cluster-admin`, ещё до одобрения?

## Связи
- [[K8s Hard Way MOC]]
- [[Управление доступом к API Kubernetes]] — аутентификация X.509, RBAC
- [[Kube-controller-manager]] — компонент, который подписывает CSR
- [[RBAC]] — права для выпущенного пользователя
- [[MTLS]] — как API-сервер проверяет клиентские сертификаты
- [[SSL]] — основы: ключ, сертификат, CA

## Источники
- [Certificates and Certificate Signing Requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
- [Manage TLS Certificates in a Cluster](https://kubernetes.io/docs/tasks/tls/managing-tls-in-a-cluster/)
- KodeKloud CKA: Security → Certificates API
