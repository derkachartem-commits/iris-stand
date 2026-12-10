# Установка стенда: IRIS v3 + патчи + коннекторы

Полный порядок развёртывания «с нуля» и переноса на прод.
Проверено на Ubuntu 24.04: IRIS **v3.0.0-beta.23**, каталог `/opt/iris-web`, проект compose `iris-web`, порт 8446.

Раскладка, к которой приводим любой хост:

```
/opt/iris-web/                 IRIS (upstream compose + наши патчи в patches/)
/opt/iris/connectors/          локальные коннекторы (по одному каталогу на коннектор)
    kdp-iris-sync/             KDP (Kaspersky DDoS Protection) -> IRIS
    mdr-iris-sync/             MDR (Kaspersky MDR) -> IRIS
```

> Если коннекторы уже лежат в `/opt/iris/connectors` — не переставляй их в другие места: инструкция ниже сама
> использует этот каталог. Для совместимости со старыми скриптами делается симлинк
> `/opt/kdp-iris-sync -> /opt/iris/connectors/kdp-iris-sync`.

---

## 0. Что понадобится

- Ubuntu 22.04/24.04, 2+ vCPU, 4 ГБ RAM (у нас 3 ГБ + 3 ГБ swap), 20 ГБ диска;
- домен или IP, порт 8446/tcp;
- доступ к ghcr.io (образы IRIS) и к KDP/MDR API;
- git, docker + compose v2, python3, openssl.

```bash
apt-get update && apt-get install -y docker.io docker-compose-v2 git curl openssl python3 ufw
systemctl enable --now docker
```

Для 3 ГБ RAM — swap 3 ГБ:

```bash
fallocate -l 3G /swapfile2 && chmod 600 /swapfile2 && mkswap /swapfile2 && swapon /swapfile2
echo '/swapfile2 none swap sw 0 0' >> /etc/fstab
```

## 1. IRIS из upstream

```bash
git clone --depth 1 --branch v3.0.0-beta.23 https://github.com/dfir-iris/iris-web.git /opt/iris-web
cd /opt/iris-web
mkdir -p certificates/web_certificates
openssl req -x509 -nodes -newkey rsa:2048 -days 825 \
  -keyout certificates/web_certificates/iris_dev_key.pem \
  -out certificates/web_certificates/iris_dev_cert.pem \
  -subj "/CN=<домен-или-IP>" -addext "subjectAltName=DNS:<домен>,IP:<IP>"
```

`.env` (chmod 600). Секреты генерировать, не придумывать:

```ini
IRIS_VERSION=v3.0.0-beta.23
LOG_LEVEL=info
IRIS_HOSTNAME=<домен>
SERVER_NAME=<домен>
KEY_FILENAME=iris_dev_key.pem
CERT_FILENAME=iris_dev_cert.pem
IRIS_CERT_RELOAD_INTERVAL=60
INTERFACE_HTTPS_PORT=8446
POSTGRES_USER=postgres
POSTGRES_PASSWORD=$(openssl rand -hex 24)
POSTGRES_ADMIN_USER=raptor
POSTGRES_ADMIN_PASSWORD=$(openssl rand -hex 24)
POSTGRES_DB=iris_db
POSTGRES_SERVER=db
POSTGRES_PORT=5432
DOCKERIZED=1
IRIS_SECRET_KEY=$(openssl rand -hex 32)
IRIS_SECURITY_PASSWORD_SALT=$(openssl rand -hex 32)
IRIS_UPSTREAM_SERVER=app
IRIS_UPSTREAM_PORT=8000
IRIS_FRONTEND_SERVER=frontend
IRIS_FRONTEND_PORT=5173
CELERY_BROKER=amqp://rabbitmq
IRIS_AUTHENTICATION_TYPE=local
```

```bash
ufw allow 8446/tcp
docker compose pull && docker compose up -d
docker compose ps          # ждём healthy у app/db/frontend/nginx
```

Первый вход: `https://<домен>:8446`, логин **administrator**; пароль задаётся при первом запуске
(или сбрасывается: см. «Сброс пароля администратора» ниже).

