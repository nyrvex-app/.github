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
  Панель мониторинга сети для self-hosting — в одном бинарнике.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F-GPL--2.0--or--later-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Лицензия: GPL-2.0-or-later">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=211e1a" alt="React 19">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker ready">
  <img src="https://img.shields.io/badge/self--hosted-%D0%BE%D0%B4%D0%B8%D0%BD%20%D0%B1%D0%B8%D0%BD%D0%B0%D1%80%D0%BD%D0%B8%D0%BA-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Self-hosted, один бинарник">
</p>

## Что такое Nyrvex?

Nyrvex — открытая панель мониторинга для домашних сетей и небольшой
инфраструктуры. Она объединяет тесты скорости, непрерывный мониторинг потерь
пакетов и задержек, распределённых агентов, SNMP-коммутаторы и роутеры,
Docker-хосты, проверки сервисов, оповещения и современный веб-интерфейс в одном
приложении.

Nyrvex написан на Go со встроенным React-фронтендом и поставляется как единый
бинарник (или multi-arch Docker-образ). Он достаточно лёгкий для Raspberry Pi,
мини-ПК или домашнего сервера. SQLite работает из коробки; для крупных
инсталляций поддерживается PostgreSQL.

## Возможности

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Сетевая производительность</h3>
      Тесты скорости у разных провайдеров, iperf3, непрерывный мониторинг потерь
      пакетов, задержки и джиттера, traceroute и DNS-проверки.
    </td>
    <td width="50%" valign="top">
      <h3>🖥️ Полная видимость парка</h3>
      Распределённые агенты, SNMP-коммутаторы и роутеры, Docker-хосты, Proxmox,
      OpenWrt-роутеры, проверки доступности сервисов и uptime.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔔 Оповещения и инциденты</h3>
      Таймлайн инцидентов, пороги с выдержкой по времени, правила проблем по
      событиям и уведомления в Telegram, ntfy, вебхуки или веб-пуши.
    </td>
    <td width="50%" valign="top">
      <h3>🗺️ Живая карта сети</h3>
      Анимированная топология, карточки устройств со статусами, спарклайны,
      перетаскиваемые виджеты дашборда и полноэкранный NOC-режим.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 Self-hosting прежде всего</h3>
      Один Go-бинарник со встроенным интерфейсом, SQLite или PostgreSQL,
      двухфакторная аутентификация TOTP, API-токены со scopes, журнал аудита и
      резервные копии.
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Несколько способов наблюдать</h3>
      Адаптивный веб-интерфейс, киоск/NOC-стенд, консольная панель на Rust,
      Telegram-бот и интеграция с Home Assistant.
    </td>
  </tr>
</table>

## Изучайте проект

<p align="center">
  <a href="https://github.com/nyrvex-app/nyrvex"><img src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B9-nyrvex--app%2Fnyrvex-5fa37a?style=for-the-badge&amp;labelColor=211e1a&amp;logo=github&amp;logoColor=efe9dd" alt="Основной репозиторий"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/releases"><img src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%BB%D0%B8%D0%B7%D1%8B-latest-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Релизы"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/issues"><img src="https://img.shields.io/badge/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8-report-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Задачи"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Roadmap"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Changelog"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributing-read-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Contributing"></a>
</p>

## Технологии

<p align="center">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=flat-square&amp;logo=go&amp;logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Gin-HTTP-00ADD8?style=flat-square" alt="Gin">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=211e1a" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-6-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&amp;logo=vite&amp;logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/SQLite-database-003B57?style=flat-square&amp;logo=sqlite&amp;logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/PostgreSQL-supported-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Rust-console_%26_bot-B7410E?style=flat-square&amp;logo=rust&amp;logoColor=white" alt="Rust">
</p>

## Лицензия и благодарности

Nyrvex распространяется под лицензией **GPL-2.0-or-later** и является форком
[Netronome](https://github.com/autobrr/netronome) от s0up и контрибьюторов
autobrr. Исходные уведомления об авторских правах сохраняются.

<p align="center">
  <sub>Monitor. Analyze. Alert. — для домашних лабораторий и небольших сетей.</sub>
</p>
