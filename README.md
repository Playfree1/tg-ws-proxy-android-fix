# Telegram WS Proxy Android — Playfree Fix

Локальный MTProto-прокси для Telegram на Android. Приложение принимает соединения на `127.0.0.1:1443` и передаёт трафик дата-центрам Telegram напрямую или через Cloudflare. Интерфейс написан на Kotlin, сетевой движок — на Rust.

## Что исправлено

- Автоматический режим использует прямые маршруты к DC2 и DC4 из настольной версии.
- Прокси сначала пробует WSS через порт 443. Если TLS-маршрут до Cloudflare недоступен, он пробует WebSocket через порт 80. Трафик внутри соединения остаётся зашифрованным протоколом MTProto.
- Перебор Cloudflare-маршрутов ограничен по времени и завершается, как только найден рабочий маршрут.
- Надпись «Прокси запущен» означает, что приложение слушает локальный порт. Статус соединения с дата-центром показывает Telegram.

## Установка и запуск

1. Установите APK. Сборка с параметром `-PlocalBuild=true` отображается как **TG WS Proxy Local** и устанавливается рядом с исходной версией.
2. Откройте приложение и нажмите на значок Telegram в центре экрана, чтобы запустить прокси.
3. Нажмите **«Применить в Telegram»** и подтвердите добавление прокси.
4. В настройках прокси Telegram включите **«Использовать прокси»**, если переключатель выключен. Для `127.0.0.1:1443` должен появиться статус **«Подключён»**.

## Сборка на Windows

Понадобятся JDK 21, Android SDK 35, Android NDK, Rust stable и MSVC Build Tools. Укажите путь к SDK через `ANDROID_HOME` или `sdk.dir` в `local.properties`. Запустите команды из корня проекта в **x64 Native Tools Command Prompt for Visual Studio**.

```bat
build_so.bat
gradlew.bat :app:assembleArm64Debug -PlocalBuild=true
```

`build_so.bat` пересобирает Rust-библиотеки для ARM64 и ARMv7. APK из примера появится в `app/build/outputs/apk/arm64/debug/`. Для APK с обеими архитектурами используйте задачу `:app:assembleUniversalDebug`.

Для подписанной release-сборки задайте `KEYSTORE_FILE`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` и `KEY_PASSWORD` в локальном `local.properties`. Затем выполните `gradlew.bat :app:assembleArm64Release -PlocalBuild=true`. Для установки поверх ранее подписанной версии используйте тот же ключ подписи.

## Проверка

Сборка ARM64 `1.2.3-local` проверена с официальным клиентом Telegram на Infinix NOTE 30 Pro под Android 14. Прокси получил ответы от DC2 и DC4 по Wi-Fi и LTE. На эмуляторе также проверены фоновая работа, соединение с выключенным экраном и повторный запуск сервиса.

## Лицензия

Android-форк распространяется под [GPLv3](LICENSE). Настольный проект Flowseal распространяется под MIT. [Исходный Android-форк](https://github.com/amurcanov/tg-ws-proxy-android) и [настольный tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy).