## 2. Патчи стенда

```bash
git clone https://github.com/derkachartem-commits/kaspersky-mdr-iris-sync.git /opt/mdr-soc
cd /opt/mdr-soc/stand && sudo ./scripts/apply-beta1.sh
```

Скрипт идемпотентный, ставит:

| Патч | Что даёт |
|---|---|
| `patches/models_cases.py` | `open_date`/`close_date` — DateTime вместо Date (в кейсе время, не только дата) |
| `patches/named_aggregations.py` | агрегации дашборда: открытые кейсы (по state), >24 ч, среднее время закрытия |
| `patches/tasks.py` | создание задач без `task_assignees_id` |
| `patches/40-iris-static.sh` | nginx: gzip, HTTP/2 (`http2 on;`), immutable-кэш `/_app/` |
| `docker-compose.override.yml` | монтирование патчей + обход IPv6-хелсчека фронтенда |

Проверка:

```bash
curl -sk -o /dev/null -w '%{http_code}\n' https://127.0.0.1:8446/            # 200
curl -sk -o /dev/null -D - -H 'Accept-Encoding: gzip' https://127.0.0.1:8446/ | grep -i content-encoding
echo | openssl s_client -connect 127.0.0.1:8446 -alpn h2 2>/dev/null | grep -i ALPN   # h2
```

Дашборд «SOC — открытые кейсы и алерты» создаётся один раз:

```bash
IRIS_API_KEY=<ключ administrator> python3 scripts/create-soc-dashboard.py https://127.0.0.1:8446
```

Ключ: `select api_key from "user" where "user"='administrator';` (`docker exec iris_db psql -U postgres -d iris_db`).

## 3. Коннекторы

### 3.1. Раскладка `/opt/iris/connectors`

Каждый коннектор — отдельный каталог с кодом, своим venv и конфигом:

```bash
mkdir -p /opt/iris/connectors
cp -a /opt/mdr-soc/kdp-iris-sync /opt/iris/connectors/kdp-iris-sync
cd /opt/iris/connectors/kdp-iris-sync
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp config.example.json config.json && chmod 600 config.json
```

Симлинк для старых скриптов и юнитов:

```bash
ln -sfn /opt/iris/connectors/kdp-iris-sync /opt/kdp-iris-sync
```

Если коннекторы уже лежат в `/opt/iris/connectors` — этот шаг пропускается, конфиги не перезаписывать.

### 3.2. Конфиг KDP-коннектора (`config.json`)

Обязательные поля:

```json
{
  "iris": { "api_url": "https://127.0.0.1:8446", "api_key": "<ключ administrator>", "verify": false,
            "customer_id": 1, "alert_status_new": 2, "alert_status_closed": 6,
            "severity_ids": {"low": 4, "medium": 1, "high": 5, "critical": 6} },
  "kdp":  { "api_url": "https://portal.kdp.global/api", "token": "<токен KDP>",
            "locale_id": 10, "anomalies_state": "recent", "anomalies_window_hours": 24,
            "anomaly_stale_seconds": 600, "poll_interval_seconds": 60 },
  "auto_escalate": { "enabled": true },
  "auto_close": { "enabled": true, "only_if_status_new": true, "close_case_with_last_anomaly": true }
}
```

Важно:
- `auto_escalate.enabled` — **без него алерты не превращаются в кейсы**;
- шаблоны (`anomaly_template_id`) не привязывать: их `title_prefix` попадёт в имя кейса (`[MDR] ...`);
- `anomaly_stale_seconds` — сколько ждать без обновления от KDP, прежде чем считать аномалию закончившейся (600 с = 10 мин; 3600 = час, кейсы висят лишний час).

### 3.3. systemd-юнит

`/etc/systemd/system/kdp-iris-sync.service`:

