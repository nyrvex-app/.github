<p align="center">
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.md"><img src="https://img.shields.io/badge/English-2f2a24?style=for-the-badge" alt="English"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-2f2a24?style=for-the-badge" alt="Русский"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.de.md"><img src="https://img.shields.io/badge/Deutsch-2f2a24?style=for-the-badge" alt="Deutsch"></a>
  <a href="https://github.com/nyrvex-app/.github/blob/main/profile/README.es.md"><img src="https://img.shields.io/badge/Espa%C3%B1ol-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Español"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/nyrvex-app/.github/main/profile/assets/banner.svg" alt="Nyrvex — Monitor. Analyze. Alert." width="100%">
</p>

<p align="center">
  <strong>Monitor. Analyze. Alert.</strong><br>
  Monitorización de rendimiento de red e infraestructura autoalojada en un único binario.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/licencia-GPL--2.0--or--later-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Licencia: GPL-2.0-or-later">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=211e1a" alt="React 19">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker ready">
  <img src="https://img.shields.io/badge/self--hosted-un%20binario-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Self-hosted, un binario">
</p>

## Descripción general

Nyrvex es una plataforma autoalojada para monitorizar el rendimiento de la red
y infraestructura heterogénea desde un único plano de control. Combina
mediciones activas de red — pruebas de velocidad, monitorización continua de
pérdida de paquetes y latencia, traceroute — con telemetría de agentes
distribuidos, dispositivos SNMP, hosts Docker, nodos Proxmox, routers OpenWrt y
comprobaciones de servicios HTTP/TCP/DNS. Las mediciones se almacenan en un
histórico, se presentan en una interfaz web y se evalúan para detectar
incidentes con notificaciones configurables.

El backend es un monolito modular escrito en Go con un frontend
React/TypeScript integrado. Se distribuye como un único binario para Linux,
macOS, Windows y FreeBSD, o como imagen de contenedor multiarquitectura. SQLite
se utiliza por defecto; PostgreSQL es compatible con instalaciones más grandes.
Las actualizaciones en tiempo real se envían mediante SSE y WebSocket, sin
necesidad de un broker de mensajes externo.

