<div align="center">

# 💧 Smart Irrigation

**"Spider Farmer - Smart Irrigation" — ready-made automation blueprint.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-0969da?style=for-the-badge)](Dashboard%20Card)
[![AI Climate](https://img.shields.io/badge/🤖_AI-8250df?style=for-the-badge)](AI%20Climate)
[![Alerts blueprint](https://img.shields.io/badge/🔔_Alerts-cf222e?style=for-the-badge)](Alerts%20Blueprint)

---
</div>

> [!TIP]
> **Quick Summary:** A ready-made irrigation blueprint — "Spider Farmer - Smart Irrigation". One blueprint waters one pot by its soil-moisture probe, only when the pot is really dry. Ships at `blueprints/automation/spider_farmer/smart_irrigation.yaml`; see the README for the import URL.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Irrigation_BP_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Irrigation_BP_01.png" width="380"></a><br><sub><b>Pot</b> — probe, pump &amp; the moisture start level</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Irrigation_BP_02.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Irrigation_BP_02.png" width="380"></a><br><sub><b>Pulsing</b> — pulse length, soak, cap, longer first pulses &amp; the mode picker</sub></td>
</tr>
</table>

</div>

---

## When it waters

A pot is watered once its probe has stayed below the start level for a confirmation time (a short spike — the plant drinking, or a noisy reading — doesn't reset the count), and only inside the watering window you choose:

- Any time
- Between fixed hours
- Only while a light / switch is on
- Relative to the lights — e.g. from 1 h before lights-on until 30 min before lights-off, read from the Spider Farmer light schedule so it follows any photoperiod (12/12, 20/4, or a 13/13 "super cycle" whose times move every day)

---

## Watering modes

- **Pulse to target (smart)** — short pulses with a soak time between them until the probe reaches a target moisture %, optionally making the first pulses longer (they wet the dry substrate on the way to the probe).
- **Fixed run time, then settle** — run the pump once for a set time, then hold for a settle delay so it doesn't re-water while a slow probe catches up. Use this when the probe lags the watering (in organic soil the reading can take an hour or more to move), where pulse-to-target would overshoot or stall.

---

## Tank recirculation

Optional tank recirculation runs a stirring / recirc pump before each pulse (stopping a few seconds before the watering pump draws).

---

## Safety

- A pulse cap
- A "no response" stop (empty tank, a blocked line, or a probe outside the wet zone)
- A cool-down after a stop
- No watering on an unavailable / stale / out-of-range probe
- Every pump forced off when Home Assistant starts

---

## Notifications

Notify on start, finished and problems by the same channels as the Alerts blueprint.

---

## Installation

The blueprint auto-installs on startup — after installing or updating the integration and restarting, it's already there under **Settings → Automations → Blueprints**, with no manual import. The copy is best-effort and runs in an executor (never blocks setup); it writes only when the file is missing or when its own managed copy changed, so your automations and any edits are never overwritten.

Or import it by hand with Blueprints -> Import blueprint and this URL:
https://github.com/cobragt2000/spider_farmer_bridge/blob/main/custom_components/sf/blueprints/smart_irrigation.yaml

Then Create automation -> Use blueprint -> Spider Farmer - Smart Irrigation, pick the pot's probe (e.g. sensor.sf_<panel>_soil1_moisture) and its pump (an outlet of the Spider Farmer strip, e.g. switch.sf_<strip>_outlet_2), and set the window, mode and safety limits. One automation per pot.

---

<div align="center">

---

**[← Alerts blueprint](Alerts%20Blueprint)** · **[← Dashboard card](Dashboard%20Card)** · **[← AI Climate](AI%20Climate)** · **[← Home](Home)**

</div>