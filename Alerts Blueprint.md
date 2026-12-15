<div align="center">

# 🔔 Alerts Blueprint

**"Spider Farmer - Grow Alerts" — ready-made automation blueprint.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-0969da?style=for-the-badge)](Dashboard%20Card)
[![AI Climate](https://img.shields.io/badge/🤖_AI-8250df?style=for-the-badge)](AI%20Climate)
[![Time-lapse](https://img.shields.io/badge/📷_Time-lapse-cf222e?style=for-the-badge)](Time-lapse)

---
</div>

> [!TIP]
> **Quick Summary:** A ready-made alerts blueprint — "Spider Farmer - Grow Alerts". One blueprint turns the bridge's sensors into grow-room alerts with no YAML. Ships at `blueprints/automation/spider_farmer/grow_alerts.yaml`; see the README for the import URL.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Grow_Alert_BP_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Grow_Alert_BP_01.png" width="380"></a><br><sub><b>General</b> — zone, sustained-for delay, re-notify, day/night sensor &amp; settle</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Grow_Alert_BP_02.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Grow_Alert_BP_02.png" width="380"></a><br><sub><b>Alert groups &amp; How to notify</b> — persistent, mobile, notify services &amp; TTS</sub></td>
</tr>
</table>

</div>

---

## What it alerts on

- **Air temperature / humidity / VPD** (high & low)
- **Soil moisture / temperature / EC** (high & low) across any number of probes
- **"Device can't keep up"** for the humidifier / dehumidifier / heater
- **Third-party water-leak sensors** (any brand)
- **Controller alarm log relay** — tank full, tank empty, device offline, light-temp, heater faults

---

## Each alert has

- A **sustained-for delay** (minutes and seconds)
- **Optional re-notify interval**
- Notifies by any mix of:
  - Persistent notification
  - Mobile-app service
  - Spoken TTS
  - Extra-actions slot

---

## Installation

The blueprint auto-installs on startup — after installing or updating the integration and restarting, it's already there under **Settings → Automations & scenes → Blueprints**, with no manual import. The copy is best-effort and runs in an executor (never blocks setup); it writes only when the file is missing or when its own managed copy changed, so your automations and any edits are never overwritten.

---

<div align="center">

---

**[← Time-lapse](Time-lapse)** · **[← AI Climate](AI%20Climate)** · **[← Firmware compatibility](Firmware%20Compatibility)** · **[← Home](Home)**

</div>
