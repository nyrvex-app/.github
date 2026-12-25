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
  Self-hosted network performance and infrastructure monitoring in a single binary.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-GPL--2.0--or--later-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="License: GPL-2.0-or-later">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=211e1a" alt="React 19">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker ready">
  <img src="https://img.shields.io/badge/self--hosted-single%20binary-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Self-hosted single binary">
</p>

## Overview

Nyrvex is a self-hosted platform for monitoring network performance and
heterogeneous infrastructure from a single control plane. It combines active
network measurements — speed tests, continuous packet-loss and latency
monitoring, traceroute — with telemetry collected from distributed agents, SNMP
devices, Docker hosts, Proxmox nodes, OpenWrt routers and HTTP/TCP/DNS service
checks. Measurements are stored as history, presented in a web interface and
evaluated for incident conditions with configurable notifications.

The backend is a modular monolith written in Go with an embedded
React/TypeScript frontend. It is distributed as a single binary for Linux,
macOS, Windows and FreeBSD, or as a multi-architecture container image. SQLite
is used by default; PostgreSQL is supported for larger deployments. Real-time
updates are delivered over SSE and WebSocket, and no external message broker is
required.

Nyrvex is a fork of [Netronome](https://github.com/autobrr/netronome) by s0up
and the autobrr contributors, licensed under GPL-2.0-or-later. Original
copyright notices in source files are preserved.

## Project facts

<table>
  <tr>
    <td><strong>Deployment</strong></td>
    <td>Single binary with embedded web UI, multi-arch Docker image, or source build</td>
  </tr>
  <tr>
    <td><strong>Backend</strong></td>
    <td>Go 1.27 modular monolith, Gin HTTP API, SSE/WebSocket, SQLite or PostgreSQL</td>
  </tr>
  <tr>
    <td><strong>Frontend</strong></td>
    <td>React 19, TypeScript 6, Vite 8, Tailwind CSS 4, TanStack Router/Query/Table</td>
  </tr>
  <tr>
    <td><strong>Companion components</strong></td>
    <td>Go server agent, Rust console panel, Rust Telegram bot, Rust OpenWrt router agent</td>
  </tr>
  <tr>
    <td><strong>Security model</strong></td>
    <td>Local accounts and OIDC, TOTP 2FA, scoped API tokens, IP whitelist, audit log, optional edit lock</td>
  </tr>
  <tr>
    <td><strong>License</strong></td>
    <td>GPL-2.0-or-later</td>
  </tr>
</table>

## Capabilities

### Network performance and diagnostics

- Speed tests through Speedtest.net, iperf3 and LibreSpeed, with scheduled runs, real-time progress and stored history.
- Continuous ICMP packet-loss monitoring with MTR integration, per-hop statistics and RTT/jitter measurements (average, min/max, p95).
- Cross-platform traceroute with per-hop data and optional GeoIP (Country and ASN) enrichment.
- Scheduling with duration-based intervals or exact daily times, randomized jitter and configurable thresholds.

### Infrastructure and server monitoring

- Go agents report CPU, memory, disk usage, disk temperatures and SMART data, interface counters through vnstat, and host information.
- Tailscale integration in host or tsnet mode, including agent discovery on a tailnet and Docker Tailscale sidecar support.
- SNMP monitoring for switches and routers with per-vendor OID handling, interface traffic, port state and forwarding tables.
- Docker host monitoring with container discovery, resource statistics, logs, lifecycle actions and image update checks.
- Proxmox guest visibility, OpenWrt router monitoring with router profiles and a dedicated small-footprint agent, and HTTP/TCP/DNS service checks.
- Service status and uptime history, incident tracking, historical charts with selectable ranges, and baseline anomaly detection for latency and packet loss.

### Alerting and incidents

- Threshold notifications for speed tests, packet loss, latency, agent metrics (CPU, memory, disk, bandwidth, temperature), service health and device reachability.
- Sustained-window conditions, per-event problem rules, configurable severity and cooldowns to limit duplicate alerts.
- Incident timeline with open/resolved state, duration, MTTR and type/status filters.
- Notification channels: Shoutrrr integrations (Discord, Telegram, Slack, Teams, SMTP, Pushover, Pushbullet, Gotify, Matrix, ntfy, webhooks and more) plus browser Web Push.
- A separate Telegram bot for forum supergroups that receives signed events, displays structured messages and performs scoped actions through panel API tokens.

### Security and operations

- Local account registration and OIDC single sign-on; TOTP two-factor authentication.
- Login brute-force protection, rate limiting and login history; IP whitelist with explicit handling of trusted reverse proxies.
- Scoped API tokens enforced per action, with token attribution in the audit log.
- JSON-lines action audit log with rotation; optional edit lock requiring password re-entry for mutating requests; confirmation dialogs for destructive actions; pre-delete SQLite snapshots and daily backups.
- Configuration via TOML and `NYRVEX__` environment variables; CLI commands for configuration, users, passwords and API tokens; database migrations for SQLite and PostgreSQL.
- Demo mode (`--demo`) with a seeded fleet for evaluation without access to real infrastructure.

### Interfaces and integrations

- Responsive web interface with a dashboard widget board, animated network map, device cards with sparklines, historical charts and global search via command palette (Ctrl+K).
- Full-screen NOC/kiosk wallboard (`/hub`) with night mode and burn-in protection; installable PWA with browser push notifications.
- Light and dark themes, ambient wallpaper, flat/glass panel toggle and accent color selection.
- Rust console panel (`nyrvex-tui`) for dedicated wall displays: overview, server, cooling, network, services and traffic views with alarm takeover.
- Home Assistant integration: wall-display device controls and a `/api/ha/summary` JSON endpoint for REST sensors.
- Optional reverse-proxy request-log tailing for live request visualization, plus relay and sentinel utilities in the repository.

## Architecture

- `cmd/nyrvex` — single entrypoint for the server (`serve`), monitoring agent (`agent`), configuration generation and user/token management.
- Backend packages under `internal/` implement the HTTP API, SSE/WebSocket transport, scheduler, speed-test and packet-loss monitors, SNMP/Docker/Proxmox/router/service pollers, notifications, persistence and authentication.
- The frontend under `web/` is built with Vite and embedded into the Go binary; `web/dist` is compiled into the executable.
- Agents connect to the panel over authenticated WebSocket; browser clients use HTTP APIs and SSE/WebSocket for live updates.
- Companion Rust crates under `rust/` provide the console panel, Telegram bot, OpenWrt router agent, relay and sentinel tools.

## Project resources

<p align="center">
  <a href="https://github.com/nyrvex-app/nyrvex"><img src="https://img.shields.io/badge/Repository-nyrvex--app%2Fnyrvex-5fa37a?style=for-the-badge&amp;labelColor=211e1a&amp;logo=github&amp;logoColor=efe9dd" alt="Main repository"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/releases"><img src="https://img.shields.io/badge/Releases-latest-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Releases"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/issues"><img src="https://img.shields.io/badge/Issues-report-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Issues"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Roadmap"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Changelog"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributing-read-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Contributing"></a>
</p>

Releases, issue tracking, the roadmap, changelog, contribution guide, security
policy and code of conduct are maintained in the main repository.

## Technology stack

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

- **Backend:** Go 1.27, Gin, SQLite and PostgreSQL, SSE and WebSocket transport.
- **Frontend:** React 19, TypeScript 6, Vite 8, Tailwind CSS 4, TanStack Router, Query and Table, Radix UI.
- **Agents and diagnostics:** Go, Rust, Docker, SNMP, vnstat, iperf3, MTR, traceroute and LibreSpeed CLI.
- **Notifications and integrations:** Shoutrrr, ntfy, Web Push (VAPID), Telegram Bot API and Home Assistant REST.

## License and credits

Nyrvex is distributed under the **GPL-2.0-or-later** license and is a fork of
[Netronome](https://github.com/autobrr/netronome) by s0up and the autobrr
contributors. Original copyright notices are preserved.

<p align="center">
  <sub>Monitor. Analyze. Alert. — built for homelabs and small networks.</sub>
</p>
