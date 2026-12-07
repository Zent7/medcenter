# Патчи для `Zent7/vova-medcenter`

## Пункт 13 — фильтр журнала по услуге

`0002-journal-service-filter.patch`, сделан поверх `main` 2a109a7.
Его ещё нет в `main` (и на сайте клиники): у этой сессии нет права пушить
в `vova-medcenter`.

В заголовке столбца «Категории и условия допуска» на Главной появился
список услуг. Выбрали «ЛМК» — в журнале остаются только люди с
обращением на ЛМК; «Все услуги» возвращает полный список. Отбор делает
сервер (`service_ids` у `GET /dashboard/encounter-rows`), поэтому он
идёт по всей базе и сочетается с поиском и периодом. Миграций нет.

Применить: в чистой копии `vova-medcenter` на 2a109a7 выполнить
`git am /путь/к/0002-journal-service-filter.patch`.

Проверка: backend — 948 тестов, frontend — 585 тестов, все прошли;
вживую на локальной PostgreSQL — `screenshots/service-filter-all.png`
(все услуги) и `screenshots/service-filter-lmk.png` (только ЛМК).

## Пункт 3 — названия пачек бланков

`0001-blank-pack-names.patch` уже в `main` (миграция
`20261204_0032_add_blank_batch_part_name.py` есть в 2a109a7); применять
его больше не нужно. Скриншоты: `screenshots/pack-names-*.png`.
