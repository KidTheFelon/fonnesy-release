# Fonnesy Desktop Releases

Публичный репозиторий релизов и канала автообновлений десктопного клиента **Fonnesy** (Windows, Tauri).

Исходный код приложения находится в приватном репозитории `KidTheFelon/fonnesy`. Сюда попадают только артефакты релизов — без исходников, секретов и ключей.

## Что здесь лежит

- **Установщик Windows (NSIS)** — основной артефакт релиза (`.exe`).
- **`latest.json`** — манифест автообновления для встроенного Tauri updater.
- Подписанные updater-артефакты, которые генерирует сборка (`includeUpdaterJson: true`).

## Скачать

Актуальная версия — на странице [Releases](https://github.com/KidTheFelon/fonnesy-release/releases/latest).

Приложение также проверяет обновления само: встроенный updater читает `latest.json` из latest release этого репозитория.

## Как сюда попадают релизы

Релизы публикуются автоматически из приватного репозитория `KidTheFelon/fonnesy` через GitHub Actions (`.github/workflows/release-windows.yml`, `tauri-apps/tauri-action`).

Обычный поток:

1. В приватном репо поднимается версия в `songyx-app/src-tauri/tauri.conf.json`.
2. Прогоняются проверки (`check` / `test:unit` / `build`).
3. Создаётся и пушится тег вида `vX.Y.Z`.
4. Workflow собирает sidecar (`fonnesy-api`) и NSIS-установщик, затем публикует релиз в этот репозиторий.

Ручной запуск workflow тоже поддерживается (`workflow_dispatch`) — можно собрать draft или опубликовать сразу.

## Что не должно попадать в этот репозиторий

- Исходный код Fonnesy.
- Токены, сертификаты, приватные ключи подписи.
- Dev-артефакты и временные файлы сборки.

## Для мейнтейнеров

- Целевая ветка для cross-repo release: `main` (в этом репо должен существовать хотя бы README, чтобы было куда привязать release commitish).
- Updater endpoint в приложении: `https://github.com/KidTheFelon/fonnesy-release/releases/latest/download/latest.json`.
- Подпись updater-артефактов выполняется на стороне сборки (секреты `TAURI_SIGNING_PRIVATE_KEY` / `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` хранятся в приватном репо).
- Code signing Windows-установщика настраивается отдельно сертификатом в CI.

## Платформа

Сейчас официальный таргет — **Windows (NSIS)**. Другие платформы появятся, когда для них будет готов и проверен релизный пайплайн.
