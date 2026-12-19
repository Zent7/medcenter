# Названия пачек бланков (пункт 3)

Изменение для `Zent7/vova-medcenter`, сделанное поверх `main` 3e382a7.
Его ещё нет в `main` (и на сайте клиники): пуш ждёт подтверждения.

Применить: в чистой копии `vova-medcenter` на 3e382a7 выполнить
`git am /путь/к/0001-blank-pack-names.patch`.

Скриншоты проверки лежат в `screenshots/`.

# Вкладки в карточке психиатра

`0002-psychiatrist-tabs.patch` — для `Zent7/vova-medcenter` поверх `main` aa22c1a
(от пункта 3 не зависит). Вкладки «Психическое состояние», «Алкоголь»,
«Диагноз» переключаются сразу, без сохранения карточки на сервер.
Применить: `git am /путь/к/0002-psychiatrist-tabs.patch`.
Скриншот: `screenshots/psychiatrist-tab-alcohol.png`.
