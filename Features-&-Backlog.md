<div align="center">

# 📋 Features & Backlog

**Planned features, design specs, and deferred items for Spider Farmer Bridge.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Getting Started](https://img.shields.io/badge/⚙️_Getting%20Started-0969da?style=for-the-badge)](Installation)
[![Using It](https://img.shields.io/badge/🖥️_Using%20It-8250df?style=for-the-badge)](Dashboard%20Card)
[![Reference](https://img.shields.io/badge/📖_Reference-cf222e?style=for-the-badge)](Entity%20ID%20scheme)

---
</div>

> [!TIP]
> **Quick Summary:** This page tracks all open features, design specs, and deferred items across the integration, card, and add-on. Shipped work is recorded in the [CHANGELOG](https://github.com/cobragt2000/spider_farmer_bridge/blob/main/CHANGELOG.md). Items are grouped by component and tagged with status.

---

## 📦 Integration Backlog

### 📶 Bluetooth

| Feature | Status | Notes |
|---|---|---|
| **Bluetooth backup connection** | ✅ Shipped | When a device loses its Wi-Fi, Bluetooth takes over until the Wi-Fi is back. Off by default. See [[Bluetooth]]. |
| **Adding devices without the Spider Farmer app** | ✅ Shipped | New controllers nearby show up under Discovered and can be added with your Wi-Fi, or over Bluetooth only. Tried so far on the display panel; reports from other devices are welcome. |

### 🔬 Firmware & OTA

| Feature | Status | Notes |
|---|---|---|
| **Passive firmware catalog** | 🔵 Backlogged | Record every `ota` {model, ver, url, len, md5} the bridge witnesses into `firmware_catalog.json`. Grows as updates happen. |
| **Flash/rollback action** | 🔵 Backlogged | Opt-in, gated + warned. Injects `ota` command to flash any catalogued version. Real brick risk — behind allow-control + explicit confirmation. |

### 🌡️ AI Climate Control

| Feature | Status | Notes |
|---|---|---|
| **Adaptive (AI) climate control** | 🟡 Partial | **Shipped, observe-only:** learning per panel, and VPD control that works out from your target VPD which devices it would run and shows it live on the card's Control tab. It follows your grow plan or Environment targets. **Still to come:** letting it switch devices. The *Allow AI to control devices* switch is in place but has no effect yet. See [[AI Climate]]. |

### 🔌 Cloud & Entity Management

| Feature | Status | Notes |
|---|---|---|
| **Cloud outlet names** | ✅ Shipped | Sign in under Configure → Spider Farmer account to pull the app's custom outlet names (your Home Assistant names always win). |
| **Cloud planting templates** | ✅ Shipped | The plan template picker lists the templates saved in your Spider Farmer account and Spider Farmer's own presets, and opens one in the plan editor. **Save to account** copies one of your Home Assistant templates to your Spider Farmer account, so the app can use it too; a template with several stages is saved as one template per stage, and existing ones are never replaced. Administrators only. |
| **Entity-list cleanup** | 🔵 Backlogged | Fold read-only sensors into parent attributes. ~280 of 381 entities are controls (must stay). |
| **SE light device nesting** | 🔵 Backlogged | SE lights sit top-level, not nested under host panel. Preferred: manual "host panel" assignment via config option. |

### ✅ Coverage Verified — No Gaps

> [!NOTE]
> **Alerts/Alarms:** All 27 devTypes and 6 alarmTypes mapped (incl. alarmType 6 = light over-temp). Threshold metrics, soil probes, water/offline flags — all decoded. Nothing to add.

> [!NOTE]
> **Log audit sweep:** All distinct alarmType/devType, message methods, and wire-level fields reviewed. All current features accounted for.

---

## 🖥️ Card Backlog

### 🤖 AI Tile

| Feature | Status | Notes |
|---|---|---|
| **AI tile "Overall" column clarity** | 🔵 Backlogged | Overall confidence can sit above the worse regime (Day/Night). Options: blend, relabel, or drop. Decision: leave as-is for now. |
| **External / undetected lights** | 🔵 Backlogged | Let user declare a light the integration can't see. Watts + schedule → regressor in AI fit. PPFD: rough estimate from watts. |

### 📷 Time-lapse

| Feature | Status | Notes |
|---|---|---|
| **Change snapshot interval on the fly** | 🔵 Backlogged | Live picker in tab → `sf.timelapse_configure`. Needs tl_id/folder decoupling. |
| **Video list with Download + Delete** | 🔵 Backlogged | Auto-timestamp filenames. Collapsible list under stage or in Settings. |
| **Date-range / "last N days" export** | 🔵 Backlogged | Optional — export a slice instead of full session. |

---

## 📚 Shipped Cards

The integration ships **six bundled Lovelace cards**:

| Card | Description |
|---|---|
| **`custom:spider-farmer-card`** | The main tent card |
| **`custom:spider-light-card`** | A control card for an SE-series light |
| **`custom:spider-timelapse-card`** | Turns any `camera.*` into a grow time-lapse with an optional live/burned env overlay and MP4 export |
| **`custom:ppfd-3d-card`** | A 3D PPFD visualizer for the full Spider Farmer grow-light lineup, with plant placement and meter calibration |
| **`custom:spider-tent-3d-card`** | Your own tent in 3D, live: lights, fans, climate gear, soil probes, strips and watering. View only; also a tab of the main card |
| **`custom:spider-ai-card`** | The **AI Climate Stats** card: the adaptive-climate learning view. Opt-in; observe-only |

---

## 🚿 Shipped Blueprints

Two ready-made automation blueprints install themselves on startup — the integration copies them into `config/blueprints/automation/spider_farmer/` (never clobbering your edits):

| Blueprint | Status | Notes |
|---|---|---|
| **Spider Farmer - Grow Alerts** | ✅ Shipped | Turns the bridge's sensors into grow-room alerts, no YAML — enable a check by giving it a threshold. |
| **Spider Farmer - Smart Irrigation** | ✅ Shipped | Waters one pot from its own soil-moisture probe. Pulse-to-target or fixed-run-time mode, watering window, tank recirc, safety stops. See [[Smart Irrigation]]. Based on peterwiki13's PR #35. |

---

## 💡 Supported Lights

The PPFD 3D visualizer covers the **full current Spider Farmer grow-light lineup** — 22 fixtures:

| Series | Fixtures |
|---|---|
| **SF series** | SF300 · SF600 · SF1000 · SF1000D · SF2000 · SF2000 Pro · SF4000 · SF7000 |
| **G series** | G1000W · G1200W · G1500 · G3000 · G4500 · G5000 · G7000 · G8600 |
| **SE series** | SE1500 · SE3000 · SE4500 · SE5000 · SE7000 · SE1000W |

> [!NOTE]
> **SF300** and **SF600** publish only a single PAR-at-height value, so their average/edge spread is estimated rather than measured.

---

## 🗺️ Architecture & Design Specs

| Document | Purpose |
|---|---|
| [[AI Climate]] | Full spec for adaptive climate control — phasing, data model, guardrails |
| [[Time-lapse]] | Time-lapse feature design — capture engine, storage, serving, card integration |

---

<div align="center">

---

**[← Dashboard Card](Dashboard%20Card)** · **[← AI Climate](AI%20Climate)** · **[← Time-lapse](Time-lapse)** · **[← FAQ](FAQ)**

</div>
