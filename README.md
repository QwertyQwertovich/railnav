# RailNav

An Android app for finding trips, mainly by rail, across Europe. Kotlin and Jetpack Compose. English and Russian. [По-русски ниже](#по-русски)

<img src="https://qwertyqwertovich.github.io/depo/shots/railnav/en-1.webp" width="220" alt="Results"> <img src="https://qwertyqwertovich.github.io/depo/shots/railnav/en-2.webp" width="220" alt="Search">

**[Download APK](https://github.com/QwertyQwertovich/railnav/releases/latest/download/RailNav.apk)** · [App page](https://qwertyqwertovich.github.io/depo/railnav/)

## Timetable sources (Settings → Timetable source)
- **Transitous** (MOTIS 2, all of Europe, open data): the default. Live times where operators provide them.
- **Deutsche Bahn (bahn.de)**: the website's unofficial API. Exact platforms and DB live times, but bahn.de may temporarily block requests (`OPS_BLOCKED`).
- **Offline**: GTFS from gtfs.de (DB long-distance and regional trains, about 15 MB to download and 58 MB on the device), routed on the phone with the Connection Scan algorithm. The app can switch to it by itself when there is no network.

## Features
- Stops on the way with minimum and maximum stay, in a fixed or free order; return trips and tours through a list of cities
- A choice of transport types, a particular station or any station in a city, favourite stations and departure times
- A vector map (MapLibre + OpenFreeMap) with all options at once
- Station boards with live times; tap a train to see its whole route
- Saved trips with alerts for departure, arrival, transfer, platform and a transfer at risk
- Alternatives for a delayed or cancelled train
- Sharing: the route is stored in the link itself (after `#`), and the page can open it in the app
- "Open in DB": the same search on bahn.de or in DB Navigator

## Building
JDK 17: `./gradlew :app:assembleDebug`. Tests on real data: `./gradlew :app:testDebugUnitTest -Dgtfs.dir=<folder with fv.zip/rv.zip> -Donline=true`

Data: Transitous / MOTIS, gtfs.de (CC BY 4.0), © OpenStreetMap contributors.

---

## По-русски

Android-приложение (Kotlin + Jetpack Compose) для поиска маршрутов, прежде всего по железной дороге.

### Источники данных (Настройки → Источник расписаний)
- **Transitous** (MOTIS 2, вся Европа, открытые данные): по умолчанию. Реалтайм есть там, где его отдают операторы.
- **Deutsche Bahn (bahn.de)**: неофициальный API сайта. Точные платформы и реалтайм DB, но bahn.de может временно блокировать запросы (`OPS_BLOCKED`).
- **Офлайн**: GTFS с gtfs.de (DB дальнее + региональные поезда, ~15 МБ архив → ~58 МБ на устройстве), маршрутизация алгоритмом Connection Scan на телефоне. Если включено «без сети использовать офлайн», приложение переключается само.

### Возможности
- Фильтр по видам транспорта в отдельном окне (ICE, IC/EC, ночные, RE, RB, S-Bahn, U-Bahn, трамвай, автобусы, паромы). RE и RB различаются по названию линии.
- Векторная карта (MapLibre + OpenFreeMap) со всеми вариантами сразу; тап по линии выделяет вариант.
- Промежуточные точки с мин./макс. стоянкой, строгий или свободный порядок; туда-обратно (можно без «Куда»: разворот в последнем городе) с возвратом «рано / не раньше / как можно позже».
- Избранные станции и города (☆ в выборе места), избранное время отправления («ближайшее воскресенье 05:00»).
- «Туда и обратно / путешествие»: без «Куда» — объезд городов из списка и возврат в старт.
- Табло станции: отправления и прибытия с реальным временем, раньше/позже, свой выбор транспорта; нажатие на поезд — вся его трасса.
- Полная трасса поезда из маршрута, значки поездов на карте по расписанию, промежуточные остановки при приближении.
- «Открыть в DB»: поиск на bahn.de / в DB Navigator с теми же станциями и временем.
- Живое время рядом с плановым (✓ — по расписанию), раздельные прибытие/отправление на остановках.
- Конкретная станция или «любой вокзал города».
- Сохранение поездок, уведомления (отправление, прибытие, пересадка, платформа, «пересадка под угрозой»), фоновое обновление реалтайма раз в 15 минут.
- «Опоздание / отмена → альтернативы» для каждого поезда.
- «Поделиться»: только ссылка / кратко / подробно, текст можно поправить. Ссылка ведёт на страницу
  https://qwertyqwertovich.github.io/railnav/ — маршрут хранится в самой ссылке (после `#`), оттуда его можно открыть в приложении или скачать APK.

### Скачать
Актуальный APK: https://github.com/QwertyQwertovich/railnav/releases/latest/download/RailNav.apk

### Сборка
```
./gradlew :app:assembleDebug
```
Нужен JDK 17 (переменная `JAVA_HOME` или Android Studio). Тесты на реальных данных:
```
./gradlew :app:testDebugUnitTest -Dgtfs.dir=<папка с fv.zip/rv.zip> -Donline=true
```

Данные: Transitous / MOTIS, gtfs.de (CC BY 4.0), © OpenStreetMap contributors.
