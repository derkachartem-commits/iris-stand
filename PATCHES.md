# Патчи IRIS: что делает каждый и как применять

Набор патчей к DFIR-IRIS. Актуальная раскладка — `patches/` (проверено на **v3.0.0-beta.23**),
каталог `iris-patch/` — историческая (beta.1) и оставлен для справки.

Ни один патч **не является** «магической кнопкой» для всех проблем: часть вещей в IRIS
настраивается переменными окружения, а не кодом — см. раздел «Что не патч».

## Состав

| Файл | Что делает | Как применяется |
|---|---|---|
| `patches/patches/40-iris-static.sh` | включает gzip (в т.ч. `text/html`), `http2 on;` (nginx ≥1.25), проксирует `/_app/` в frontend с `Cache-Control: immutable` | запускается из entrypoint nginx (см. 50-*) |
| `patches/patches/50-iris-patch-after-start.sh` | ждёт, пока `/entrypoint.sh` сделает envsubst и поднимет nginx, затем накатывает 40-* и делает `nginx -s reload` (до 90 с) | монтируется в контейнер nginx + подменяет entrypoint |
| `patches/patches/models_cases.py` | `open_date`/`close_date`: `Date` → `DateTime`; добавлен `state_id` (FK на `case_state`). Лечит даты «00:00» и кривые счётчики открытых кейсов | bind-mount в `app` и `worker` |
| `patches/patches/schema_marshables.py` | marshmallow-схемы под новые типы дат, чтобы API принимал/отдавал время, а не только дату | bind-mount в `app` |
| `patches/patches/named_aggregations.py` | «вычисляемые» агрегации для дашбордов: MTTD, MTTR, доля ложных срабатываний, эскалации, число открытых кейсов (через `CaseState.state_name != 'Closed'`) | bind-mount в `app` и `worker` |
| `patches/patches/dash-aggregations.py` + `dash-aggregations-import.py` | идемпотентно добавляют агрегацию `cases_open_total` и импорт `Cases` в `named_aggregations.py` уже внутри контейнера (страховка, если монтируется стоковый файл) | `docker exec ... python3` (разово) |
| `patches/patches/tasks.py` | порядок задач кейса: 1..N, закрывающая задача — последняя | bind-mount в `app` (или собирается в образ, см. Dockerfile) |
| `patches/patches/nginx.conf` | полный patched-конфиг nginx с блоком `location ^~ /_app/` (для раскладки `iris-patch/`) | заменяет конфиг в образе/монтируется |
| `patches/patches/ctx.js` | запоминает `currentCaseID` в `localStorage` — контекст кейса для виджетов/уведомлений | вставляется в клиентский бандл |
| `patches/dashboard/soc-dashboard.json` + `scripts/create-soc-dashboard.py` | дашборд «SOC — открытые кейсы и алерты» (создаётся через API IRIS) | `IRIS_API_KEY=... python3 scripts/create-soc-dashboard.py https://host:8446` |
| `patches/compose/docker-compose.override.yml` | монтирует перечисленные файлы и подменяет entrypoint nginx | `docker compose up -d` |
| `patches/backend/Dockerfile` | вариант «собрать образ» (beta.22): копирует `tasks.py` внутрь образа | `docker build` |
| `iris-patch/patches/configuration.py` | старый CORS/origin патч | **на beta.23 не нужен** — origin нативный, см. ниже |

## Как применять (актуальная раскладка)

```bash
cd /opt/iris-web                     # каталог стека
cp -a <repo>/patches ./patches       # файлы патчей
cp -a <repo>/patches/compose/docker-compose.override.yml ./docker-compose.override.yml
docker compose up -d
```

Дальше:

1. `docker compose ps` — все контейнеры healthy.
2. Логи nginx: должно быть `[iris-nginx] patch applied and reloaded`.
3. Проверка патча nginx:
   `docker exec iris_nginx nginx -T | grep -E "gzip on|http2 on|iris_immutable_assets"`
4. Проверка кэша ассетов:
   `curl -skI https://127.0.0.1:8446/_app/immutable/entry/start.js | grep -i cache-control` → `immutable`.
5. Проверка дат в кейсе: открыть кейс, у `open_date` должно быть время, не `00:00`.

Важно: **не раздавайте `/_app/` из копии клиентской сборки.** Рассинхрон сборки даёт
пустые страницы кейсов; блок в nginx должен проксировать в живой frontend.

## Обновление IRIS (после смены тега)

```bash
./reapply-patches.sh v3.0.0-beta.23
```

Скрипт вытаскивает `models/cases.py`, `schema/marshables.py`, `configuration.py` из нового образа,
повторно накладывает правки в `patches/` и мигрирует даты кейсов в `timestamp`.
**Не** пересобирает backend: `tasks.py` и агрегации дашборда переносятся вручную — см.
`UPGRADE_CHECKLIST.md`, п.1.

Регресс после обновления: `bash scripts/verify.sh` (контейнеры, UI 200, API, прокси) и
`bash /root/iris-smoke.sh` на стенде.

## Что НЕ патч, а конфигурация

- **Пустые кейсы / «скелетон» вместо тела кейса.** Это не патч, а переменная окружения:
  Socket.IO отклоняет рукопожатие, если origin не разрешён. В `.env`:
  ```
  IRIS_ALLOW_ORIGIN=https://<домен>:8446,https://<IP>:8446
  PUBLIC_EXTERNAL_API_URL=https://<домен>:8446
  ```
  После правки — `docker compose up -d --force-recreate app worker`.
  Проверка: `curl -H "Origin: https://<домен>:8446" http://127.0.0.1:8446/socket.io/?EIO=4&transport=polling`
  должен вернуть 200 (а не 400 «Not an accepted origin»).
  На beta.23 отдельный `configuration.py` не нужен.
- **Самоподписанный сертификат** — только предупреждение браузера, на загрузку данных не влияет.

## Откат

Все изменения — файлы и compose-override:

```bash
docker compose down
mv docker-compose.override.yml docker-compose.override.yml.off
docker compose up -d
```

Каталог `patches/` при этом остаётся, но перестаёт монтироваться. Бэкапы, которые делает
`reapply-patches.sh`, лежат рядом с файлами как `*.bak-<timestamp>`.
