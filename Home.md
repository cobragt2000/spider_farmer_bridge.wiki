<div align="center">

# 🌿 Spider Farmer Bridge for Home Assistant

**Local control and monitoring for Spider Farmer GGS (Genius Grow System) devices — Display Panels, AC5/AC10 power strips, the S-Station single-outlet metered plug, light controllers, grow lights, climate gear, and 3-in-1 soil probes — as native Home Assistant entities.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Installation](https://img.shields.io/badge/⚙️_Install-0969da?style=for-the-badge)](Installation)
[![Dashboard Card](https://img.shields.io/badge/🖥️_Card-8250df?style=for-the-badge)](Dashboard%20Card)
[![Troubleshooting](https://img.shields.io/badge/🩺_Support-cf222e?style=for-the-badge)](Troubleshooting)

---
</div>

> [!TIP]
> **Quick Summary:** It works by transparently proxying each device's own TLS connection to the Spider Farmer cloud: devices keep working in the SF app exactly as before, while every status frame passing through becomes live HA state and (optionally) HA can inject commands back. Core control and monitoring are fully local — no account, no MQTT broker, no polling the app; an optional Spider Farmer account adds cloud extras (outlet names, firmware-update checks, planting-profile import).

---

## What it is

Spider Farmer Bridge is a custom Home Assistant integration that transparently proxies each device's own TLS connection to the Spider Farmer cloud. Your devices keep working in the SF app exactly as before — but every status frame passing through becomes **live HA state**, and Home Assistant can (optionally) inject commands back. You get real entities for temperature, humidity, VPD, CO₂, PPFD, soil probes, lights, fans, blowers, the humidifier / dehumidifier / heater, power-strip outlets, and more — plus a rich dashboard card, an AI climate-learning layer, time-lapse capture, a ready-made alerts blueprint, a smart-irrigation blueprint, and optional Spider Farmer account sign-in to pull your app's outlet names, check for firmware updates, and import your saved planting profiles.

Because everything is local, it keeps working if the internet drops, and your data never leaves the house.

---

## New here? Start here

1. **[Installation](Installation)** — add the integration (via the **Marketplace**, formerly HACS, or manually) and restart.
2. **[Connecting the devices](Connecting%20the%20devices)** — get your controllers' traffic to Home Assistant. Four paths: the **Wi-Fi Hotspot add-on** (no router config), a **router NAT redirect**, an **OpenWrt / travel-router** redirect, or an **AdGuard Home DNS rewrite**.
3. **[Configuration](Configuration)** — the handful of options behind the gear icon.
4. Drop the **[Dashboard card](Dashboard%20Card)** on a view and you're off.

> [!WARNING]
> Most problems at setup are traffic-routing. If entities don't appear, start with **[Connecting the devices](Connecting%20the%20devices)** and **[Troubleshooting](Troubleshooting)**.

---

## Supported hardware

| Device Category | Description |
|---|---|
| **Display Panels** (CB) | Air temp / humidity / VPD / CO₂ / PPFD, lights, fans, blower, climate accessories |
| **AC5 / AC10 power strips** (ps5 / ps10) | Metered, schedulable outlets with per-outlet modes |
| **S-Station** | Single-outlet metered plug |
| **SE-series grow lights** | Standalone light controllers (Manual / Automatic / Linked) |
| **3-in-1 soil probes** | Moisture, temperature, and EC (up to 6 pro sensors OR 1 std sensor per controller) |
| **Climate gear** | Fans, blowers, humidifiers, dehumidifiers, heaters |

See **[Firmware compatibility](Firmware%20Compatibility)** for verified versions, and **[Supported lights](Supported%20Lights)** for PPFD visualizer fixtures.

---

## Wiki index

| Getting started | Using it | Reference |
|---|---|---|
| [Installation](Installation) | [Dashboard card](Dashboard%20Card) | [Entity ID scheme](Entity%20ID%20scheme) |
| [Connecting the devices](Connecting%20the%20devices) | [AI Climate](AI%20Climate) | [Firmware compatibility](Firmware%20Compatibility) |
| [Configuration](Configuration) | [SE-series light card](SE-series%20Light%20Card) | [Supported lights](Supported%20Lights) |
| [Troubleshooting](Troubleshooting) | [Alerts blueprint](Alerts%20Blueprint) | [FAQ](FAQ) |
| [Bluetooth](Bluetooth) | [Smart Irrigation](Smart%20Irrigation) | |
| | [Time-lapse](Time-lapse) | |
| | [PPFD visualizer](PPFD%20Visualizer) | |
| | [Tent in 3D](Tent%20in%203D) | |

---

## Help & links

- 📘 **[Project README](https://github.com/cobragt2000/spider_farmer_bridge#readme)** — the single-page overview (this wiki expands on it).
- 🏷️ **[Releases](https://github.com/cobragt2000/spider_farmer_bridge/releases)** — download the latest, read the changelog.
- 🐞 **[Issues](https://github.com/cobragt2000/spider_farmer_bridge/issues)** — bug reports and feature requests.
- 💬 **[Discussions](https://github.com/cobragt2000/spider_farmer_bridge/discussions)** and the **[Discord](https://discord.gg/YZCcdwXTCp)** — questions and community help.

> [!IMPORTANT]
> This integration is an independent, community project and is not affiliated with or endorsed by Spider Farmer. Use at your own risk.

---

<div align="center">

---

**[Installation →](Installation)** · **[Connecting the devices →](Connecting%20the%20devices)** · **[Configuration →](Configuration)** · **[Dashboard card →](Dashboard%20Card)**

</div>
