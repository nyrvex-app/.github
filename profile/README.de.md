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
  Selbst gehostetes Monitoring für Netzwerkleistung und Infrastruktur in einer einzigen Binary.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lizenz-GPL--2.0--or--later-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Lizenz: GPL-2.0-or-later">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=211e1a" alt="React 19">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker ready">
  <img src="https://img.shields.io/badge/self--hosted-eine%20Binary-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Self-hosted, eine Binary">
</p>

## Überblick

Nyrvex ist eine selbst gehostete Plattform zur Überwachung von Netzwerkleistung
und heterogener Infrastruktur über eine zentrale Verwaltungsebene. Sie
kombiniert aktive Netzwerkmessungen — Geschwindigkeitstests, kontinuierliche
Überwachung von Paketverlust und Latenz, Traceroute — mit Telemetrie
verteilter Agenten, SNMP-Geräten, Docker-Hosts, Proxmox-Knoten,
OpenWrt-Routern und HTTP/TCP/DNS-Serviceprüfungen. Messwerte werden historisch
gespeichert, in einer Weboberfläche dargestellt und mit konfigurierbaren
Benachrichtigungen auf Incident-Bedingungen ausgewertet.

Das Backend ist ein modularer Monolith in Go mit eingebettetem
React/TypeScript-Frontend. Es wird als einzelne Binary für Linux, macOS, Windows
und FreeBSD oder als Multi-Arch-Container-Image verteilt. Standardmäßig wird
SQLite verwendet; für größere Installationen wird PostgreSQL unterstützt.
Echtzeit-Updates werden über SSE und WebSocket übertragen; ein externer
Message-Broker ist nicht erforderlich.

