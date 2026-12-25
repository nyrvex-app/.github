<p align="center">
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.md"><img src="https://img.shields.io/badge/English-2f2a24?style=for-the-badge" alt="English"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Русский"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.de.md"><img src="https://img.shields.io/badge/Deutsch-2f2a24?style=for-the-badge" alt="Deutsch"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.es.md"><img src="https://img.shields.io/badge/Espa%C3%B1ol-2f2a24?style=for-the-badge" alt="Español"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/nyrvex-app/.github/main/profile/assets/banner.svg" alt="Nyrvex — Monitor. Analyze. Alert." width="100%">
</p>

<p align="center">
  <strong>Monitor. Analyze. Alert.</strong><br>
  Мониторинг производительности сети и инфраструктуры для self-hosting в одном бинарнике.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F-GPL--2.0--or--later-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Лицензия: GPL-2.0-or-later">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=211e1a" alt="React 19">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker ready">
  <img src="https://img.shields.io/badge/self--hosted-%D0%BE%D0%B4%D0%B8%D0%BD%20%D0%B1%D0%B8%D0%BD%D0%B0%D1%80%D0%BD%D0%B8%D0%BA-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Self-hosted, один бинарник">
</p>

## Обзор

Nyrvex — платформа для self-hosting, предназначенная для мониторинга
производительности сети и разнородной инфраструктуры из единой панели
управления. Она объединяет активные сетевые измерения — тесты скорости,
непрерывный мониторинг потерь пакетов и задержек, traceroute — с телеметрией
распределённых агентов, SNMP-устройств, Docker-хостов, узлов Proxmox,
OpenWrt-роутеров и проверок сервисов по HTTP/TCP/DNS. Результаты измерений
сохраняются в истории, отображаются в веб-интерфейсе и используются для
обнаружения инцидентов с настраиваемыми уведомлениями.

Backend представляет собой модульный монолит на Go со встроенным
React/TypeScript-фронтендом. Проект поставляется как единый бинарник для Linux,
macOS, Windows и FreeBSD либо как multi-arch Docker-образ. По умолчанию
используется SQLite; для крупных инсталляций поддерживается PostgreSQL.
Обновления в реальном времени передаются через SSE и WebSocket; внешний брокер
сообщений не требуется.

