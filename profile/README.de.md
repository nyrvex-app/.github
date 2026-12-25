<p align="center">
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.md"><img src="https://img.shields.io/badge/English-2f2a24?style=for-the-badge" alt="English"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-2f2a24?style=for-the-badge" alt="Русский"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.de.md"><img src="https://img.shields.io/badge/Deutsch-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Deutsch"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.es.md"><img src="https://img.shields.io/badge/Espa%C3%B1ol-2f2a24?style=for-the-badge" alt="Español"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/nyrvex-app/.github/main/profile/assets/banner.svg" alt="Nyrvex — Monitor. Analyze. Alert." width="100%">
</p>

<p align="center">
  <strong>Monitor. Analyze. Alert.</strong><br>
  Ein selbst gehostetes Netzwerk-Monitoring-Panel — verpackt in einer einzigen Binary.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lizenz-GPL--2.0--or--later-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Lizenz: GPL-2.0-or-later">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=211e1a" alt="React 19">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker ready">
  <img src="https://img.shields.io/badge/self--hosted-eine%20Binary-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Self-hosted, eine Binary">
</p>

## Was ist Nyrvex?

Nyrvex ist ein Open-Source-Monitoring-Panel für Heimnetzwerke und kleine
Infrastrukturen. Es vereint Geschwindigkeitstests, kontinuierliche Überwachung
von Paketverlust, Latenz und Jitter, verteilte Agenten, SNMP-Switches und
-Router, Docker-Hosts, Service-Prüfungen, Alarmierung und eine moderne
Weboberfläche in einer Anwendung.

Nyrvex ist in Go geschrieben und enthält ein eingebettetes React-Frontend. Es
wird als einzelne Binary (oder Multi-Arch-Container-Image) ausgeliefert und ist
leicht genug für einen Raspberry Pi, einen Mini-PC oder einen Heimserver. SQLite
funktioniert sofort; für größere Installationen wird PostgreSQL unterstützt.

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Netzwerkleistung</h3>
      Geschwindigkeitstests bei mehreren Anbietern, iperf3, kontinuierliche
      Messung von Paketverlust, Latenz und Jitter, Traceroute und DNS-Prüfungen.
    </td>
    <td width="50%" valign="top">
      <h3>🖥️ Vollständiger Überblick</h3>
      Verteilte Agenten, SNMP-Switches und -Router, Docker-Hosts, Proxmox,
      OpenWrt-Router, Service- und Uptime-Prüfungen.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔔 Warnungen &amp; Vorfälle</h3>
      Vorfall-Zeitachse, Schwellenwerte mit Dauer, Problemregeln pro Ereignis
      und Benachrichtigungen per Telegram, ntfy, Webhooks oder Web-Push.
    </td>
    <td width="50%" valign="top">
      <h3>🗺️ Lebendige Netzwerkkarte</h3>
      Animierte Topologie, statusfarbige Gerätekarten, Sparklines, frei
      anordenbare Dashboard-Widgets und ein Vollbild-NOC-Modus.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 Self-Hosting zuerst</h3>
      Eine Go-Binary mit eingebetteter UI, SQLite oder PostgreSQL, TOTP-Zwei-
      Faktor-Authentifizierung, API-Tokens mit Scopes, Audit-Log und Backups.
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Viele Ansichten</h3>
      Responsive Web-UI, Kiosk-Wandtafel, Rust-Konsolenpanel, Telegram-Bot und
      Home-Assistant-Integration.
    </td>
  </tr>
</table>

## Projekt erkunden

<p align="center">
  <a href="https://github.com/nyrvex-app/nyrvex"><img src="https://img.shields.io/badge/Repository-nyrvex--app%2Fnyrvex-5fa37a?style=for-the-badge&amp;labelColor=211e1a&amp;logo=github&amp;logoColor=efe9dd" alt="Hauptrepository"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/releases"><img src="https://img.shields.io/badge/Releases-latest-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Releases"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/issues"><img src="https://img.shields.io/badge/Issues-report-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Issues"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Roadmap"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Changelog"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributing-read-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Contributing"></a>
</p>

## Technologie-Stack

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

## Lizenz &amp; Danksagung

Nyrvex wird unter der **GPL-2.0-or-later**-Lizenz veröffentlicht und ist ein
Fork von [Netronome](https://github.com/autobrr/netronome) von s0up und den
autobrr-Mitwirkenden. Die ursprünglichen Urheberrechtshinweise bleiben erhalten.

<p align="center">
  <sub>Monitor. Analyze. Alert. — für Homelabs und kleine Netzwerke.</sub>
</p>