Nyrvex es un fork de [Netronome](https://github.com/autobrr/netronome) de s0up y
los colaboradores de autobrr, distribuido bajo la licencia GPL-2.0-or-later. Se
conservan los avisos de copyright originales de los archivos fuente.

## Datos del proyecto

<table>
  <tr>
    <td><strong>Despliegue</strong></td>
    <td>Un único binario con interfaz web integrada, imagen Docker multiarquitectura o compilación desde fuentes</td>
  </tr>
  <tr>
    <td><strong>Backend</strong></td>
    <td>Monolito modular en Go 1.27, API HTTP con Gin, SSE/WebSocket, SQLite o PostgreSQL</td>
  </tr>
  <tr>
    <td><strong>Frontend</strong></td>
    <td>React 19, TypeScript 6, Vite 8, Tailwind CSS 4, TanStack Router/Query/Table</td>
  </tr>
  <tr>
    <td><strong>Componentes auxiliares</strong></td>
    <td>Agente de servidor en Go, panel de consola en Rust, bot de Telegram en Rust, agente de router OpenWrt en Rust</td>
  </tr>
  <tr>
    <td><strong>Modelo de seguridad</strong></td>
    <td>Cuentas locales y OIDC, 2FA con TOTP, tokens de API con scopes, whitelist de IP, registro de auditoría, bloqueo de edición opcional</td>
  </tr>
  <tr>
    <td><strong>Licencia</strong></td>
    <td>GPL-2.0-or-later</td>
  </tr>
</table>

## Capacidades

### Rendimiento de red y diagnóstico

- Pruebas de velocidad mediante Speedtest.net, iperf3 y LibreSpeed, con ejecuciones programadas, progreso en tiempo real e historial almacenado.
- Monitorización continua de pérdida de paquetes ICMP con integración de MTR, estadísticas por salto y mediciones de RTT/jitter (media, mín/máx, p95).
- Traceroute multiplataforma con datos por salto y enriquecimiento opcional con GeoIP (Country y ASN).
- Programación con intervalos basados en duración o horas exactas, jitter aleatorio y umbrales configurables.

### Monitorización de infraestructura y servidores

- Los agentes Go informan de CPU, memoria, uso de disco, temperaturas de discos y datos SMART, contadores de interfaces mediante vnstat e información del host.
- Integración con Tailscale en modo host o tsnet, incluido el descubrimiento de agentes en el tailnet y soporte para sidecar de Tailscale en Docker.
- Monitorización SNMP de switches y routers con tratamiento de OID por fabricante, tráfico por interfaz, estado de puertos y tablas de reenvío.
- Monitorización de hosts Docker con descubrimiento de contenedores, estadísticas de recursos, logs, acciones de ciclo de vida y comprobación de actualizaciones de imágenes.
- Visibilidad de invitados Proxmox, monitorización de routers OpenWrt con perfiles de router y un agente compacto dedicado, y comprobaciones de servicios HTTP/TCP/DNS.
- Historial de estado y uptime de servicios, seguimiento de incidentes, gráficos históricos con rangos seleccionables y detección de anomalías de línea base para latencia y pérdida de paquetes.

### Alertas e incidentes

- Notificaciones por umbral para pruebas de velocidad, pérdida de paquetes, latencia, métricas de agentes (CPU, memoria, disco, ancho de banda, temperatura), estado de servicios y disponibilidad de dispositivos.
- Condiciones con ventana sostenida, reglas de problemas por evento, severidad configurable y cooldowns para limitar alertas duplicadas.
- Cronología de incidentes con estado abierto/resuelto, duración, MTTR y filtros por tipo y estado.
- Canales de notificación: integraciones de Shoutrrr (Discord, Telegram, Slack, Teams, SMTP, Pushover, Pushbullet, Gotify, Matrix, ntfy, webhooks y más) además de Web Push en el navegador.
- Un bot de Telegram independiente para supergrupos de foro que recibe eventos firmados, muestra mensajes estructurados y ejecuta acciones con permisos limitados mediante tokens de API del panel.

### Seguridad y operación

- Registro de cuentas locales y OIDC single sign-on; autenticación en dos pasos TOTP.
- Protección contra fuerza bruta en el inicio de sesión, rate limiting e historial de accesos; whitelist de IP con tratamiento explícito de reverse proxies de confianza.
- Tokens de API con scopes aplicados por acción, con atribución del token en el registro de auditoría.
- Registro de auditoría de acciones en JSON Lines con rotación; bloqueo de edición opcional que exige reintroducir la contraseña para peticiones de modificación; diálogos de confirmación para acciones destructivas; instantáneas SQLite antes de eliminar y copias diarias.
- Configuración mediante TOML y variables de entorno `NYRVEX__`; comandos CLI para configuración, usuarios, contraseñas y tokens de API; migraciones de base de datos para SQLite y PostgreSQL.
- Modo demo (`--demo`) con un parque simulado precargado para evaluar el producto sin acceso a infraestructura real.

### Interfaces e integraciones

- Interfaz web adaptable con tablero de widgets, mapa de red animado, tarjetas de dispositivos con sparklines, gráficos históricos y búsqueda global mediante paleta de comandos (Ctrl+K).
- Panel NOC/kiosco a pantalla completa (`/hub`) con modo nocturno y protección contra burn-in; PWA instalable con notificaciones push del navegador.
- Temas claro y oscuro, fondo ambiental, alternancia de paneles planos/vidrio y selección de color de acento.
- Panel de consola en Rust (`nyrvex-tui`) para pantallas dedicadas: vistas de overview, server, cooling, network, services y traffic con toma de control en caso de alarma.
- Integración con Home Assistant: control de dispositivos en la pantalla de pared y endpoint JSON `/api/ha/summary` para sensores REST.
- Lectura opcional de logs de acceso del reverse proxy para visualizar peticiones en vivo, además de utilidades relay y sentinel en el repositorio.

## Arquitectura

- `cmd/nyrvex` — punto de entrada único para el servidor (`serve`), el agente de monitorización (`agent`), la generación de configuración y la gestión de usuarios/tokens.
- Los paquetes backend en `internal/` implementan la API HTTP, el transporte SSE/WebSocket, el planificador, los monitores de velocidad y pérdida de paquetes, los pollers de SNMP/Docker/Proxmox/router/servicios, las notificaciones, la persistencia y la autenticación.
- El frontend en `web/` se compila con Vite y se integra en el binario Go; `web/dist` se compila dentro del ejecutable.
- Los agentes se conectan al panel mediante WebSocket autenticado; los clientes de navegador usan las API HTTP y SSE/WebSocket para actualizaciones en vivo.
- Los crates auxiliares de Rust en `rust/` implementan el panel de consola, el bot de Telegram, el agente de routers OpenWrt, relay y sentinel.

## Recursos del proyecto

<p align="center">
  <a href="https://github.com/nyrvex-app/nyrvex"><img src="https://img.shields.io/badge/Repositorio-nyrvex--app%2Fnyrvex-5fa37a?style=for-the-badge&amp;labelColor=211e1a&amp;logo=github&amp;logoColor=efe9dd" alt="Repositorio principal"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/releases"><img src="https://img.shields.io/badge/Releases-latest-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Releases"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/issues"><img src="https://img.shields.io/badge/Issues-report-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Issues"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Roadmap"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Changelog"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributing-read-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Contributing"></a>
</p>

Las releases, el seguimiento de issues, la hoja de ruta, el changelog, la guía
de contribución, la política de seguridad y el código de conducta se mantienen
en el repositorio principal.

## Stack tecnológico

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

- **Backend:** Go 1.27, Gin, SQLite y PostgreSQL, transporte SSE y WebSocket.
- **Frontend:** React 19, TypeScript 6, Vite 8, Tailwind CSS 4, TanStack Router, Query y Table, Radix UI.
- **Agentes y diagnóstico:** Go, Rust, Docker, SNMP, vnstat, iperf3, MTR, traceroute y LibreSpeed CLI.
- **Notificaciones e integraciones:** Shoutrrr, ntfy, Web Push (VAPID), Telegram Bot API y Home Assistant REST.

## Licencia y créditos

Nyrvex se distribuye bajo la licencia **GPL-2.0-or-later** y es un fork de
[Netronome](https://github.com/autobrr/netronome) de s0up y los colaboradores
de autobrr. Se conservan los avisos de copyright originales.

<p align="center">
  <sub>Monitor. Analyze. Alert. — para homelabs y redes pequeñas.</sub>
</p>