```ini
[Unit]
Description=KDP (Kaspersky DDoS Protection) to DFIR-IRIS connector
After=network-online.target docker.service
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/iris/connectors/kdp-iris-sync
Environment=PYTHONPATH=/opt/iris/connectors/kdp-iris-sync
ExecStart=/opt/iris/connectors/kdp-iris-sync/.venv/bin/uvicorn kdp_iris_sync.app:app --host 127.0.0.1 --port 8098
Restart=always
RestartSec=5
User=root

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload && systemctl enable --now kdp-iris-sync
curl -s http://127.0.0.1:8098/healthz    # {"status":"ok", ...}
```

### 3.4. MDR-коннектор (аналогично)

Каталог `/opt/iris/connectors/mdr-iris-sync`, свой venv, свой юнит `mdr-iris-sync.service`,
конфиг по `mdr_iris_sync/config.py` (MDR URL, логин/пароль или токен, IRIS api_key).
Проверка: `journalctl -u mdr-iris-sync -f` — цикл без ошибок.

## 4. Уведомления о новых кейсах (опционально)

На хосте:

```bash
cp /opt/mdr-soc/stand/scripts/iris-case-notify.sh /usr/local/bin/
chmod +x /usr/local/bin/iris-case-notify.sh
```

Скрипт берёт API-ключ из `/opt/iris/connectors/kdp-iris-sync/config.json` (симлинк на `/opt/kdp-iris-sync`
тоже работает) и печатает новые кейсы. Запуск по cron/automation на агенте:

```cmd
ssh -i C:\Users\<user>\.ssh\iris_notify -o BatchMode=yes root@<хост> "bash /usr/local/bin/iris-case-notify.sh"
```

## 5. Проверка после установки

```bash
docker ps --format '{{.Names}} {{.Status}}' | grep iris_          # все healthy
curl -sk -o /dev/null -w '%{http_code}\n' https://127.0.0.1:8446/
docker exec iris_db psql -U postgres -d iris_db -tAc "select count(*) from cases"
systemctl is-active kdp-iris-sync mdr-iris-sync
curl -s http://127.0.0.1:8098/healthz
```

В UI: вход, список кейсов открывается, в кейсе есть время Opened/Closed, дашборд SOC считает цифры,
**Manage → Vulnerabilities** на месте (появится с beta.15+).

## 6. Сброс пароля администратора

```bash
docker exec iris_db psql -U postgres -d iris_db -c "delete from auth_throttle;"   # снять блокировку по IP
NEW='Ir1s-ChangeMe-01'
HASH=$(docker exec iris_app python3 -c "import bcrypt,sys;print(bcrypt.hashpw(sys.argv[1].encode(),bcrypt.gensalt(rounds=12)).decode())" "$NEW")
docker exec iris_db psql -U postgres -d iris_db -c "update \"user\" set password='$HASH' where \"user\"='administrator';"
```

## Грабли (уже наступили)

- `docker compose up` без `auto_escalate` — кейсы не создаются, только алерты.
- IRIS ≤ beta.1: `POST /api/v2/alerts/escalate/<id>` падает 500 без `iocs_import_list`/`assets_import_list` (в коннекторе исправлено).
- beta.23: фронтенд-хелсчек бьёт в `localhost` (IPv6) и блокирует старт nginx — нужен хелсчек на 127.0.0.1 и `depends_on: service_started`.
- beta.23: nginx 1.27+ игнорирует `listen ... http2` — нужна директива `http2 on;`.
- IRIS v3: `cases.status_id` всегда 0 — «открытые» считать по `state_id != Closed`, иначе счётчик врёт.
- `auto_escalate` с шаблонами добавляет `title_prefix` шаблона в имя кейса (`[MDR]`).
- fail2ban (jail sshd) банит за неверные пароли — залить ключ заранее, `fail2ban-client set sshd unbanip <ip>`.

## LDAP-аутентификация

Готовый шаблон переменных — `scripts/ldap.env.example`. Все ключи кладутся в `.env` стека
(рядом с `docker-compose.yml`) — сервисы `app`/`worker` читают его через `env_file: .env`,
поэтому compose править не нужно. Затем контейнеры пересоздаются.

Важно: это описание сверено с кодом стека (v3.0.0-beta.1), а не с общей документацией:
`app/configuration.py`, `app/iris_engine/access_control/ldap_handler.py`, `app/business/auth.py`.

