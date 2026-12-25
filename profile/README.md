<p align="center">
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.md"><img src="https://img.shields.io/badge/English-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="English"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-2f2a24?style=for-the-badge" alt="Русский"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.de.md"><img src="https://img.shields.io/badge/Deutsch-2f2a24?style=for-the-badge" alt="Deutsch"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.es.md"><img src="https://img.shields.io/badge/Espa%C3%B1ol-2f2a24?style=for-the-badge" alt="Español"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/nyrvex-app/.github/main/profile/assets/banner.svg" alt="Nyrvex — Monitor. Analyze. Alert." width="100%">
</p>

<p align="center">
  <strong>Monitor. Analyze. Alert.</strong><br>
  A self-hosted network performance monitoring panel — packaged as a single binary.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-GPL--2.0--or--later-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="License: GPL-2.0-or-later">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=211e1a" alt="React 19">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker ready">
  <img src="https://img.shields.io/badge/self--hosted-single%20binary-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Self-hosted single binary">
</p>

## What is Nyrvex?

Nyrvex is an open-source monitoring panel for home networks and small
infrastructure. It brings speed tests, continuous packet loss and latency
monitoring, distributed agents, SNMP switches and routers, Docker hosts,
service checks, alerting and a modern web interface together in one
application.

Built in Go with an embedded React frontend, Nyrvex ships as a single binary
(or a multi-arch container image) and stays light enough for a Raspberry Pi,
a mini-PC or a home server. SQLite works out of the box; PostgreSQL is
supported for larger setups.

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Network performance</h3>
      Speed tests across multiple providers, iperf3, continuous packet loss,
      latency and jitter monitoring, traceroute and DNS checks.
    </td>
    <td width="50%" valign="top">
      <h3>🖥️ Full fleet visibility</h3>
      Distributed agents, SNMP switches and routers, Docker hosts, Proxmox,
      OpenWrt routers, service availability and uptime checks.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔔 Alerts &amp; incidents</h3>
      Incident timeline, sustained-window thresholds, per-event problem rules,
      and notifications through Telegram, ntfy, webhooks or web push.
    </td>
    <td width="50%" valign="top">
      <h3>🗺️ A living network map</h3>
      Animated topology, status-coloured device cards, sparklines,
      drag-and-resize dashboard widgets and a full-screen NOC mode.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 Self-hosting first</h3>
      One Go binary with the UI embedded, SQLite or PostgreSQL, TOTP two-factor
      authentication, scoped API tokens, an audit log and backups.
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Many ways to watch</h3>
      Responsive web UI, kiosk wallboard, a Rust console panel, a Telegram bot
      and a Home Assistant integration.
    </td>
  </tr>
</table>

## Explore the project

<p align="center">
  <a href="https://github.com/nyrvex-app/nyrvex"><img src="https://img.shields.io/badge/Repository-nyrvex--app%2Fnyrvex-5fa37a?style=for-the-badge&amp;labelColor=211e1a&amp;logo=github&amp;logoColor=efe9dd" alt="Main repository"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/releases"><img src="https://img.shields.io/badge/Releases-latest-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Releases"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/issues"><img src="https://img.shields.io/badge/Issues-report-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Issues"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Roadmap"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Changelog"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributing-read-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Contributing"></a>
</p>

## Tech stack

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

## License &amp; credits

Nyrvex is distributed under the **GPL-2.0-or-later** license and is a fork of
[Netronome](https://github.com/autobrr/netronome) by s0up and the autobrr
contributors. Original copyright notices are preserved.

<p align="center">
  <sub>Monitor. Analyze. Alert. — built for homelabs and small networks.</sub>
</p>
