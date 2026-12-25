<div align="center">

# 🏕️ Tent in 3D

**Your own tent in 3D, live, with everything that is really in it.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-0969da?style=for-the-badge)](Dashboard%20Card)
[![Accessories](https://img.shields.io/badge/🧰_Accessories-8250df?style=for-the-badge)](Tent%20in%203D%20Accessories)
[![PPFD visualizer](https://img.shields.io/badge/📊_PPFD-cf222e?style=for-the-badge)](PPFD%20Visualizer)

---
</div>

> [!TIP]
> **Quick Summary:** The `custom:spider-tent-3d-card` finds your devices by itself and shows what they are doing right now. Use it as a tab of the main card or as a card of its own. It only looks: it **never switches anything**.

---

## Two ways to use it

You can open your tent as a tab inside the main card — go to **Settings → Devices → Show 3D tab** and switch it on. Or you can add the *Spider Tent 3D Card* as its own card on any dashboard, no YAML needed. The 3D tab of the main card is off by default; once you switch it on, its default_tab value is "3d".

Prefer YAML? Here's the equivalent:

```yaml
type: custom:spider-tent-3d-card
panel: dp1               # only this panel and its strips (optional)
title: My tent           # optional
height: 480              # px (optional)
unit_system: auto        # auto | metric | imperial (optional)
```

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_02.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_02.jpg" width="330"></a><br><sub><b>The card</b> — lights, climate devices, an AC10 strip and an S-Station</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_05.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_05.jpg" width="250"></a><br><sub><b>The tab</b> of the main card</sub></td>
</tr>
</table>

</div>

---

## What it shows

- **Lights** — drawn at their real size (all 22 fixtures) with a light cone that follows the brightness
- **Fans and exhaust** — turning at their speed, moving air you can see, and plants that sway in it. Nine kinds of fans to choose from; clip fans take hold of the nearest tent pole by themselves
- **The exhaust duct** — black, soundproof or silver: move its end to where yours goes and it stretches, bends and leaves the tent there
- **Heater, humidifier, dehumidifier** — with their state and alerts (tank empty / full)
- **Soil probes** — in their pots, air and PPFD sensors with their readings, and the panel's own screen
- **Whatever is plugged into your outlets** — recognised by the outlet's name and mode, or chosen by you from 40 kinds of devices in about a hundred models: climate and air, water and hydroponics, fish (aquaponics), living soil, seedlings, control and safety, harvest. A heater can be a ceramic one, an oil radiator or a heat mat; an air conditioner a portable one, a split on the wall or one in a window. The ends of the two ducts of a dehumidifier are dragged to where yours go
- **The CO₂ supply** — one to four cylinders in their rack, regulator, valve and flow meter, and the ring over the plants. The gas flows while the valve is open, the card tells how long it lasts, and warns when the tent holds too much
- **Watering** — the tank, each pump and the hoses to the plants it waters; water runs while the pump does

**[See every accessory in pictures →](Tent%20in%203D%20Accessories)**

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_01.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_01.jpg" width="300"></a><br><sub><b>Small tent</b> — a panel, an AC5 strip and four watered pots</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_04.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_04.jpg" width="300"></a><br><sub><b>Large room</b></sub></td>
</tr>
</table>

</div>

---

## Set it up like your tent

- **Tent size** — presets from 60 × 60 cm to 300 × 300 cm, or set width, depth and height yourself
- **Look** — black tent, white tent or no tent (open room)
- **Growing system** — choose your setup
- **Number of plants** — Automatic draws one plant per soil probe; or set the number
- **Kind and variety of plants** — pick what you are growing
- **Ripeness** — follows the planting plan (a checkbox, can be set by hand instead)
- **Pots** — fabric ones in black, beige or white
- **Tray or table** — choose your surface
- **Net** — for topped plants under a screen
- **Which devices are shown** — ports with nothing plugged in are left out by themselves; you pick which model each found device is
- **Light model and height** — match what you have hanging
- **What each outlet feeds** — "Automatic" goes by the outlet's name and mode; you can pick what is plugged in instead
- **Which plants a pump waters** — set per pump ("Waters plant")
- **The CO₂ supply** — configure your cylinders, regulator and ring
- **The water tank and its readings** — set up your tank and sensors
- **Devices not from Spider Farmer** — link any Home Assistant entity
- **Arrange** — drag every item to where it really stands, or tap it for exact values. "Put everything back in place" undoes the arrangement. "Reset all settings" starts over

If you already use the PPFD card, its tent size and light are taken over automatically.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_03.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_03.jpg" width="300"></a><br><sub><b>Settings</b> — tent, plants and more</sub></td>
</tr>
</table>

</div>

---

## Hydroponics and water

The card draws bubble buckets (DWC), connected buckets (RDWC), channels (NFT), flood tables, floating rafts, mist boxes (aeroponics) and self-filling pots — with their pipes, air lines, roots, and bubbles that rise while the air pump runs. Your water's pH, EC, temperature and level come from any sensor in Home Assistant. Water chillers and dosing pumps are shown too.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_06.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_06.jpg" width="300"></a><br><sub><b>Connected buckets (RDWC)</b> with a tank, a chiller and the water's readings</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_07.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_07.jpg" width="300"></a><br><sub><b>Lettuce in channels (NFT)</b> with a dosing pump</sub></td>
</tr>
</table>

</div>

---

## CO₂ supply

One to four cylinders sit in their rack with a regulator, valve and flow meter, and a ring hangs over the plants. The gas flows while the valve is open, the card tells how long the supply lasts, and it warns when the tent holds too much CO₂.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-co2-close.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-co2-close.jpg" width="330"></a><br><sub>Two cylinders, regulator, solenoid valve and flow meter</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-co2-info.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-co2-info.jpg" width="200"></a><br><sub>Tap it: valve, ppm in the tent and how long the gas lasts</sub></td>
</tr>
</table>

</div>

---

## Plants

Plants that look like yours: six varieties of the flowering plant (hybrid, indica, sativa, purple, white, autoflowering), free-growing or topped under a net, and seventeen others — from tomatoes, peppers and strawberries to basil, orchids and mushrooms. Single pots can hold a plant of their own.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_10.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_10.jpg" width="330"></a><br><sub>All plants</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-mix.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/peterwiki13/spider_farmer_bridge/f70b18ecefae4aee5472b296822efed17f6e954c/scene-mix.jpg" width="330"></a><br><sub>Eight different plants in one tent</sub></td>
</tr>
</table>

</div>

---

## Holiday decorations

If you like, you can add holiday decorations (off by default). Go to **Settings → Holiday decorations** and choose New Year, Lunar New Year, Valentine's Day, St. Patrick's Day, Easter, Eid al-Fitr, Halloween, Day of the Dead, Diwali or Christmas — or pick *Automatic*, which decorates the tent when the day comes, going by the date and the country Home Assistant is set to.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_08.jpg" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Tent_3D_08.jpg" width="480"></a><br><sub>Christmas, Easter, Halloween and the Day of the Dead</sub></td>
</tr>
</table>

</div>

---

## Good to know

The card only looks: it **never switches anything**. Tap an item for its values and to open it in Home Assistant. The View has buttons 3D, Top, Side, Turn slowly, Arrange and Full screen. On a phone use two fingers to turn and zoom; on a computer click the view to zoom with the wheel. It is made to be light on phones and tablets: it draws only while it is on screen and something moves, plants are drawn in full detail only when you zoom in, and *Quality: Automatic* lowers the detail by itself on a slow device (you can also pick Simple). Scrolling the settings with a finger never moves a slider by accident. Settings are saved per panel, in the integration, so every phone and computer shows the same tent.

---

*The 3D tent is the work of [peterwiki13](https://github.com/peterwiki13) (PRs #46 and #49).*

<div align="center">

---

**[Accessories in pictures →](Tent%20in%203D%20Accessories)** · **[← Dashboard card](Dashboard%20Card)** · **[← PPFD visualizer](PPFD%20Visualizer)** · **[← Home](Home)**

</div>
