<div align="center">

# 📊 PPFD Visualizer

**3D PPFD visualizer for the full Spider Farmer grow-light lineup — 22 fixtures.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-0969da?style=for-the-badge)](Dashboard%20Card)
[![Supported lights](https://img.shields.io/badge/💡_Lights-8250df?style=for-the-badge)](Supported%20Lights)
[![AI Climate](https://img.shields.io/badge/🤖_AI-cf222e?style=for-the-badge)](AI%20Climate)

---
</div>

> [!TIP]
> **Quick Summary:** The `custom:ppfd-3d-card` covers the **full current Spider Farmer grow-light lineup** — 22 fixtures across the SF, G and SE series. Set it up entirely from the UI — add the card and use its **visual editor** (no YAML).

---

## Setup

Set it up entirely from the UI — add the card and use its **visual editor** (no YAML): pick the light model, entities, unit system (`auto` follows your Home Assistant unit system, or force `metric` / `imperial`) and the brightness source.

Prefer YAML? Here's the equivalent:

```yaml
type: custom:ppfd-3d-card
light_model: SE4500      # fixture model — see Supported lights
panel: dp1               # panel to read live brightness from (optional)
unit_system: auto        # auto | metric | imperial
title: PPFD Visualizer   # optional
```

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_01.png" width="300"></a><br><sub><b>Bench · SF2000 200W</b> — one plant; center 816 / avg 805 / edge 245 µmol, DLI 52.2, peak-flower zone</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_02.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_02.png" width="300"></a><br><sub><b>Tent · SE4500 320W</b> — four plants on a grid; center 788 / avg 629 / edge 404 µmol, transition/early flower</sub></td>
</tr>
</table>

</div>

---

## Plant placement

Choose how plants sit in the tent — **Row, Grid (rows × columns), Perimeter or Custom** (drag each plant on a top-down map) — and the canopy PPFD is estimated at each plant's real position (centre-bright, dimmer at the edges).

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_04.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_04.png" width="260"></a><br><sub><b>Row</b></sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_05.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_05.png" width="260"></a><br><sub><b>Grid</b> (rows × columns)</sub></td>
</tr>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_06.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_06.png" width="260"></a><br><sub><b>Perimeter</b></sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_03.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/PPFD_03.png" width="260"></a><br><sub><b>Custom</b> — drag each plant on the top-down map</sub></td>
</tr>
</table>

</div>

---

## Calibration

If you own a PPFD/quantum meter, enter one centre reading to **calibrate** the card to your room.

---

## Multiple cards

Add as **many PPFD cards as you like** — each gets its own id, so multiple cards never conflict.

---

## Brightness controls

The editor's brightness controls include an **Auto-read brightness** toggle and a **Light source** picker — point it at a Spider Farmer light (live) or a Schedule Brightness (target) and the card's brightness tracks it live.

---

## Supported fixtures

The PPFD 3D visualizer covers the **full current Spider Farmer grow-light lineup** — 22 fixtures across the SF, G and SE series (see **[Supported lights](Supported%20Lights)** for the full list).

> [!NOTE]
> **SF300** and **SF600** publish only a single PAR-at-height value, so their average/edge spread is estimated rather than measured.

---

<div align="center">

---

**[← SE-series light card](SE-series%20Light%20Card)** · **[← Time-lapse](Time-lapse)** · **[← Alerts blueprint](Alerts%20Blueprint)** · **[← Home](Home)**

</div>
