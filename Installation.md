# Installation

Spider Farmer Bridge installs like any other Home Assistant custom integration. There are two
parts to a working setup:

1. **Install the integration** (this page), and
2. **Get your controllers' traffic to Home Assistant** — see **[[Connecting the devices]]**.

Both are required. Installing the integration alone won't surface any entities until the
devices can reach it.

## Requirements

- **Home Assistant 2024.x or newer.**
- **One way to route the devices' cloud traffic to the HA host** — either a router/firewall
  that can NAT-redirect their outbound `TCP 8883` (pfSense, OPNsense, OpenWrt, UniFi, …), **or**
  the companion **Spider Farmer Hotspot** add-on (no router config). See
  **[[Connecting the devices]]**.
- **A free listen port on the HA host, _not_ `8883`.** The Mosquitto/MQTT broker add-on already
  binds `8883`, so the proxy uses a different port (e.g. `8000`). Your redirect (or the hotspot)
  forwards the devices' `8883` traffic to that port — the devices still dial `8883`; only the
  HA-side listener differs.

## Marketplace / HACS (recommended)

> **Marketplace** is the community store built into Home Assistant (**Settings → Marketplace**).
> It replaced the separate **HACS** add-on in HA **2026.11** — on 2026.11+ it's already there;
> on older versions it's **HACS**, with the same steps under that name.

The integration is in the **default store**, so you can install it from search:

1. **Settings → Marketplace** → search **Spider Farmer Bridge**.
2. Open it → **Download**, then **restart Home Assistant**.

Or open it directly:
[my.home-assistant.io → HACS repository](https://my.home-assistant.io/redirect/hacs_repository/?owner=cobragt2000&repository=spider_farmer_bridge&category=integration).

**Not in search yet?** Add it as a custom repository: **Settings → Marketplace → ⋮ → Custom
repositories** → add `https://github.com/cobragt2000/spider_farmer_bridge`, category
**Integration** → install → restart.

After restarting, add the integration: **Settings → Devices & Services → Add integration →
Spider Farmer Bridge** (or the
[one-click link](https://my.home-assistant.io/redirect/config_flow_start/?domain=sf)).

## Manual

Copy `custom_components/sf/` from the
[latest release](https://github.com/cobragt2000/spider_farmer_bridge/releases) into your
`config/custom_components/`, then restart Home Assistant and add the integration as above.

## The dashboard cards install themselves

The Lovelace cards are bundled with the integration and register automatically — there's **no
separate card download and no Lovelace resource step**. Just add the card to a view. See
**[[Dashboard card]]**.

The **Grow Alerts** automation blueprint also installs itself (into
`config/blueprints/automation/spider_farmer/`) on startup — see **[[Alerts blueprint]]**.

## Next step

Entities only appear once the controllers reach the proxy. Continue to
**[[Connecting the devices]]**.

---

> ⚠️ **Firmware note:** device firmware updates can change the protocol and break things, and
> usually can't be rolled back. Before letting a device update, check **[[Firmware
> compatibility]]**.
