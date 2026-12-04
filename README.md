<p align="center">
  <img src="media/dsbm-banner.png" alt="ShizoDS118 · DSbm · Windows x64" width="1040">
</p>

## Маршрутизация точечно

**Можно пустить Chrome напрямую, а остальные программы оставить на обычном маршруте VPN.** Выбранные приложения и их режимы сохраняются после выключения ПК.

1. Запусти Chrome. Если VPN уже подключён, отключи его на время настройки.
2. Открой **Маршрутизация точечно → Выбрать запущенные приложения…**. Найди **Chrome** по значку или введи в поиск **chrome.exe**.
3. Нажми **Добавить выбранные** и поставь нужный режим в строке Chrome.
4. Подключи VPN и открой **Active Connections**, чтобы посмотреть адреса и маршрут, который сообщает движок.

| Режим | Как работает |
|:--|:--|
| **AMG** | Обычный маршрут через AmneziaWG. |
| **DIRECT** | Обход туннеля по IP назначения. Если другой процесс обращается к тому же IP, правило действует и на него. |

<p align="center">
  <img src="media/point-routing.png" alt="Маршрутизация точечно. Chrome в DIRECT, Edge в AMG." width="725">
</p>

## Скачать

**ShizoDS118 6.0.0 · VLESS + REALITY**

- [Windows 10/11 x64 — установщик](https://github.com/cheatty/ShizoDS118/releases/download/v6.0.0/ShizoDS118-6.0.0-windows-x64-Setup.exe)
- [Android — APK (universal)](https://github.com/cheatty/ShizoDS118/releases/download/v6.0.0/ShizoDS118-6.0.0-android-universal.apk)
- [Android — APK (arm64)](https://github.com/cheatty/ShizoDS118/releases/download/v6.0.0/ShizoDS118-6.0.0-android-arm64.apk)
- [Все файлы и SHA-256](https://github.com/cheatty/ShizoDS118/releases/tag/v6.0.0)

Серверы CHIPIK уже внутри. Подписка обновляется сама из GitHub и зеркал: если сервер перестал работать, достаточно обновить файл подписки — приложение подхватит его при следующем запуске или по расписанию.

Импорт: **меню → Импорт из файла**, ссылка `vless://`, либо кнопка из @chipikVPNbot, которая открывает приложение с готовым конфигом.

Старые профили AmneziaWG (`.conf`, awg1/awg2) и MTProto-прокси продолжают работать. Архивные версии: [5.0.1 для Windows](https://github.com/cheatty/ShizoDS118/releases/tag/v5.0.1), [Android 1.1 Preview](https://github.com/cheatty/ShizoDS118/releases/tag/android-v1.1.0-preview).

## DSbm

Чёрно-красная тема с лесным фоном, медленным переливом вокруг кнопки и брызгами, которые стекают по экрану и затухают. Эффект включается при подключении VPN. Фотографии внутри темы меняются каждые пять минут, если включена автосмена. DSbm выбирается при первом запуске.

<p align="center">
  <img src="media/dsbm.png" alt="Главная ShizoDS118 в теме DSbm с чёрно-красной анимацией" width="725">
</p>

## Что есть в приложении

- **VPN.** Импорт AmneziaWG из файла или текста, Full Tunnel, DIRECT по IP/CIDR и доменам в пределах возможностей AmneziaGeo.
- **Трафик.** Загрузка и отдача за текущую сессию, текущая скорость и накопительный счётчик VPN. Общий объём хранится локально и начинает считаться с версии 4.4.
- **Active Connections.** Процессы, IP, порты и найденные домены. Метка **≈** означает возможное имя по DNS-кэшу. Доступен фильтр по добавленным приложениям.
- **Логи.** Журналы AmneziaGeo, DNS и маршрутов с поиском.
- **Трей и автозапуск.** Статус VPN и пинг в трее. В настройках можно включить запуск клиента и подключение выбранного профиля при входе в Windows.
- **Удобный запуск.** Установщик предлагает ярлыки в меню «Пуск» и на рабочем столе. Повторный запуск возвращает уже открытый клиент из трея на экран.
- **Обновления.** Клиент проверяет GitHub Releases, показывает баннер и уведомление в трее, проверяет SHA-256 установщика и обновляется с сохранением профилей, маршрутов, тем и счётчиков.
- **Обратная связь.** В настройках можно открыть @chipikVPNbot и скопировать диагностический отчёт без ключей AmneziaWG.
- **Темы.** DSbm, AURORA, OCEAN, EMERALD, SAKURA, SUNSET и редактор своей палитры. Своя фотография, ротация и визуальные настройки фона работают во всех темах.

| Active Connections | Логи |
|:--:|:--:|
| <img src="media/active-connections.png" alt="Панель активных подключений с учебными адресами" width="480"> | <img src="media/logs.png" alt="Вкладка логов с учебными событиями" width="480"> |

Адреса и записи в примерах выше учебные.

## Темы

| AURORA | OCEAN | EMERALD |
|:--:|:--:|:--:|
| <img src="media/aurora.png" alt="AURORA" width="340"> | <img src="media/ocean.png" alt="OCEAN" width="340"> | <img src="media/emerald.png" alt="EMERALD" width="340"> |

| SAKURA | SUNSET | Своя тема |
|:--:|:--:|:--:|
| <img src="media/sakura.png" alt="SAKURA" width="340"> | <img src="media/sunset.png" alt="SUNSET" width="340"> | <img src="media/custom.png" alt="Пример собственной темы" width="340"> |

<details>
<summary>Настройки оформления и фон DSbm</summary>

<p align="center">
  <img src="media/settings.png" alt="Настройки оформления ShizoDS118" width="725">
</p>

</details>

## Движок и проверка

ShizoDS118 использует AmneziaGeo 1.11.3.0. Сборка 5.0.1 проверена на установку, создание выбранных ярлыков, восстановление окна из трея, сохранение правил и счётчика, чтение локальных соединений, выбор Windows-релиза и целостность офлайн-пакета. [Движок AmneziaGeo и его лицензия](https://github.com/bor-project/amneziageo)
