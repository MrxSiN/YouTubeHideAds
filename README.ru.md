<div align="center">

<img src="docs/icon.svg" width="120" alt="YouTube Hide Ads">

# YouTube Hide Ads

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · **Русский** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**Модуль Xposed, который убирает рекламу из YouTube: каждое решение написано на Brainfuck, всё остальное на XAX.**

[![Release](https://img.shields.io/github/v/release/MrxSiN/YouTubeHideAds?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/MrxSiN/YouTubeHideAds/releases)
[![Downloads](https://img.shields.io/github/downloads/MrxSiN/YouTubeHideAds/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/MrxSiN/YouTubeHideAds/releases)
[![Android](https://img.shields.io/badge/Android-9.0%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](README.md#install)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-EA4AAA?logo=githubsponsors&logoColor=fff&style=for-the-badge)](https://github.com/sponsors/MrxSiN)

<img src="docs/images/settings-pages.png" width="720" alt="Меню настроек, страница проигрывателя и статистика">

</div>

## Возможности

- **Реклама убирается до показа:** реклама в видео и Shorts, в ленте и поиске, промо Premium и полноэкранные акции (включая полки Premium в ленте на главной). Никаких пустых мест.
- **Встроенный SponsorBlock**: цветные сегменты на полосе перемотки и кнопка в плеере для ручного пропуска, голосования и отправки сегментов.
- **Плеер:** скорость и качество по умолчанию, предпочитаемые языки субтитров, фоновое воспроизведение, оригинальная дорожка, запоминание позиции в трансляции, перемотка касанием, повтор, кнопка скорости и счётчик Return YouTube Dislike.
- **Жесты:** в полноэкранном режиме свайп слева меняет яркость, справа громкость; не срабатывает над чатом трансляции, панелями и списком «Другие видео». Индикаторы расположены как на экране 16:9, в стороне от камеры в вырезе.
- **Лента:** скрытие блоков Shorts, постов, превью, Playables и ИИ-каналов, чёрный список каналов и ключевых слов, миниатюры DeArrow.
- **Shorts:** скрытие отдельных кнопок и панелей, скрытие публикаций сообщества в проигрывателе Shorts, пропуск прямых трансляций в Shorts.
- **Настройки в стиле YouTube** в **Вы → Настройки → YouTube Hide Ads**, на языке YouTube (10 языков): выглядят как собственные настройки YouTube, по странице на раздел.
- **Статистика:** локальная сводка удалённой рекламы (за 7 дней, по типам) и времени, сэкономленного SponsorBlock. Без аккаунта, истории, ID видео и сети.
- **Загрузки:** выберите качество (до 4K) и сохраните прямо в `Download/YouTube` или передайте менеджеру загрузок, например 1DM, со звуком. В YouTube Music песни скачиваются из их меню, а альбомы со своей страницы, в приложении или в виде M4A. См. [загрузки](docs/DOWNLOADS.md).

Новые дополнения по умолчанию выключены. Все настройки и их значения по умолчанию перечислены в [документации](docs/README.md#settings-and-defaults).

**YouTube Music** (с 1.4.0), со своей страницей настроек в **Аккаунт → Настройки → YouTube Hide Ads**: скрытие рекламы, промо Premium, [фоновое воспроизведение](docs/MUSIC_BACKGROUND_PLAYBACK.md), [эксклюзивное аудио и необязательный переключатель Аудио/Видео](docs/MUSIC_AUDIO_PLAYBACK.md). В обоих приложениях также есть необязательные [загрузки в приложении и внешние, с экспортом](docs/DOWNLOADS.md), по умолчанию выключенные. SponsorBlock только для YouTube.

## Установка

1. Скачайте APK из [Releases](https://github.com/MrxSiN/YouTubeHideAds/releases) или с [modules.lsposed.org](https://modules.lsposed.org/module/io.github.mrxsin.youtubehideads).
2. Включите его в [Vector](https://github.com/JingMatrix/Vector) или LSPosed (libxposed API 102), указав в области действия YouTube и, если нужно, YouTube Music.
3. Принудительно остановите приложение и откройте его снова.

Нужен Android 9 или новее на arm64 и root для фреймворка. Сам модуль не запрашивает никаких разрешений.

## Совместимость

| YouTube | Модуль | Статус |
|---|---|---|
| 21.49.127, YouTube Music 9.50.51 | 1.5.1 (build 171) | ✅ Работает |
| 21.49.127, YouTube Music 9.47.52 | 1.5.0 (build 170) | ✅ Работает |
| 21.47.483, YouTube Music 9.47.52 | 1.5.0 (build 170) | ✅ Работает |
| 21.47.483, YouTube Music 9.47.52 | 1.4.4 (build 169) | ✅ Работает |
| 21.47.483, YouTube Music 9.47.52 | 1.4.3 (build 168) | ✅ Работает |
| 21.47.483, YouTube Music 9.47.52 | 1.4.2 (build 167) | ✅ Работает |
| 21.45.88, YouTube Music 9.47.52 | 1.4.1 (build 166) | ✅ Работает (переустановка: новый ключ подписи) |
| 21.45.88, YouTube Music 9.46.51 | 1.4.0 (build 165) | ✅ Работает |
| 21.45.88 | 1.3.0 (build 157) | ✅ Работает |
| 21.43.523 | 1.2.0 | ✅ Работает |
| 21.42.243 | 1.1.0 | ✅ Работает |

Проверено на Pixel 8 Pro и Pixel 11 Pro с Android 17 и Vector 2.2. В YouTube 21.49 больше нет экрана предложения Premium, поэтому в разделе «Совместимость и диагностика» этот один переключатель показан как «Не обнаружено». YouTube переименовывает внутренние классы почти в каждом
обновлении. Модуль заново находит нужные цели по структуре и отключает функцию, а не гадает,
если не может. История: [журнал изменений](CHANGELOG.md) · подробности: [совместимость](docs/COMPATIBILITY.md).

## Известные ограничения

- Приложения с фильтрацией HTTPS, например AdGuard, могут блокировать SponsorBlock, проверку обновлений, счётчик дизлайков и DeArrow; см. [ниже](README.md#sponsorblock-or-update-check-never-connects).
- DeArrow заменяет миниатюры, но не заголовки. Собственное меню скорости YouTube по-прежнему показывает 1x после применения скорости по умолчанию.
- Качество по умолчанию при мобильном интернете, прямые трансляции в Shorts и блокировка автоматических субтитров не проверялись на телефоне.
- Проверено только в тёмной теме и только на одном телефоне.
- Free Download Manager сохраняет файлы из **Скачать через другое приложение** как `untitled.mp4`; 1DM и **Сохранить на телефон** используют название видео.

Всё проверенное и непроверенное: [покрытие функций](docs/FEATURE_COVERAGE.md).

## Устранение неполадок

| Проблема | Что сделать |
|---|---|
| В журнале фреймворка нет строк `YouTubeHideAds:` | Проверьте, что YouTube указан в области действия, затем принудительно остановите его. |
| Переключатель ленты как будто не работает | Обновите ленту. |
| Перестало работать после обновления YouTube | Откройте **О модуле → Совместимость и диагностика → Сообщить о проблеме**. |

### SponsorBlock или проверка обновлений не подключается

Это относится и к счётчику дизлайков, и к DeArrow. В журнале видно `NOT_ENOUGH_SCTS`. Приложение с фильтрацией HTTPS подменяет сертификат соединения, а проверка
прозрачности сертификатов в YouTube его отклоняет. В AdGuard добавьте в **Фильтрация HTTPS → Исключения**:
`sponsor.ajay.app`, `github.com`, `returnyoutubedislikeapi.com`, `dearrow-thumb.ajay.app`. Затем перезапустите YouTube.

## Как это работает

Brainfuck решает, XAX действует. Девять политик на Brainfuck решают, например, является ли компонент
рекламой, можно ли при перемотке пропустить сегмент и является ли касание свайпом. Их заранее компилирует в
AArch64 [BBC](https://github.com/MrxSiN/BBC). Хуки, поиск, настройки и сеть собраны в одно хранилище
[XAX](https://github.com/MrxSiN/XAX), которое компилируется в DEX. В репозитории нет исходного кода приложения на Java, Kotlin или C.

[Архитектура](docs/ARCHITECTURE_BRAINFUCK_XAX.md) · [сборка](docs/BUILD.md) · [вся документация](docs/README.md) · [свидетельства](evidence/README.md)

## Поддержка

Если модуль вам полезен, можно [поддержать его разработку](https://github.com/sponsors/MrxSiN).

## Благодарности и лицензия

[DexKit](https://github.com/LuckyPray/DexKit), [libxposed](https://github.com/libxposed/api),
[Vector](https://github.com/JingMatrix/Vector), [SponsorBlock](https://sponsor.ajay.app),
[Return YouTube Dislike](https://returnyoutubedislike.com), [DeArrow](https://dearrow.ajay.app),
[AiSList](https://github.com/Override92/AiSList) (CC BY-NC 4.0, не входит в сборку) и
[Morphe Patches](https://github.com/MorpheApp/morphe-patches), использованный как образец поведения
([уведомление](LICENSES/Morphe-NOTICE.txt)).

GPL-3.0-or-later. См. [NOTICE](NOTICE) и [происхождение кода из upstream](docs/UPSTREAM_PROVENANCE.md).
Проект не связан с Google или YouTube.
