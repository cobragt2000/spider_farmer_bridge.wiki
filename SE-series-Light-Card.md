<div align="center">

# 💡 SE-series Light Card

**Control card for an SE-series light — brightness dial, mode selector, schedule editor.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-0969da?style=for-the-badge)](Dashboard%20Card)
[![Supported lights](https://img.shields.io/badge/💡_Lights-8250df?style=for-the-badge)](Supported%20Lights)
[![PPFD visualizer](https://img.shields.io/badge/📊_PPFD-cf222e?style=for-the-badge)](PPFD%20Visualizer)

---
</div>

> [!TIP]
> **Quick Summary:** `custom:spider-light-card` mirrors the SF app's light screen for an SE-series light: a circular brightness dial with an on/off toggle, a brightness slider, a Manual / Automatic / Linked (controlled) mode selector, and — in Automatic — a full multi-period, weekday-aware **schedule editor**.

---

## Setup

Add a *Spider Farmer Light Card* and set it up in its **visual editor** — no YAML needed: pick the **SE light** (or leave it on **Auto** for the first one found), set an optional **title**, and choose an **accent colour**. The card appears once at least one SE-series light is online.

Prefer YAML? Here's the equivalent:

```yaml
type: custom:spider-light-card
light: se1          # SE light slot (sf_se1_*); omit or "" = Auto (first found)
title: Grow Light   # optional
accent: "#ff8800"   # optional accent colour
```

<div align="center">

<a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Light_Card_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Light_Card_01.png" width="330"></a><br>
<sub>The SE-series light card — brightness dial + on/off, the Manual / Automatic selector, and the weekday-aware schedule editor (Period 1: M/W/F, 08:00–10:00, 50%, 15m sun-fade).</sub>

</div>

---

## Features

- **Circular brightness dial** with an on/off toggle
- **Brightness slider**
- **Manual / Automatic / Linked mode selector**
- **Schedule editor** (in Automatic mode) — full multi-period, weekday-aware
  - Add or remove time periods
  - Each has a per-day picker, start/stop times, brightness, and sunrise/sunset fade
- Changes are staged and written together with **Save** (or **Discard**)

---

## Schedule entity

The schedule is exposed on `sensor.sf_se1_schedule` (period count as state, the decoded `periods` list as an attribute) and written back with the `sf.set_se_schedule` service, so you can also drive it from automations.

---

<div align="center">

---

**[← Dashboard card](Dashboard%20Card)** · **[← PPFD visualizer](PPFD%20Visualizer)** · **[← AI Climate](AI%20Climate)** · **[← Home](Home)**

</div>
