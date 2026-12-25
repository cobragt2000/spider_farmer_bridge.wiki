<div align="center">

# 🖥️ Dashboard Card

**The main tent card — Overview, Environment, Outlets, Calibration, Alerts, Log, plus PPFD + AI Climate tabs.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Configuration](https://img.shields.io/badge/⚙️_Config-0969da?style=for-the-badge)](Configuration)
[![AI Climate](https://img.shields.io/badge/🤖_AI-8250df?style=for-the-badge)](AI%20Climate)
[![PPFD visualizer](https://img.shields.io/badge/📊_PPFD-cf222e?style=for-the-badge)](PPFD%20Visualizer)

---
</div>

> [!TIP]
> **Quick Summary:** The integration ships **six bundled Lovelace cards** that install and auto-register automatically — no Marketplace install and no manual Lovelace resource entry. The served URLs carry the integration version, so browsers refetch the cards on each release automatically.

---

## Setup

Add a *Spider Farmer Card* and set it up in its **visual editor** (no YAML): pick the **panel** it shows, tick the **outlet strips** to list on the Outlets tab, and optionally set a **title** and the **default tab**.

Prefer YAML? Here's the equivalent:

```yaml
type: custom:spider-farmer-card
panel: dp1                   # the display panel's slot (sf_dp1_*)
outlets: [dp1, ac5, ac10]    # slots whose outlet modes to show on the Outlets tab (optional)
title: Grow Tent             # optional
default_tab: overview        # optional: "overview" (default), "environment", "outlets", "calibration", "alerts", "log", or "3d"
```

Entities render only when they exist, so partial setups display cleanly: each of the Environment, Outlets, and Calibration tabs appears only when that panel actually has the matching entities. The card element is loaded globally by the integration, but has no effect until you add it to a dashboard.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_01.png" width="220"></a><br><sub><b>Overview</b> — parameter tiles with targets, trend arrows &amp; the Day-Cycle badge</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_02.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_02.png" width="220"></a><br><sub><b>Environment</b> — day/night targets, dead zones &amp; the Leaf-VPD band</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_03.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_03.png" width="220"></a><br><sub><b>Calibration</b> — air &amp; per-probe soil offsets, Leaf VPD, sensor cleaning</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_04.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_04.png" width="220"></a><br><sub><b>Alerts</b> — climate/substrate thresholds &amp; Other-Device flags</sub></td>
</tr>
</table>

</div>

---

## Main card tabs

The main card (`custom:spider-farmer-card`) is a single tabbed card:

| Tab | Description |
|---|---|
| **Overview** | Environment parameter tiles (Air Temp, Humidity, VPD, CO2, PPFD, Soil Temp/Moisture/EC) plus light / fan / blower / climate controls. The Soil Temp / Moisture / EC tiles are the panel-wide averages — click one to expand a per-probe breakdown of that reading. |
| **Environment** | Day/night targets and dead zones for Temp, Humidity, and CO2, plus the day-cycle start/stop times. |
| **Outlets** | Per-outlet mode configuration for the strips nested under this panel. An outlet in **Time Slot** mode gets a full multi-slot, weekday-aware schedule editor (add/remove up to 12 slots, per-day picker, start/stop times). **Substrate Heating** (AC5 / AC10, firmware 3.23) and **Heating Pad** and **Fan** (S-Station, firmware 1.13) are offered when the device's firmware has them. |
| **Calibration** | Editable sensor calibration mirroring the SF app: air offsets (Air Temp, Humidity, PPFD, CO2) and per-probe soil offsets (Temp, Moisture, EC) plus a substrate-type picker on Pro probes. Editing a value writes it straight back to the controller. |
| **3D** | Your own tent in 3D, live. Off by default: turn it on under **Settings → Devices → Show 3D tab**. See **[Tent in 3D](Tent%20in%203D)**. |
| **Alerts** | Editable alarm thresholds, mirroring the app's Alarm Settings: Climate (Air Temp, Humidity, VPD, CO2, PPFD), Substrate (Soil Temp, WC, Soil EC), and Other Device flags. Each has an enable toggle and Max/Min limits; edits are staged and written together with Save. |
| **Log** | The app's Notification screen: decoded alarm history with raised (red) / restored (green) markers, Device and Type filters, and a date picker that defaults to the current day. Shows that day's entries, newest first (capped at ten rows, scroll for the rest). Appears once the controller's Alarms sensor has data. |

On the device tiles, mode-dependent settings (schedules, cycles, speeds) are staged as you edit and committed as one atomic write when you press **Save** — under the hood the card calls the `sf.apply_bundle` service.

---

## Overview features

The Overview flags problems at a glance: readings colour against their alarm limits (**red above max, blue below min**), an offline soil probe and the **All Soil Stats** tile turn red, and a climate fault shows on its tile (**TANK EMPTY** / **TANK FULL** / heater alarm). Tile-tint or value-text highlighting, a header **online + Wi-Fi signal** badge, per-parameter targets, and trend arrows are all toggles in the **Settings** tab — the Overview shot above has them all on. When a panel has two or more soil probes, the Soil tiles and All Soil Stats tile expand to a per-probe table.

Power strips add outlet-focused perks: a **quick-toggle row** for fast on/off, a **Copy to…** button that clones one outlet's mode + config to others across any strip, and an **Outlets Log** tab with a 24h/7d on-off timeline per outlet.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_06.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_06.png" width="220"></a><br><sub><b>AC5 Overview</b> — climate device tiles (Blower, Heater, Humidifier, Dehumidifier)</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_05.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_05.png" width="220"></a><br><sub><b>Outlets</b> — per-outlet modes, quick-toggle row &amp; indicator-light switch</sub></td>
</tr>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_07.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_07.png" width="220"></a><br><sub><b>Outlets Log</b> — 24h/7d on-off timeline per outlet (AC10 shown)</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_08.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_08.png" width="220"></a><br><sub><b>Copy to…</b> — clone one outlet's mode + config to others across any strip</sub></td>
</tr>
</table>

</div>

---

## Settings

The **Settings** tab groups every option into alphabetized, collapsible sections — all saved to the controller so they follow you across your devices and survive upgrades.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_01.png" width="220"></a><br><sub><b>Settings tab</b> — every option in alphabetized, collapsible sections</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_02.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_02.png" width="220"></a><br><sub><b>Colours &amp; Tile Appearance</b> — per-mode outlet/device tints, radius, border</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_07.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_07.png" width="220"></a><br><sub><b>Outlets</b> — custom names, log tab, quick-toggle, remember-on-toggle</sub></td>
</tr>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_10.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_10.png" width="220"></a><br><sub><b>Tile Extras</b> — target lines, trend arrows, dead-zone band, 12h time</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_11.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_11.png" width="220"></a><br><sub><b>VPD Graph</b> — adds the VPD phase-chart tab + Leaf-VPD overlay</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_09.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_Card_Settings_09.png" width="220"></a><br><sub><b>Temperature Source</b> — point a sensor-less strip at a 3rd-party HA sensor</sub></td>
</tr>
</table>

</div>

---

<div align="center">

---

**[← Configuration](Configuration)** · **[AI Climate →](AI%20Climate)** · **[SE-series light card →](SE-series%20Light%20Card)** · **[← Home](Home)**

</div>
