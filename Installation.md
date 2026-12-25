<div align="center">

# ⚙️ Installation

**The integration ships bundled Lovelace cards and installs them automatically — no Marketplace install and no manual Lovelace resource entry.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Connecting the devices](https://img.shields.io/badge/📡_Connect-0969da?style=for-the-badge)](Connecting%20the%20devices)
[![Configuration](https://img.shields.io/badge/⚙️_Config-8250df?style=for-the-badge)](Configuration)
[![Troubleshooting](https://img.shields.io/badge/🩺_Support-cf222e?style=for-the-badge)](Troubleshooting)

---
</div>

> [!TIP]
> **Quick Summary:** The integration ships bundled Lovelace cards and installs them automatically — it serves and auto-registers them, so there's no Marketplace install and no manual Lovelace resource entry. The served URLs carry the integration version, so browsers refetch the cards on each release automatically.

---

## Requirements

- **Home Assistant 2024.x or newer.**
- **One way to route the devices' cloud traffic to the HA host** — either a router/firewall that can NAT-redirect their outbound `TCP 8883` (pfSense, OPNsense, OpenWrt, UniFi, …), **or** the companion **Spider Farmer Hotspot** add-on (no router config). See **[Connecting the devices](Connecting%20the%20devices)**.
- **A free listen port on the HA host, _not_ `8883`.** The Mosquitto/MQTT broker add-on already binds `8883`, so the proxy uses a different port (e.g. `8000`). Your redirect (or the hotspot) forwards the devices' `8883` traffic to that port — the devices still dial `8883`; only the HA-side listener differs.

---

## Marketplace / HACS (recommended)

> [!NOTE]
> **Marketplace** is the community store built into Home Assistant (**Settings → Marketplace**). It replaced the separate **HACS** add-on in HA **2026.11** — on 2026.11+ it's already there; on older versions it's **HACS**, with the same steps under that name.

The integration is in the **default store**, so you can install it from search:

1. **Settings → Marketplace** → search **Spider Farmer Bridge**.
2. Open it → **Download**, then **restart Home Assistant**.

Or open it directly:
[my.home-assistant.io → HACS repository](https://my.home-assistant.io/redirect/hacs_repository/?owner=cobragt2000&repository=spider_farmer_bridge&category=integration).

**Not in search yet?** Add it as a custom repository: **Settings → Marketplace → ⋮ → Custom repositories** → add `https://github.com/cobragt2000/spider_farmer_bridge`, category **Integration** → install → restart.

After restarting, add the integration: **Settings → Devices & Services → Add integration → Spider Farmer Bridge** (or the [one-click link](https://my.home-assistant.io/redirect/config_flow_start/?domain=sf)).

<div align="center">

<a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_01.png" width="760"></a><br>
<sub>A healthy install: the integration groups your controllers, strips and soil probes as devices under <b>Settings → Devices &amp; Services</b>.</sub>

</div>

---

## Manual

Copy `custom_components/sf/` from the [latest release](https://github.com/cobragt2000/spider_farmer_bridge/releases) into your `config/custom_components/`, then restart Home Assistant and add the integration as above.

---

## Six bundled cards

| Card | Description |
|---|---|
| **`custom:spider-farmer-card`** | The main tent card — see **[Dashboard Card](Dashboard%20Card)**. |
| **`custom:spider-light-card`** | A control card for an SE-series light — see **[SE-series light card](SE-series%20Light%20Card)**. |
| **`custom:spider-timelapse-card`** | Turns any `camera.*` into a grow time-lapse with an optional live/burned env overlay and MP4 export — see **[Time-lapse](Time-lapse)**. |
| **`custom:ppfd-3d-card`** | A 3D PPFD visualizer for the full Spider Farmer grow-light lineup, with plant placement and meter calibration — see **[PPFD Visualizer](PPFD%20Visualizer)**. |
| **`custom:spider-tent-3d-card`** | Your own tent in 3D, live: lights, fans, climate gear, soil probes, strips and watering. View only; also a tab of the main card — see **[Tent in 3D](Tent%20in%203D)**. |
| **`custom:spider-ai-card`** | The **AI Climate Stats** card: the adaptive-climate learning view. Opt-in; observe-only — see **[AI Climate](AI%20Climate)**. |

---

## Next step

Installing the integration alone won't surface any entities — you also need to **get your controllers' traffic to Home Assistant**. See **[Connecting the devices](Connecting%20the%20devices)** for four routing options.

---

<div align="center">

---

**[← Home](Home)** · **[Connecting the devices →](Connecting%20the%20devices)** · **[Configuration →](Configuration)** · **[Troubleshooting →](Troubleshooting)**

</div>
