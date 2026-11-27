# Barvy Data (`mizgiroff/barvy-data`)

Репозиторий данных и каталогов для Android-приложения **Barvy**.

## Структура
- `countries.json` — индекс доступных стран и ссылки на их каталоги.
- `ua/catalog.json` — каталог Украины (стартово 604 локации, формат с полями `country`, `region`, `imageUrl` и совместимостью с `fileId`).
- `ua/images/` — папка для картинок (прямая раздача через `raw.githubusercontent.com`).
- `vip_codes.json` — список кодов доступа.

## Как развернуть (Этап 1)
1. Создайте на GitHub публичный репозиторий `barvy-data` под аккаунтом `mizgiroff`.
2. Загрузите в корень репозитория содержимое этого архива (`countries.json`, `ua/`, `vip_codes.json`, `README.md`).
