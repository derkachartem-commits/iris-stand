# IRIS stand

Развёртывание DFIR-IRIS и наш патч-набор к нему.

## Состав

* `patches/` — патчи, которые накладываются на upstream IRIS (gzip, http2, immutable-ассеты,
  агрегации дашборда, модели дат, named aggregations);
* `scripts/` — установка и обновление стенда (`update-stand.sh`, `update-prod.sh`,
  `reapply-patches.sh`, `update-iris.sh`);
* `iris-patch/` — готовые к применению файлы патчей;
* `DEPLOY.md`, `UPGRADE.md`, `UPGRADE_CHECKLIST.md` — порядок развёртывания и обновления.

## Обновление IRIS

1. Прочитать `UPGRADE_CHECKLIST.md` — там перечислено всё, что нужно переложить после смены тега.
2. `./scripts/reapply-patches.sh <tag>` — переприменяет mounted-патчи и миграцию дат.
3. Образы backend/tasks.py и агрегации дашборда — вручную (см. чек-лист).
4. Регресс: `bash /root/iris-smoke.sh` на стенде (gzip, h2, immutable, origin, логин, API).

Коннекторы к IRIS живут в отдельном репозитории `iris-connectors`.
