# Spider Farmer Bridge for Home Assistant

Welcome to the **Spider Farmer Bridge** wiki — the guide to running your Spider Farmer
**GGS (Genius Grow System)** gear as native Home Assistant entities, with **no cloud API, no
MQTT broker, and no app polling**.

If you just want to install it, jump to **[[Installation]]**. If you're not sure it fits your
setup yet, read on.

---

## What it is

Spider Farmer Bridge is a custom Home Assistant integration that transparently proxies each
device's own TLS connection to the Spider Farmer cloud. Your devices keep working in the SF
app exactly as before — but every status frame passing through becomes **live HA state**, and
Home Assistant can (optionally) inject commands back. You get real entities for temperature,
humidity, VPD, CO₂, PPFD, soil probes, lights, fans, blowers, the humidifier / dehumidifier /
heater, power-strip outlets, and more — plus a rich dashboard card, an AI climate-learning
layer, time-lapse capture, and a ready-made alerts blueprint.

Because everything is local, it keeps working if the internet drops, and your data never
leaves the house.

---

## New here? Start here

1. **[[Installation]]** — add the integration (HACS marketplace or manual) and restart.
2. **[[Connecting the devices]]** — get your controllers' traffic to Home Assistant. Three
   paths: the **Wi-Fi Hotspot add-on** (no router config), a **router NAT redirect**, or an
   **OpenWrt / travel-router** redirect.
3. **[[Configuration]]** — the handful of options behind the gear icon.
4. Drop the **[[Dashboard card]]** on a view and you're off.

Most problems at setup are traffic-routing, so if entities don't appear, start with
**[[Connecting the devices]]** and **[[Troubleshooting]]**.

---

## What you get

- **[[Dashboard card]]** — a purpose-built Lovelace card: overview tiles, device controls,
  outlet scheduling, an Alerts tab, calibration, colours, and more.
- **[[AI Climate]]** — the integration learns how each device moves each metric and shows a
  per-metric confidence (overall / day / night) with a forecast self-test.
- **[[PPFD visualizer]]** — a 3D light-map card for supported fixtures.
- **[[Time-lapse]]** — built-in grow time-lapse capture and MP4 export.
- **[[Alerts blueprint]]** — one automation blueprint for every common grow alert (temp /
  humidity / VPD with day & night limits, soil, water leak, "device can't keep up", and the
  controller's own tank / offline / fault alarms), with flexible notifications.

---

## Supported hardware

- **Display Panels** (the "cb" controllers) — air temp / humidity / VPD / CO₂ / PPFD, lights,
  fans, blower, and climate accessories (humidifier / dehumidifier / heater).
- **AC5 / AC10 power strips** (ps5 / ps10) — metered, schedulable outlets with per-outlet
  modes.
- **S-Station** — single-outlet metered plug.
- **SE-series grow lights** — standalone light controllers (Manual / Automatic / Linked).
- **3-in-1 soil probes** — moisture, temperature, and EC (up to 6 pro sensors OR 1 std sensor per controller - cannot mix)

See **[[Firmware compatibility]]** for the versions this has been verified against, and
**[[Supported lights]]** for the fixtures the PPFD visualizer knows.

---

## Wiki index

| Getting started | Using it | Reference |
|---|---|---|
| [[Installation]] | [[Dashboard card]] | [[Entity ID scheme]] |
| [[Connecting the devices]] | [[AI Climate]] | [[Firmware compatibility]] |
| [[Configuration]] | [[Alerts blueprint]] | [[Supported lights]] |
| [[Troubleshooting]] | [[Time-lapse]] | [[FAQ]] |

---

## Help & links

- 📘 **[Project README](https://github.com/cobragt2000/spider_farmer_bridge#readme)** — the
  single-page overview (this wiki expands on it).
- 🏷️ **[Releases](https://github.com/cobragt2000/spider_farmer_bridge/releases)** — download
  the latest, read the changelog.
- 🐞 **[Issues](https://github.com/cobragt2000/spider_farmer_bridge/issues)** — bug reports and
  feature requests.
- 💬 **[Discussions](https://github.com/cobragt2000/spider_farmer_bridge/discussions)** and the
  **[Discord](https://discord.gg/YZCcdwXTCp)** — questions and community help.

> This integration is an independent, community project and is not affiliated with or endorsed
> by Spider Farmer. Use at your own risk.