Nyrvex является форком [Netronome](https://github.com/autobrr/netronome) от
s0up и контрибьюторов autobrr и распространяется под лицензией
GPL-2.0-or-later. Исходные уведомления об авторских правах в файлах проекта
сохраняются.

## Сведения о проекте

<table>
  <tr>
    <td><strong>Развёртывание</strong></td>
    <td>Единый бинарник со встроенным веб-интерфейсом, multi-arch Docker-образ или сборка из исходников</td>
  </tr>
  <tr>
    <td><strong>Backend</strong></td>
    <td>Модульный монолит на Go 1.27, HTTP API на Gin, SSE/WebSocket, SQLite или PostgreSQL</td>
  </tr>
  <tr>
    <td><strong>Frontend</strong></td>
    <td>React 19, TypeScript 6, Vite 8, Tailwind CSS 4, TanStack Router/Query/Table</td>
  </tr>
  <tr>
    <td><strong>Компоненты</strong></td>
    <td>Go-агент для серверов, консольная панель на Rust, Telegram-бот на Rust, агент для OpenWrt-роутеров на Rust</td>
  </tr>
  <tr>
    <td><strong>Безопасность</strong></td>
    <td>Локальные учётные записи и OIDC, TOTP 2FA, API-токены со scopes, IP-whitelist, журнал аудита, опциональная блокировка редактирования</td>
  </tr>
  <tr>
    <td><strong>Лицензия</strong></td>
    <td>GPL-2.0-or-later</td>
  </tr>
</table>

## Возможности

### Производительность сети и диагностика

- Тесты скорости через Speedtest.net, iperf3 и LibreSpeed с расписанием запусков, прогрессом в реальном времени и хранением истории.
- Непрерывный мониторинг потерь пакетов по ICMP с интеграцией MTR, статистикой по каждому хопу и измерениями RTT/джиттера (среднее, min/max, p95).
- Кроссплатформенный traceroute с данными по хопам и опциональным обогащением GeoIP (Country и ASN).
- Планировщик с интервалами по длительности или точным временем запуска, случайным джиттером и настраиваемыми порогами.

### Мониторинг инфраструктуры и серверов

- Go-агенты передают CPU, память, использование дисков, температуры дисков и SMART-данные, счётчики сетевых интерфейсов через vnstat и сведения о хосте.
- Интеграция Tailscale в режимах host или tsnet, включая обнаружение агентов в tailnet и поддержку Docker Tailscale sidecar.
- SNMP-мониторинг коммутаторов и роутеров с обработкой OID для разных вендоров, трафиком по интерфейсам, состоянием портов и таблицами пересылки.
- Мониторинг Docker-хостов: обнаружение контейнеров, статистика ресурсов, логи, действия жизненного цикла и проверка обновлений образов.
- Видимость гостей Proxmox, мониторинг OpenWrt-роутеров с профилями устройств и отдельным компактным агентом, проверки сервисов по HTTP/TCP/DNS.
- История состояния сервисов и uptime, учёт инцидентов, исторические графики с выбором диапазона и baseline-обнаружение аномалий задержки и потерь пакетов.

### Оповещения и инциденты

- Уведомления по порогам для тестов скорости, потерь пакетов, задержки, метрик агентов (CPU, память, диск, трафик, температура), состояния сервисов и доступности устройств.
- Условия с выдержкой по времени, правила проблем по событиям, настраиваемая важность и cooldown для ограничения дублирующихся оповещений.
- Таймлайн инцидентов с состояниями open/resolved, длительностью, MTTR и фильтрами по типу и статусу.
- Каналы уведомлений: интеграции Shoutrrr (Discord, Telegram, Slack, Teams, SMTP, Pushover, Pushbullet, Gotify, Matrix, ntfy, вебхуки и другие), а также браузерный Web Push.
- Отдельный Telegram-бот для супергрупп с топиками: принимает подписанные события, отображает структурированные сообщения и выполняет действия с ограниченными правами через API-токены панели.

### Безопасность и эксплуатация

- Регистрация локальных учётных записей и OIDC single sign-on; двухфакторная аутентификация TOTP.
- Защита входа от перебора, rate limiting и история входов; IP-whitelist с явной обработкой доверенных reverse proxy.
- API-токены со scopes, проверяемыми для каждого действия, с атрибуцией токена в журнале аудита.
- Журнал действий в JSON Lines с ротацией; опциональная блокировка редактирования с повторным вводом пароля для изменяющих запросов; подтверждения опасных действий; SQLite-снимки перед удалением и ежедневные резервные копии.
- Конфигурация через TOML и переменные окружения `NYRVEX__`; CLI для конфигурации, пользователей, паролей и API-токенов; миграции БД для SQLite и PostgreSQL.
- Демо-режим (`--demo`) с заполненным тестовым парком для ознакомления без доступа к реальной инфраструктуре.

### Интерфейсы и интеграции

- Адаптивный веб-интерфейс с конструктором виджетов дашборда, анимированной картой сети, карточками устройств со спарклайнами, историческими графиками и глобальным поиском через командную палитру (Ctrl+K).
- Полноэкранное NOC/kiosk-табло (`/hub`) с ночным режимом и защитой от выгорания экрана; устанавливаемое PWA с браузерными push-уведомлениями.
- Светлая и тёмная темы, фоновое изображение, переключение плоских/стеклянных панелей и выбор акцентного цвета.
- Консольная панель на Rust (`nyrvex-tui`) для выделенных экранов: разделы overview, server, cooling, network, services и traffic с режимом аварийного оповещения.
- Интеграция с Home Assistant: управление устройствами на настенном экране и JSON-эндпоинт `/api/ha/summary` для REST-сенсоров.
- Опциональное чтение логов reverse proxy для визуализации запросов в реальном времени, а также утилиты relay и sentinel в репозитории.

## Архитектура

- `cmd/nyrvex` — единая точка входа для сервера (`serve`), мониторингового агента (`agent`), генерации конфигурации и управления пользователями/токенами.
- Пакеты backend в `internal/` реализуют HTTP API, транспорт SSE/WebSocket, планировщик, мониторы скорости и потерь пакетов, опрос SNMP/Docker/Proxmox/роутеров/сервисов, уведомления, хранение данных и аутентификацию.
- Frontend в `web/` собирается через Vite и встраивается в Go-бинарник; `web/dist` компилируется в исполняемый файл.
- Агенты подключаются к панели по аутентифицированному WebSocket; браузерные клиенты используют HTTP API и SSE/WebSocket для обновлений в реальном времени.
- Дополнительные Rust-крейты в `rust/` реализуют консольную панель, Telegram-бота, агента для OpenWrt-роутеров, relay и sentinel.

## Ресурсы проекта

<p align="center">
  <a href="https://github.com/nyrvex-app/nyrvex"><img src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B9-nyrvex--app%2Fnyrvex-5fa37a?style=for-the-badge&amp;labelColor=211e1a&amp;logo=github&amp;logoColor=efe9dd" alt="Основной репозиторий"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/releases"><img src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%BB%D0%B8%D0%B7%D1%8B-latest-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Релизы"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/issues"><img src="https://img.shields.io/badge/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8-report-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Задачи"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Roadmap"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Changelog"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributing-read-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Contributing"></a>
</p>

Релизы, issue-трекер, roadmap, changelog, руководство для контрибьюторов,
политика безопасности и кодекс поведения поддерживаются в основном
репозитории.

## Технологический стек

<p align="center">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=flat-square&amp;logo=go&amp;logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Gin-HTTP-00ADD8?style=flat-square" alt="Gin">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=211e1a" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-6-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&amp;logo=vite&amp;logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/SQLite-database-003B57?style=flat-square&amp;logo=sqlite&amp;logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/PostgreSQL-supported-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Rust-companion_tools-B7410E?style=flat-square&amp;logo=rust&amp;logoColor=white" alt="Rust">
</p>

- **Backend:** Go 1.27, Gin, SQLite и PostgreSQL, транспорт SSE и WebSocket.
- **Frontend:** React 19, TypeScript 6, Vite 8, Tailwind CSS 4, TanStack Router, Query и Table, Radix UI.
- **Агенты и диагностика:** Go, Rust, Docker, SNMP, vnstat, iperf3, MTR, traceroute и LibreSpeed CLI.
- **Уведомления и интеграции:** Shoutrrr, ntfy, Web Push (VAPID), Telegram Bot API и Home Assistant REST.

## Лицензия и благодарности

Nyrvex распространяется под лицензией **GPL-2.0-or-later** и является форком
[Netronome](https://github.com/autobrr/netronome) от s0up и контрибьюторов
autobrr. Исходные уведомления об авторских правах сохраняются.

<p align="center">
  <sub>Monitor. Analyze. Alert. — для домашних лабораторий и небольших сетей.</sub>
</p>