### AD, вход по UPN (самый простой вариант)

```
IRIS_AUTHENTICATION_TYPE=ldap
LDAP_SERVER=dc1.corp.local
LDAP_PORT=636
LDAP_USE_SSL=True
LDAP_TLS_VERSION=1.2
LDAP_AUTHENTICATION_TYPE=SIMPLE
LDAP_USER_PREFIX=
LDAP_USER_SUFFIX=@corp.local
LDAP_SEARCH_DN=OU=Users,DC=corp,DC=local
LDAP_ATTRIBUTE_IDENTIFIER=sAMAccountName
LDAP_ATTRIBUTE_DISPLAY_NAME=displayName
LDAP_ATTRIBUTE_MAIL=mail
LDAP_SERVER_CERTIFICATE=ldap_server.crt
LDAP_CA_CERTIFICATE=corp_ca.crt
LDAP_CUSTOM_TLS_CONFIG=True
IRIS_AUTHENTICATION_CREATE_USER_IF_NOT_EXIST=True
IRIS_NEW_USERS_DEFAULT_GROUP=Analysts
IRIS_AUTHENTICATION_LOCAL_FALLBACK=True
```

Пользователь вводит в IRIS короткий логин (`ivanov`), а на LDAP уходит
`LDAP_USER_PREFIX + логин + LDAP_USER_SUFFIX` = `ivanov@corp.local`.

### AD через NTLM

```
LDAP_AUTHENTICATION_TYPE=NTLM
LDAP_USER_PREFIX=CORP\
LDAP_USER_SUFFIX=
```

Тогда bind идёт как `CORP\ivanov`. При провижининге из логина вырезается домен
(`_get_unique_identifier`), поиск по `sAMAccountName` идёт по `LDAP_SEARCH_DN`.

### Ключевые моменты (из кода)

* `LDAP_AUTHENTICATION_TYPE` — это **механизм bind в ldap3** для учётки самого пользователя:
  `SIMPLE`, `NTLM`, `ANONYMOUS`, `SASL`. Значения `search` в этой сборке нет — оно
  попадает в `Connection(authentication=...)`, падает исключением, и вход не проходит.
  Сервисный аккаунт для «поиска» `LDAP_SEARCH_DN` — это только база поиска для
  автопровижининга, а не отдельный режим аутентификации.
* `LDAP_USER_PREFIX`/`LDAP_USER_SUFFIX` — простая склейка; спецсимволы логина
  экранируются, сам суффикс — нет. Поэтому не дублируйте домен (`ivanov@corp.local@corp.local`).
* `LDAP_USE_SSL=True` требует файл `LDAP_SERVER_CERTIFICATE` в `certificates/ldap/`:
  без него приложение не стартует с `Unable to read LDAP certificate file`.
  Приватный CA → `LDAP_CA_CERTIFICATE=corp_ca.crt`; для теста без проверки серта —
  `LDAP_CUSTOM_TLS_CONFIG=False` (тогда ldap3 идёт по умолчанию, без валидации).
* `LDAP_VALIDATE_CERTIFICATE` в этой версии читается в конфиг, но **нигде не используется** —
  на проверку сертификата не влияет. Влияет только `LDAP_CUSTOM_TLS_CONFIG` (по умолчанию True →
  `Tls(validate=CERT_REQUIRED)`).
* `IRIS_AUTHENTICATION_CREATE_USER_IF_NOT_EXIST=True` требует `LDAP_SEARCH_DN` **и**
  `LDAP_ATTRIBUTE_IDENTIFIER`: без них конфиг падает на старте. Поиск делается уже после
  успешного bind пользователя; если по базе/атрибуту ничего не нашлось, будет
  `IndexError` → вход не пройдёт, даже если пароль верный.
* `IRIS_AUTHENTICATION_LOCAL_FALLBACK=True` — локальный `administrator` остаётся аварийным входом.
  Не выключать, пока LDAP не проверен.

### Диагностика (по строкам в логе)

