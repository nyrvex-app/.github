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
  Un panel de monitorización de red autoalojado — empaquetado en un único binario.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/licencia-GPL--2.0--or--later-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Licencia: GPL-2.0-or-later">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=211e1a" alt="React 19">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker ready">
  <img src="https://img.shields.io/badge/self--hosted-un%20binario-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Self-hosted, un binario">
</p>

## ¿Qué es Nyrvex?

Nyrvex es un panel de monitorización de código abierto para redes domésticas e
infraestructuras pequeñas. Reúne pruebas de velocidad, monitorización continua
de pérdida de paquetes, latencia y jitter, agentes distribuidos, switches y
routers SNMP, hosts Docker, comprobaciones de servicios, alertas y una interfaz
web moderna en una sola aplicación.

Nyrvex está escrito en Go con un frontend React integrado y se distribuye como
un único binario (o una imagen de contenedor multiarquitectura). Es lo bastante
ligero para una Raspberry Pi, un mini-PC o un servidor doméstico. SQLite
funciona desde el primer momento; PostgreSQL es compatible con instalaciones
más grandes.

## Características

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Rendimiento de red</h3>
      Pruebas de velocidad con varios proveedores, iperf3, monitorización
      continua de pérdida de paquetes, latencia y jitter, traceroute y
      comprobaciones DNS.
    </td>
    <td width="50%" valign="top">
      <h3>🖥️ Visibilidad completa</h3>
      Agentes distribuidos, switches y routers SNMP, hosts Docker, Proxmox,
      routers OpenWrt, comprobaciones de servicios y uptime.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔔 Alertas e incidentes</h3>
      Cronología de incidentes, umbrales sostenidos en el tiempo, reglas de
      problemas por evento y notificaciones por Telegram, ntfy, webhooks o web
      push.
    </td>
    <td width="50%" valign="top">
      <h3>🗺️ Mapa de red vivo</h3>
      Topología animada, tarjetas de dispositivos con estado, sparklines,
      widgets del panel arrastrables y modo NOC a pantalla completa.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 Self-hosting ante todo</h3>
      Un único binario Go con la interfaz integrada, SQLite o PostgreSQL,
      autenticación en dos pasos TOTP, tokens de API con scopes, registro de
      auditoría y copias de seguridad.
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Muchas formas de mirar</h3>
      Interfaz web adaptable, modo kiosco/NOC, panel de consola en Rust, bot de
      Telegram e integración con Home Assistant.
    </td>
  </tr>
</table>

## Explora el proyecto

<p align="center">
  <a href="https://github.com/nyrvex-app/nyrvex"><img src="https://img.shields.io/badge/Repositorio-nyrvex--app%2Fnyrvex-5fa37a?style=for-the-badge&amp;labelColor=211e1a&amp;logo=github&amp;logoColor=efe9dd" alt="Repositorio principal"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/releases"><img src="https://img.shields.io/badge/Releases-latest-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Releases"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/issues"><img src="https://img.shields.io/badge/Issues-report-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Issues"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Roadmap"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-view-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Changelog"></a>
  <a href="https://github.com/nyrvex-app/nyrvex/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributing-read-5fa37a?style=for-the-badge&amp;labelColor=211e1a" alt="Contributing"></a>
</p>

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
  <img src="https://img.shields.io/badge/Rust-console_%26_bot-B7410E?style=flat-square&amp;logo=rust&amp;logoColor=white" alt="Rust">
</p>

## Licencia y créditos

Nyrvex se distribuye bajo la licencia **GPL-2.0-or-later** y es un fork de
[Netronome](https://github.com/autobrr/netronome) de s0up y los colaboradores
de autobrr. Se conservan los avisos de copyright originales.

<p align="center">
  <sub>Monitor. Analyze. Alert. — para homelabs y redes pequeñas.</sub>
</p>
