<div align="center">

# 📷 Time-lapse

**Turns any `camera.*` into a grow time-lapse with an optional live/burned env overlay and MP4 export.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-0969da?style=for-the-badge)](Dashboard%20Card)
[![PPFD visualizer](https://img.shields.io/badge/📊_PPFD-8250df?style=for-the-badge)](PPFD%20Visualizer)
[![Alerts blueprint](https://img.shields.io/badge/🔔_Alerts-cf222e?style=for-the-badge)](Alerts%20Blueprint)

---
</div>

> [!TIP]
> **Quick Summary:** `custom:spider-timelapse-card` turns any `camera.*` into a grow time-lapse with an optional live/burned env overlay and MP4 export.

---

## Setup

Add a *Spider Time-lapse Card* and open its editor (⋮ → Edit): give it a **Title** (optional — blank = named after the camera), pick its **Camera**, choose the **storage folder**, and set the capture **Interval**. Intervals: **5, 10, 15, 20, 30 minutes, 1 hour, or 1 day.**

Prefer YAML? Here's the equivalent:

```yaml
type: custom:spider-timelapse-card
camera: camera.grow_tent   # any camera.* entity
interval: 1800             # seconds between frames (1800 = 30 min)
title: Grow Diary          # optional (blank = named after the camera)
storage_dir: /media/sf_timelapse/grow   # optional
```

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_01.png" width="300"></a><br><sub><b>Live card</b> — latest frame, frame count + size, scrub/play bar &amp; Export MP4, env overlay on top</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_05.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_05.png" width="300"></a><br><sub><b>Captures land on the clock</b> — a 1-day lapse shows the exact next capture time</sub></td>
</tr>
</table>

</div>

---

## How it works

- **One card = one time-lapse.** Each card captures, stores and serves its own time-lapse. Add another card with a different Title and camera for a second one; two cards with the *same* Title + camera + interval point at the *same* time-lapse. Each instance defaults its storage to `/media/sf_timelapse/<Title_camera_interval>` (a `/media` path also surfaces the finished video in Home Assistant's media browser).
- **Captures land on the clock.** Frames are taken on the interval's wall-clock boundary, not relative to when you pressed Start — a 5-minute time-lapse fires at :00/:05/:10…, hourly on the hour, daily at midnight. For a **1-day** interval the card shows the exact next capture time.
- **Day or night only (optional).** A time-lapse captures around the clock by default. You can also limit it to **daytime** (while the lights are on) or **night** (while they're off) — e.g. a lights-on grow diary, or a night-only IR lapse. Set it in the card's **⚙ settings** (**Capture window**: All / Daytime only / Night only), or with the `capture_window` field of `sf.timelapse_configure`. Day/night follows the daytime schedule of the panel you read env from; with no panel set it keeps capturing around the clock.
- **Env overlay, your way.** Optionally stamp live readings onto each frame — Timestamp, Day, Temp, Humidity, VPD, CO2, PPFD. Pick which readings, **group them** or **place each one independently by dragging**, set the **text size** and **colour**, show/hide labels, lay them out **stacked or in a single row**, and choose which panel to read env from. The overlay can be drawn **live on the card** or **burned into the exported video**. A bundled font renders units like **µmol** and **°F** identically on every host.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_04.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_04.png" width="250"></a><br><sub><b>Overlay editor</b> — pick readings, text size &amp; colour, group or drag each, read-env panel</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_03.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_03.png" width="250"></a><br><sub><b>Placed independently</b> — each reading dragged to its own corner</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_02.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Spider_TimeLapse_02.png" width="250"></a><br><sub><b>Grouped</b> — all readings stacked in one block (bottom-right here)</sub></td>
</tr>
</table>

</div>

- **Secure by design.** Frames and videos are served only through an authenticated endpoint using short-lived **signed URLs** — nothing ever sits on an unauthenticated URL, and the storage picker refuses `/www`.
- **Survives restarts & hiccups.** Each capture **resumes its own session** after a Home Assistant reboot, so a time-lapse stays continuous instead of fragmenting. If a camera briefly goes unavailable, the capture **retries quickly** (gentle backoff) and the loop can never die.

---

## Card controls

The live latest frame, frame count + total size, a scrub/play bar, Start/Stop, and **Export MP4** / **Download MP4**.

See [docs/ENTITIES.md](https://github.com/cobragt2000/spider_farmer_bridge/blob/main/docs/ENTITIES.md#time-lapse) for the per-instance `sensor.sf_timelapse_<name>` attributes and the `sf.timelapse_*` services.

---

## Backlog items

| Feature | Status | Notes |
|---|---|---|
| **Change snapshot interval on the fly** | 🔵 Backlogged | Live picker in tab → `sf.timelapse_configure`. Needs tl_id/folder decoupling. |
| **Day/night capture window** | ✅ Shipped | Capture **all** the time, **daytime only** (lights on) or **night only** (lights off), from the card's **⚙ settings** (**Capture window**) or the `capture_window` field of `sf.timelapse_configure`. Day/night follows the daytime schedule of the panel you read env from; with no panel it keeps capturing around the clock. |
| **Video list with Download + Delete** | 🔵 Backlogged | Auto-timestamp filenames. Collapsible list under stage or in Settings. |
| **Date-range / "last N days" export** | 🔵 Backlogged | Optional — export a slice instead of full session. |

---

<div align="center">

---

**[← PPFD visualizer](PPFD%20Visualizer)** · **[← Alerts blueprint](Alerts%20Blueprint)** · **[← AI Climate](AI%20Climate)** · **[← Home](Home)**

</div>
