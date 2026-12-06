---
title: "TLS для Gateway API со своим CA"
aliases: []
tags:
  - area/devops
  - topic/kubernetes
  - topic/gateway-api
  - topic/tls
type: howto
status: draft
created: 2026-11-01
updated: 2026-11-01
---

# TLS для Gateway API со своим CA

> [!abstract] Кратко
> Свой CA на хосте подписывает wildcard-сертификат `*.lab.local`. Сертификат кладётся в кластер как Secret `kubernetes.io/tls`, и Gateway завершает TLS на listener `https`. HTTP перенаправляется на HTTPS отдельным маршрутом. nginx на proxy остаётся L4 и сертификатов не получает. Команды `openssl` проверены на OpenSSL 3.5.

---

## 1. Схема

```
клиент ──TLS──► proxy:443 (nginx stream, байты как есть) ──TLS──► VIP:443 (Envoy: Terminate) ──HTTP──► demo-svc
                  сертификата нет                                       Secret lab-tls
```

**Почему свой CA, а не просто самоподписанный сертификат.** Доверие настраивается один раз, на CA. Все сертификаты, которые он потом подпишет (новые хосты, продление), будут приняты без дополнительных действий.

**Почему CA на хосте.** `ca.key` может выпустить сертификат на любое имя. Ему не место ни в кластере, ни в git.

> [!warning] Если `lab-pki/` лежит в репозитории стенда
> В git можно хранить только `ca.crt`, `tls.crt` и `server.ext`. `ca.key`, `tls.key`, `tls.csr` и `ca.srl` нужно сразу внести в `.gitignore`. Ключ, попавший в коммит, остаётся в истории даже после `git rm`. Чтобы убрать его оттуда, придётся переписывать историю, а если коммит уже ушёл на remote, ключ нужно перевыпустить.

## 2. CA и сертификат сервера (на хосте)

```bash
mkdir -p ~/lab-pki && cd ~/lab-pki
nix shell nixpkgs#openssl

# CA, 10 лет
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout ca.key -out ca.crt -days 3650 \
  -subj "/CN=Lab Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
chmod 600 ca.key

# ключ и CSR сервера
openssl req -newkey rsa:2048 -nodes -keyout tls.key -out tls.csr -subj "/CN=app.lab.local"
```

`server.ext`:
```ini
basicConstraints=CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:app.lab.local,DNS:*.lab.local
```

```bash
openssl x509 -req -in tls.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out tls.crt -days 365 -extfile server.ext
```

| Что | Почему так |
|---|---|
| `subjectAltName` | клиенты сверяют имя хоста только с SAN. `CN` давно не проверяется. Без SAN будет ошибка `no alternative certificate subject name matches` |
| `*.lab.local` | один сертификат на будущие хосты. Wildcard покрывает **один** уровень: `a.lab.local` подходит, `a.b.lab.local` нет |
| `-days 365` | браузеры не принимают серверные сертификаты сроком больше 398 дней |
| `-nodes` | ключ без пароля: удобно для стенда, для продакшена нет |

**Проверка:**
```bash
openssl verify -CAfile ca.crt tls.crt                         # tls.crt: OK
openssl x509 -in tls.crt -noout -ext subjectAltName -enddate
openssl x509 -in tls.crt -noout -pubkey | openssl sha256      # хеш должен совпасть
openssl pkey -in tls.key -pubout | openssl sha256             # со строкой выше
```

## 3. Secret в кластере

Общая папка `/vagrant` отключена, поэтому файлы переносятся через `vagrant upload`. На master нужны **только** `tls.crt` и `tls.key`.

```bash
# хост
vagrant upload ~/lab-pki/tls.crt /home/vagrant/tls.crt master
vagrant upload ~/lab-pki/tls.key /home/vagrant/tls.key master

# master
kubectl -n default create secret tls lab-tls --cert=tls.crt --key=tls.key
rm tls.key
```
- Secret в том же namespace, что и Gateway, поэтому `ReferenceGrant` не нужен.
- Cilium (`enable-gateway-api-secrets-sync`) копирует Secret в `cilium-secrets` под именем `cilium-sync-secret-<hash>`, откуда его читает Envoy.

## 4. Listener `https`

```yaml
    - name: https
      protocol: HTTPS
      port: 443
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: lab-tls
      allowedRoutes:
        namespaces:
          from: All
```

> [!warning] Статус не гарантирует, что HTTPS работает
> Без `certificateRefs` Cilium тоже показывал у listener `Programmed=True` и `ResolvedRefs=True`, но Envoy сбрасывал соединения. Окончательная проверка только реальным TLS-запросом (раздел 7).