* `wrong login password for user 'x' using LDAP auth - falling back to local based on settings` —
  **LDAP bind не прошёл** (неверный пароль, неверно собранный DN/UPN, заблокированная учётка),
  и IRIS пустил по локальному паролю. То есть вход «работает», но LDAP фактически не используется.
* `Cannot bind to ldap server: <last_error>` — LDAP ответил отказом на bind; текст `last_error`
  показывает причину (invalidCredentials, unavailable, TLS и т.п.).
* `Error : LDAPInvalidCredentialsResult` — учётка/пароль отклонены сервером.
* `LDAP_USER_PREFIX` и `LDAP_USER_SUFFIX` оба пустые — bind уходит «голым» логином (`ivanov`),
  и AD его отклоняет: ожидается UPN (`ivanov@corp.local`) или DN. Симптом ровно как выше —
  `falling back to local`. Проверка: `ldapsearch -H ldap://dc1:389 -x -D "ivanov@corp.local" -W -s base`.
* * Ошибок нет, но и входа нет — исключение до логирования: неверное значение
  `LDAP_AUTHENTICATION_TYPE`, недоступный сервер/порт, или `IndexError` в провижининге.

Проверка bind'а вручную (с хоста IRIS, до всяких правок в IRIS):

```bash
# UPN
ldapsearch -H ldaps://dc1.corp.local:636 -D "ivanov@corp.local" -W -b "DC=corp,DC=local" -s base
# DN
ldapsearch -H ldaps://dc1.corp.local:636 -x -D "CN=Ivanov Ivan,OU=Users,DC=corp,DC=local" -W -s base
```

Поиск для провижининга:

```bash
ldapsearch -H ldaps://dc1.corp.local:636 -D "CN=svc_iris,OU=Service,DC=corp,DC=local" -W \
  -b "OU=Users,DC=corp,DC=local" "(sAMAccountName=ivanov)" displayName mail
```

Применение:

```bash
docker compose up -d --force-recreate app worker
docker exec iris_app env | grep -E "AUTHENTICATION_TYPE|LDAP_" | head
docker logs --tail=100 iris_app 2>&1 | grep -i ldap
```

Откат: убрать `IRIS_AUTHENTICATION_TYPE=ldap` (или выставить `local`) и пересоздать `app worker`.

## Где смотреть логи

**Backend IRIS (app/worker).** Файлов внутри контейнера нет — приложение пишет в stdout,
поэтому смотреть через docker: файл на хосте — `/var/lib/docker/containers/<id>/<id>-json.log`.

```bash
docker logs -f --tail=200 iris_app
docker logs --since 30m iris_app 2>&1 | grep -iE "error|exception|traceback"
docker logs --tail=200 iris_worker
```

Уровень: `LOG_LEVEL=info` в `.env`. Для разбора — `LOG_LEVEL=debug` и пересоздать `app worker`
(не забыть вернуть назад, debug пишет много).

**nginx.** Внутри контейнера `iris_nginx`: `/var/log/nginx/access.log` и `error.log` — это
симлинки на stdout/stderr (то есть те же `docker logs iris_nginx`). Реальные файлы с аудитом:
`/var/log/nginx/audit_platform_access.log` и `audit_platform_error.log`.

```bash
docker logs --tail=100 iris_nginx
docker exec iris_nginx tail -50 /var/log/nginx/audit_platform_error.log
docker exec iris_nginx tail -50 /var/log/nginx/audit_platform_access.log
```

**Postgres.** `docker logs iris_db`; медленные запросы — `log_min_duration_statement` в конфиге БД.

**Коннекторы** пишут каждый в свой файл, а не в docker:
`/opt/mdr-iris-sync/logs/mdr-iris-sync.log`, `/opt/iris/connectors/kdp/logs/kdp.log`,
логи KUMA — в journal (`journalctl -u kuma-to-iris.service`), плюс их дашборды на localhost.

**Ротация docker-логов** задаётся в `/etc/docker/daemon.json` (`log-opts: max-size/max-file`).
Если не задана — json-лог растёт без предела, стоит проверить при разборе «кончилось место».