Nyrvex ist ein Fork von [Netronome](https://github.com/autobrr/netronome) von
s0up und den autobrr-Mitwirkenden und steht unter der Lizenz GPL-2.0-or-later.
Die ursprünglichen Urheberrechtshinweise in den Quelldateien bleiben erhalten.

## Projektübersicht

<table>
  <tr>
    <td><strong>Bereitstellung</strong></td>
    <td>Einzelne Binary mit eingebetteter Web-UI, Multi-Arch-Docker-Image oder Quellcode-Build</td>
  </tr>
  <tr>
    <td><strong>Backend</strong></td>
    <td>Modularer Monolith in Go 1.27, Gin-HTTP-API, SSE/WebSocket, SQLite oder PostgreSQL</td>
  </tr>
  <tr>
    <td><strong>Frontend</strong></td>
    <td>React 19, TypeScript 6, Vite 8, Tailwind CSS 4, TanStack Router/Query/Table</td>
  </tr>
  <tr>
    <td><strong>Begleitkomponenten</strong></td>
    <td>Go-Server-Agent, Rust-Konsolenpanel, Rust-Telegram-Bot, Rust-Agent für OpenWrt-Router</td>
  </tr>
  <tr>
    <td><strong>Sicherheitsmodell</strong></td>
    <td>Lokale Konten und OIDC, TOTP-2FA, API-Tokens mit Scopes, IP-Whitelist, Audit-Log, optionale Bearbeitungssperre</td>
  </tr>
  <tr>
    <td><strong>Lizenz</strong></td>
    <td>GPL-2.0-or-later</td>
  </tr>
</table>

## Funktionen

### Netzwerkleistung und Diagnose

- Geschwindigkeitstests über Speedtest.net, iperf3 und LibreSpeed mit geplanten Läufen, Echtzeit-Fortschritt und gespeicherter Historie.
- Kontinuierliche ICMP-Paketverlustmessung mit MTR-Integration, Statistik pro Hop und RTT/Jitter-Messungen (Durchschnitt, Min/Max, p95).
- Plattformübergreifendes Traceroute mit Daten pro Hop und optionaler GeoIP-Anreicherung (Country und ASN).
- Planung mit dauerbasierten Intervallen oder exakten Tageszeiten, zufälligem Jitter und konfigurierbaren Schwellenwerten.

### Infrastruktur- und Serverüberwachung

- Go-Agenten melden CPU, Speicher, Plattenbelegung, Platten- und SMART-Temperaturen, Schnittstellenzähler über vnstat sowie Host-Informationen.
- Tailscale-Integration im Host- oder tsnet-Modus, einschließlich Agent-Erkennung im Tailnet und Unterstützung für Docker-Tailscale-Sidecars.
- SNMP-Überwachung von Switches und Routern mit herstellerspezifischer OID-Behandlung, Schnittstellentraffic, Portstatus und Weiterleitungstabellen.
- Überwachung von Docker-Hosts mit Container-Erkennung, Ressourcenstatistiken, Logs, Lebenszyklus-Aktionen und Prüfung auf Image-Updates.
- Sichtbarkeit von Proxmox-Gästen, Überwachung von OpenWrt-Routern mit Routerprofilen und einem eigenen kompakten Agenten sowie HTTP/TCP/DNS-Serviceprüfungen.
- Service-Status- und Uptime-Historie, Incident-Erfassung, historische Diagramme mit auswählbaren Zeiträumen und Baseline-Anomalieerkennung für Latenz und Paketverlust.

### Alarmierung und Vorfälle

- Schwellwertbenachrichtigungen für Geschwindigkeitstests, Paketverlust, Latenz, Agent-Metriken (CPU, Speicher, Platte, Bandbreite, Temperatur), Service-Zustand und Geräte-Erreichbarkeit.
- Bedingungen mit Dauerfenster, Problemregeln pro Ereignis, konfigurierbare Schweregrade und Cooldowns gegen doppelte Alarme.
- Incident-Zeitachse mit offen/behoben-Status, Dauer, MTTR und Filtern nach Typ und Status.
- Benachrichtigungskanäle: Shoutrrr-Integrationen (Discord, Telegram, Slack, Teams, SMTP, Pushover, Pushbullet, Gotify, Matrix, ntfy, Webhooks und weitere) sowie Browser-Web-Push.
- Ein separater Telegram-Bot für Forum-Supergruppen, der signierte Ereignisse empfängt, strukturierte Nachrichten darstellt und eingeschränkte Aktionen über API-Tokens der Oberfläche ausführt.

### Sicherheit und Betrieb

- Lokale Kontoregistrierung und OIDC-Single-Sign-on; TOTP-Zwei-Faktor-Authentifizierung.
- Schutz vor Login-Brute-Force, Rate Limiting und Login-Historie; IP-Whitelist mit expliziter Behandlung vertrauenswürdiger Reverse-Proxies.
- API-Tokens mit Scopes, die pro Aktion geprüft werden, samt Token-Zuordnung im Audit-Log.
- Aktions-Audit-Log im JSON-Lines-Format mit Rotation; optionale Bearbeitungssperre mit erneuter Passworteingabe für verändernde Anfragen; Bestätigungsdialoge für destruktive Aktionen; SQLite-Snapshots vor Löschvorgängen und tägliche Backups.
- Konfiguration über TOML und `NYRVEX__`-Umgebungsvariablen; CLI-Befehle für Konfiguration, Benutzer, Passwörter und API-Tokens; Datenbankmigrationen für SQLite und PostgreSQL.
- Demo-Modus (`--demo`) mit vorbefülltem Testbestand zur Evaluierung ohne Zugriff auf reale Infrastruktur.

### Oberflächen und Integrationen

- Responsive Weboberfläche mit Dashboard-Widget-Board, animierter Netzwerkkarte, Gerätekarten mit Sparklines, historischen Diagrammen und globaler Suche über die Befehlspalette (Ctrl+K).
- Vollbild-NOC-/Kiosk-Wandtafel (`/hub`) mit Nachtmodus und Einbrennschutz; installierbare PWA mit Browser-Push-Benachrichtigungen.
- Helles und dunkles Design, Hintergrundbild, Umschaltung zwischen flachen und glasartigen Panels sowie Auswahl der Akzentfarbe.
- Rust-Konsolenpanel (`nyrvex-tui`) für dedizierte Wanddisplays: Overview, Server, Cooling, Network, Services und Traffic mit Alarm-Übernahme.
- Home-Assistant-Integration: Gerätesteuerung auf der Wandtafel und JSON-Endpunkt `/api/ha/summary` für REST-Sensoren.
- Optionale Auswertung von Reverse-Proxy-Zugriffslogs für die Live-Anzeige von Anfragen sowie Relay- und Sentinel-Werkzeuge im Repository.

## Architektur

- `cmd/nyrvex` — zentraler Einstiegspunkt für Server (`serve`), Monitoring-Agent (`agent`), Konfigurationserzeugung und Benutzer-/Token-Verwaltung.
- Backend-Pakete unter `internal/` implementieren HTTP-API, SSE/WebSocket-Transport, Scheduler, Speedtest- und Paketverlust-Monitore, SNMP-/Docker-/Proxmox-/Router-/Service-Poller, Benachrichtigungen, Persistenz und Authentifizierung.
- Das Frontend unter `web/` wird mit Vite gebaut und in die Go-Binary eingebettet; `web/dist` wird in die ausführbare Datei kompiliert.
- Agenten verbinden sich über authentifiziertes WebSocket mit der Oberfläche; Browser-Clients nutzen HTTP-APIs und SSE/WebSocket für Live-Updates.
- Begleitende Rust-Crates unter `rust/` implementieren Konsolenpanel, Telegram-Bot, OpenWrt-Router-Agent sowie Relay- und Sentinel-Werkzeuge.

## Projektressourcen

<p align="center">
  <a href="https://github.com/nyrvex-app/nyrvex"><img src="https://img.shields.io/badge/Repository-nyrvex--app%2Fnyrvex-5fa37a?style=for-the-badge&amp;labelColor=211e1a&amp;logo=github&amp;logoColor=efe9dd" alt="Hauptrepository"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/releases"><img src="https://img.shields.io/badge/Releases-latest-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Releases"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/issues"><img src="https://img.shields.io/badge/Issues-report-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Issues"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Roadmap"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Changelog"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributing-read-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Contributing"></a>
</p>

Releases, Issue-Tracking, Roadmap, Changelog, Beitragsleitfaden,
Sicherheitsrichtlinie und Verhaltenskodex werden im Hauptrepository gepflegt.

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
  <img src="https://img.shields.io/badge/Rust-companion_tools-B7410E?style=flat-square&amp;logo=rust&amp;logoColor=white" alt="Rust">
</p>

- **Backend:** Go 1.27, Gin, SQLite und PostgreSQL, SSE- und WebSocket-Transport.
- **Frontend:** React 19, TypeScript 6, Vite 8, Tailwind CSS 4, TanStack Router, Query und Table, Radix UI.
- **Agenten und Diagnose:** Go, Rust, Docker, SNMP, vnstat, iperf3, MTR, Traceroute und LibreSpeed CLI.
- **Benachrichtigungen und Integrationen:** Shoutrrr, ntfy, Web Push (VAPID), Telegram Bot API und Home Assistant REST.

## Lizenz und Danksagung

Nyrvex wird unter der **GPL-2.0-or-later**-Lizenz veröffentlicht und ist ein
Fork von [Netronome](https://github.com/autobrr/netronome) von s0up und den
autobrr-Mitwirkenden. Die ursprünglichen Urheberrechtshinweise bleiben erhalten.

<p align="center">
  <sub>Monitor. Analyze. Alert. — für Homelabs und kleine Netzwerke.</sub>
</p>