## 5. Маршруты: приложение на `https`, редирект на `http`

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: demo
  namespace: default
spec:
  parentRefs:
    - name: main-gw
      sectionName: https
  hostnames: [app.lab.local]
  rules:
    - matches:
        - path: { type: PathPrefix, value: / }
      backendRefs:
        - name: demo-svc
          port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: http-to-https
  namespace: default
spec:
  parentRefs:
    - name: main-gw
      sectionName: http
  hostnames: ["*.lab.local"]
  rules:
    - filters:
        - type: RequestRedirect
          requestRedirect:
            scheme: https
            statusCode: 301
```
Маршруты разделены по `sectionName`. Если оставить на одном listener и приложение, и редирект с одинаковым hostname, они будут конфликтовать.

**Проверка:** `kubectl get gateway main-gw -o jsonpath='{range .status.listeners[*]}{.name} attached={.attachedRoutes}{"\n"}{end}'` показывает `http attached=1` и `https attached=1`.

## 6. nginx на proxy не меняется

Для доменов кластера `listen 443` в блоке `stream` пересылает ClientHello вместе с SNI, и по SNI Envoy выбирает сертификат. Исключение — `s3.lab.local` и `s3-console.lab.local`: их TLS завершает сам nginx тем же сертификатом `*.lab.local` (`/etc/nginx/ssl/`). См. [[nginx stream proxy перед Gateway]], раздел про SNI.

На хосте доверие к CA уже включено (`security.pki.certificateFiles` в `/etc/nixos/hosts/system/configuration.nix`), и `curl https://*.lab.local` работает без `--cacert`. Без этого получишь `curl: (60) unable to get local issuer certificate`.

## 7. Доверие и DNS на хосте (NixOS)

Разовая проверка, система не меняется:
```bash
curl --cacert ~/lab-pki/ca.crt --resolve app.lab.local:443:192.168.56.12 https://app.lab.local/
```

Постоянно, в конфиге в `/etc/nixos`:
```nix
security.pki.certificateFiles = [ ./lab-ca.crt ];        # только ca.crt, ключ сюда НЕ класть
networking.hosts."192.168.56.12" = [ "app.lab.local" ];
```
Потом `git add lab-ca.crt` и `nh os switch`. Firefox использует своё хранилище сертификатов, туда CA импортируется отдельно.

**Итоговая проверка:**
```bash
openssl s_client -connect 192.168.56.12:443 -servername app.lab.local \
  -CAfile ~/lab-pki/ca.crt </dev/null 2>/dev/null | grep -E 'subject=|issuer=|Verify return'   # Verify return code: 0 (ok)
curl -s -o /dev/null -w '%{http_code}\n' https://app.lab.local/          # 200
curl -sI http://app.lab.local/ | grep -iE '^HTTP|^location'              # 301 → https://
```

Результат на стенде (2026-11-01): через proxy HTTPS отвечает `200`, а HTTP даёт `301` с `Location: https://app.lab.local:443/`. Cilium явно дописывает `:443`. Спецификация рекомендует не указывать стандартный порт, но браузеры и `curl -L` нормально переходят и по такому адресу.

## 8. Сопровождение

| Событие | Что делать |
|---|---|
| Истекает `tls.crt` (через 365 дней) | повторить раздел 2 начиная с CSR, тем же CA, затем `kubectl create secret tls lab-tls ... --dry-run=client -o yaml \| kubectl apply -f -`. **И** заменить `/etc/nginx/ssl/lab.crt` / `lab.key` на proxy (оттуда раздаются `s3*.lab.local`), потом `reload` nginx. Доверие на хосте не трогать |
| Новый `*.lab.local` | только новый HTTPRoute с `sectionName: https` |
| Хост вне `*.lab.local` | новый сертификат с нужным SAN, ещё один элемент в `certificateRefs` |
| Надоело продлевать руками | cert-manager с `ClusterIssuer` типа `CA` на этом же CA: см. [[Архитектурный стандарт Автоматизация жизненного цикла TLS-сертификатов в Kubernetes k3s]] |

## Связи

- [[Kubernetes Ingress MOC]]
- [[Gateway API — модель и ресурсы]] | [[Envoy]]
- [[Стенд kubeadm с Cilium и proxy]]
- [[Outline ручная установка с LDAP и Keycloak]]: свой CA, когда TLS завершается на nginx
- [[MTLS]]

## Источники

- https://gateway-api.sigs.k8s.io/guides/tls/
- https://gateway-api.sigs.k8s.io/guides/http-redirect-rewrite/
- https://docs.openssl.org/3.5/man1/openssl-x509/
- https://search.nixos.org/options?query=security.pki.certificateFiles
