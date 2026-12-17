<p align="center">
  <img src="icon.png" width="112" alt="Agentmeister">
</p>

<h1 align="center">Agentmeister для Android и iPhone</h1>

<p align="center"><a href="README.md">English</a> · Русский</p>

Приложение на телефон для [Agentmeister](https://github.com/kopylovis/agentmeister/blob/main/README.ru.md), программы
для macOS, в которой работают Claude Code, Codex и Antigravity. Оно показывает вкладки твоего Mac. С телефона можно
отвечать на вопросы и запросы разрешений, отправлять запросы и файлы, открывать сессии и смотреть диффы. С
ИИ-сервисами общается только Mac, телефон к ним не обращается.

| | Android | iPhone |
| --- | --- | --- |
| Установка | [Скачать agentmeister.apk](https://github.com/kopylovis/agentmeister-mobile-releases/releases/latest/download/agentmeister.apk) | [Вступить в TestFlight](https://testflight.apple.com/join/vsGDyrRV) |
| Система | Android 13 или новее | iOS 26 или новее |
| Обновления | В приложении, каждое подтверждаешь сам | Через TestFlight |
| Что нового | [Релизы](https://github.com/kopylovis/agentmeister-mobile-releases/releases) | В TestFlight |

Здесь лежат подписанные сборки для Android. Бету для iPhone Apple не дает ставить из файла, поэтому сборки iOS тут нет,
только ссылка на TestFlight.

## Android

1. Скачай на телефон [agentmeister.apk](https://github.com/kopylovis/agentmeister-mobile-releases/releases/latest/download/agentmeister.apk)
   и открой его.
2. Android попросит разрешить установку из браузера или файлового менеджера. Разреши и подтверди.

Дальше приложение само ищет новую сборку, когда ты его разблокируешь, и показывает плашку. Проверить вручную можно в
разделе «Настройки › Приложение › Проверить обновления». Перед установкой приложение сверяет размер, SHA-256, версию и
сертификат подписи.

<table>
  <tr>
    <td width="25%"><img src="screenshots/ru/android-tabs-dark.png#gh-dark-mode-only" alt="Вкладки Mac на Android"><img src="screenshots/ru/android-tabs-light.png#gh-light-mode-only" alt="Вкладки Mac на Android"></td>
    <td width="25%"><img src="screenshots/ru/android-approval-dark.png#gh-dark-mode-only" alt="Запрос разрешения на Android"><img src="screenshots/ru/android-approval-light.png#gh-light-mode-only" alt="Запрос разрешения на Android"></td>
    <td width="25%"><img src="screenshots/ru/android-choice-dark.png#gh-dark-mode-only" alt="Вопрос Claude с вариантами на Android"><img src="screenshots/ru/android-choice-light.png#gh-light-mode-only" alt="Вопрос Claude с вариантами на Android"></td>
    <td width="25%"><img src="screenshots/ru/android-browser-dark.png#gh-dark-mode-only" alt="Браузер через proxy Mac на Android"><img src="screenshots/ru/android-browser-light.png#gh-light-mode-only" alt="Браузер через proxy Mac на Android"></td>
  </tr>
</table>

## iPhone

1. Поставь [TestFlight](https://apps.apple.com/app/testflight/id899247664) из App Store.
2. Открой [приглашение](https://testflight.apple.com/join/vsGDyrRV) на iPhone и нажми «Установить». Число мест в бете
   ограничено, и по ссылке может открыться сообщение, что их нет.

TestFlight ставит новые сборки и показывает, что изменилось. Сборка работает 90 дней, с новой срок начинается заново.

<table>
  <tr>
    <td width="25%"><img src="screenshots/ru/iphone-tabs-dark.png#gh-dark-mode-only" alt="Вкладки Mac на iPhone"><img src="screenshots/ru/iphone-tabs-light.png#gh-light-mode-only" alt="Вкладки Mac на iPhone"></td>
    <td width="25%"><img src="screenshots/ru/iphone-approval-dark.png#gh-dark-mode-only" alt="Запрос разрешения на iPhone"><img src="screenshots/ru/iphone-approval-light.png#gh-light-mode-only" alt="Запрос разрешения на iPhone"></td>
    <td width="25%"><img src="screenshots/ru/iphone-choice-dark.png#gh-dark-mode-only" alt="Вопрос Claude с вариантами на iPhone"><img src="screenshots/ru/iphone-choice-light.png#gh-light-mode-only" alt="Вопрос Claude с вариантами на iPhone"></td>
    <td width="25%"><img src="screenshots/ru/iphone-browser-dark.png#gh-dark-mode-only" alt="Браузер через proxy Mac на iPhone"><img src="screenshots/ru/iphone-browser-light.png#gh-light-mode-only" alt="Браузер через proxy Mac на iPhone"></td>
  </tr>
</table>

## Подключение к Mac

Нужны [Agentmeister на Mac](https://github.com/kopylovis/agentmeister/blob/main/README.ru.md) и ретранслятор, через который
они находят друг друга. Для общего нужен ключ, [его можно попросить здесь](https://remote.monoroh.com/access/). Можно
запустить и [свой](https://github.com/kopylovis/agentmeister/blob/main/remote/relay/README.md).

1. На Mac открой «Настройки › Удаленный доступ» и включи доступ.
2. Нажми «Подключить» и выбери телефон по QR-коду. Код действует 2 минуты.
3. Отсканируй его в приложении и введи на Mac шесть цифр с телефона.

Ретранслятор не может прочитать сообщения между телефоном и Mac. Приложение закрыто отпечатком, Face ID или PIN-кодом.
[Подробнее о приложении](https://github.com/kopylovis/agentmeister/blob/main/docs/ru/remote.md).

## Как проверить APK самому

В каждом релизе есть `app-release.json` с версией, размером и SHA-256 файла.

```bash
shasum -a 256 agentmeister.apk
apksigner verify --print-certs agentmeister.apk
```

SHA-256 сертификата подписи всегда один и тот же:

```
7a93975fdccc972a6af73d8520bcd5dd0bcdcce3e9872c1845a563901829ebc6
```

## Ошибки и идеи

Пиши в [issues](https://github.com/kopylovis/agentmeister-mobile-releases/issues), укажи модель телефона, версию системы и сборку приложения. Сначала
убери со снимков ключи, коды подключения и личный текст.

На снимках выдуманные проекты из демо-режима приложения.
