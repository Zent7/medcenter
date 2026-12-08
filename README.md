# Названия пачек бланков (пункт 3)

Изменение для `Zent7/vova-medcenter`, сделанное поверх `main` 3e382a7.
Его ещё нет в `main` (и на сайте клиники): пуш ждёт подтверждения.

Применить: в чистой копии `vova-medcenter` на 3e382a7 выполнить
`git am /путь/к/0001-blank-pack-names.patch`.

Скриншоты проверки лежат в `screenshots/`.

# Договор: пол клиента атрибутами (0002)

Изменение для `Zent7/vova-medcenter` поверх `main` 5808ace, ещё не в `main`.
Применить: `git am /путь/к/0002-contract-sex-attributes.patch`.

Новые атрибуты шаблонов: `[CitizenCalc]` (гражданин/гражданка),
`[NotifiedCalc]` (уведомлен/уведомлена), `[AcquaintedCalc]` (ознакомлен/а),
`[RegisteredCalc]` и `[RegisteredCalcCap]` (зарегистрирован/а), вместе с уже
бывшим `[ClientNamedForm]` (именуемый/именуемая). Без пола — форма с «(а)».
