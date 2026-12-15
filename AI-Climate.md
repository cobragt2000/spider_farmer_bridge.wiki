<div align="center">

# 🤖 AI Climate

**Adaptive-climate learning — observe-only, never switches anything.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-0969da?style=for-the-badge)](Dashboard%20Card)
[![SE-series light card](https://img.shields.io/badge/💡_SE_Lights-0969da?style=for-the-badge)](SE-series%20Light%20Card)
[![Alerts blueprint](https://img.shields.io/badge/🔔_Alerts-8250df?style=for-the-badge)](Alerts%20Blueprint)

---
</div>

> [!TIP]
> **Quick Summary:** `custom:spider-ai-card` is the dashboard view for the integration's **adaptive-climate learning**. Learning is opt-in (Settings → *Adaptive climate (AI)*) and **observe-only** — it never switches anything; it watches your sensors and each device's on/off to learn how the room responds.

---

## Setup

Add the card and pick the panel in its **visual editor** (no YAML). Turn learning on in **Settings → *Adaptive climate (AI)*** and, optionally, pick **which panels** learn — per-panel opt-in; leave it empty and every controller that reports humidity is learned.

Prefer YAML? Here's the equivalent:

```yaml
type: custom:spider-ai-card
panel: dp1               # which panel's learning to show (optional)
title: AI Climate Stats  # optional
```

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_01.png" width="235"></a><br><sub><b>Combined</b> — overall confidence, samples/models, intake-air → tent deltas</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_04.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_04.png" width="235"></a><br><sub><b>Day</b> — the daytime regime, learned separately (lights on)</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_05.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_05.png" width="235"></a><br><sub><b>Night</b> — the night regime (lights off)</sub></td>
</tr>
</table>

</div>

---

## What it shows

- **Learning confidence** (0–100 %) — how much the model has to go on (data volume × fit quality), with a live capture read-out and the span of history learned from.
- **Per-metric response models** for temperature, humidity and VPD — the idle drift plus each device's learned effect (gain), with day and night fit separately when grow lights are present.
- **Forecast self-test** — the model replays the most recent data 15 minutes ahead and compares with assuming no change; each metric shows passed / failed / pending, and a failing model's confidence is halved until it can predict.
- **Switch-on response** per device — how far the reading moves after a device turns on, how long before it starts, and when it reaches 63 % of the change. *In plain terms: "when this device turns on, it moves the reading by X, it takes Y minutes to start, and it's most of the way there by Z minutes."*
- **Cross-coupling grid** and an **intake-air vs. tent** comparison — the learned ventilation term from the blower.
- **Learning profiles** — save and reload named datasets, kept in a durable per-panel store that survives recorder purges.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_02.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_02.png" width="250"></a><br><sub><b>Per-metric response models</b> — idle drift + each device's gain, forecast self-test, switch-on response</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_03.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_03.png" width="250"></a><br><sub><b>Cross-coupling grid</b> — each device's learned gain on Temp / Humidity / VPD</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_06.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_AI_06.png" width="250"></a><br><sub><b>Learning data</b> — durable per-panel store, capture rate, coverage &amp; learning speed</sub></td>
</tr>
</table>

</div>

Each panel that reports humidity also exposes an **AI Confidence** (0–100 %) sensor. The learning model is documented per entity in [docs/ENTITIES.md](https://github.com/cobragt2000/spider_farmer_bridge/blob/main/docs/ENTITIES.md#adaptive-climate-ai-learning).

---

## Backlog items

| Feature | Status | Notes |
|---|---|---|
| **AI tile "Overall" column clarity** | 🔵 Backlogged | Overall confidence can sit above the worse regime (Day/Night). Options: blend, relabel, or drop. Decision: leave as-is for now. |
| **External / undetected lights** | 🔵 Backlogged | Let user declare a light the integration can't see. Watts + schedule → regressor in AI fit. PPFD: rough estimate from watts. |

---

<div align="center">

---

**[← Alerts blueprint](Alerts%20Blueprint)** · **[← Time-lapse](Time-lapse)** · **[← FAQ](FAQ)** · **[← Home](Home)**

</div>
