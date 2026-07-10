[![Platform](https://img.shields.io/badge/Platform-%20Android%20%7C%20Android%20TV%20%7C%20iOS%20%7C%20macOS%20%7C%20Windows%20%7C%20Linux-informational.svg)](https://github.com/LXST-CODE/v2RayTun/wiki/home)
[![Android](https://img.shields.io/badge/Android-7%2B-informational.svg)](https://developer.android.com/about/versions/nougat)
[![iOS](https://img.shields.io/badge/iOS-16.0%2B-informational.svg)](https://go.dev/wiki/MinimumRequirements)
[![macOS](https://img.shields.io/badge/macOS-13.0%2B-informational.svg)](https://go.dev/wiki/MinimumRequirements)
[![Windows](https://img.shields.io/badge/Windows-10%2B-informational.svg)](https://docs.flutter.dev/reference/supported-platforms)
[![Arch](https://img.shields.io/badge/Arch-x64-informational.svg)](https://go.dev/wiki/MinimumRequirements)
[![Chat on Telegram](https://img.shields.io/badge/Chat%20on-Telegram-lightgray.svg)](https://t.me/v2raytun)

# v2RayTun — Proxy Client

**v2RayTun** — кроссплатформенный proxy-клиент нового поколения, использующий [Xray Core](https://github.com/XTLS/Xray-core) в качестве основного сетевого движка. Приложение разработано для различных платформ и доступно на **Android**, **Android TV**, **iOS**, **macOS**, **Windows** и **Linux**.

> Этот репозиторий является центральным источником информации о проекте: здесь публикуются обновления, релизные материалы, отчёты об ошибках, предложения по развитию и технические сведения для отдельных платформ.

---

## Releases

Свежие версии приложений, доступные сборки и описание изменений публикуются в следующих источниках:

* [Telegram Releases](https://t.me/v2raytun/3)
* [GitHub Releases](https://github.com/LXST-CODE/v2RayTun/releases)

Также приложение доступно через официальные каталоги приложений:

* [Google Play](https://play.google.com/store/apps/details?id=com.v2raytun.android)
* [App Store](https://apps.apple.com/us/app/v2raytun/id6476628951)

> [!NOTE]
> Версия приложения в App Store пока недоступна для пользователей из региона RU.

---

## Usage

> [!WARNING]
> **v2RayTun** не предоставляет собственные VPN-сервисы, готовые прокси-серверы, встроенные подписки или заранее подготовленные конфигурации.

Для работы пользователь должен самостоятельно добавить необходимые конфигурации или ссылки подписок.

После импорта данных приложение позволяет управлять активными подключениями и использовать выбранные параметры сети.

---

## Independent release tracks

**v2RayTun** использует раздельные процессы разработки и выпуска для каждой поддерживаемой платформы.

Единая версия для всех систем отсутствует — каждая платформа может иметь собственный график обновлений, нумерацию релизов и особенности реализации.

| Release track       | Platforms           | Codebase       | Notes                                                                                                         |
| ------------------- | ------------------- | -------------- | ------------------------------------------------------------------------------------------------------------- |
| Android             | Android, Android TV | Kotlin         | Общая кодовая база с отдельными интерфейсами, поддержкой Android TV и специализированными ресурсами платформы |
| Desktop             | Windows, Linux      | Flutter / Dart | Общая основа приложения с различными вариантами сборки, упаковки и требованиями окружения                     |
| iOS                 | iOS, iPadOS         | Swift          | Независимая ветка разработки с отдельным циклом публикации через App Store                                    |
| macOS Apple Silicon | macOS M2+           | Swift          | Оптимизированные сборки для устройств на базе Apple Silicon                                                   |
| macOS Intel         | macOS Intel         | Swift          | Отдельная версия для компьютеров Mac с процессорами Intel                                                     |

---

## Roadmap

[Public Roadmap](https://github.com/users/LXST-CODE/projects/1) ведётся с использованием **GitHub Projects**.

В разделе дорожной карты могут содержаться:

* будущие направления развития;
* запланированные функции;
* известные ограничения;
* задачи для подготовки новых релизов;
* пользовательские предложения и статус их рассмотрения.

---

## Issues and feedback

Раздел **GitHub Issues** предназначен для отправки:

* сообщений о проблемах;
* запросов новых функций;
* обращений по вопросам совместимости с платформами;
* предложений по улучшению проекта.

При создании нового обращения рекомендуется использовать подготовленные шаблоны.

---

## Languages

Русские пояснения могут добавляться в отдельных местах, если это помогает сделать документацию более доступной для пользователей.

Основная структура репозитория, документация и организация материалов проекта поддерживаются на английском языке.
