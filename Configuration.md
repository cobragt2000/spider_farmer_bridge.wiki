<div align="center">

# 🔧 Configuration

**Integration configuration options for Spider Farmer Bridge.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Connecting the devices](https://img.shields.io/badge/📡_Connect-0969da?style=for-the-badge)](Connecting%20the%20devices)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-8250df?style=for-the-badge)](Dashboard%20Card)
[![Troubleshooting](https://img.shields.io/badge/🩺_Troubleshooting-cf222e?style=for-the-badge)](Troubleshooting)

---
</div>

> [!TIP]
> **Quick Summary:** The integration's own configuration options are accessed via Settings -> Devices & Services -> Spider Farmer Bridge -> Configure. That menu holds eight sections: **Settings** (all the global options), **Device mappings**, **Device accessories**, **Migrate device**, **Replace soil probe**, **Adaptive climate (AI)**, **Climate zones** and **Spider Farmer account**. A few things — external sensor sources, smart control loops and per-card display options — are set from the dashboard card or services instead.

## The Configure menu

Open it from **Settings -> Devices & Services -> Spider Farmer Bridge -> Configure**. Home Assistant restricts an integration's configuration to administrators, so only admins can open it. The menu adapts to your setup: a section only appears when it applies (for example, **Replace soil probe** shows only when a soil probe is present).

| Section | What it does |
| --- | --- |
| **Settings** | One form holding all the global options — ports, control, learning, retention, logging. |
| **Device mappings** | View and edit each device's and soil probe's logical slot (e.g. `dp1`, `ps5`). |
| **Device accessories** | Per-device checkboxes for the accessories a controller actually reports (Light 1, Light 2, Fan). |
| **Migrate device** | Replace hardware while keeping identity, entity IDs, history and automations. |
| **Replace soil probe** | Swap a soil probe while keeping its slot, entity IDs and history. |
| **Adaptive climate (AI)** | Choose which panels are learned, per panel. |
| **Climate zones** | Group a panel with external Home Assistant devices and give each a role. |
| **Spider Farmer account** | Sign in to pull custom outlet names, enable firmware-update checks, import planting profiles. |

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_08.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_08.png" width="250"></a><br><sub><b>The Configure menu</b> — the sections shown adapt to your devices and version</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_09.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_09.png" width="250"></a><br><sub><b>Settings</b> — ports, device control, learning, keep-offline, block-cloud, diagnostic log</sub></td>
</tr>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_10.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_10.png" width="250"></a><br><sub><b>Device mappings</b> — each device &amp; soil probe's logical slot (drives entity IDs)</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_11.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_11.png" width="250"></a><br><sub><b>Migrate device</b> — replace hardware, keep entity IDs, history &amp; automations</sub></td>
</tr>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_12.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_12.png" width="250"></a><br><sub><b>Replace soil probe</b> — new probe inherits the old probe's slot &amp; history</sub></td>
<td></td>
</tr>
</table>

</div>

### Settings

A single form with every global option. Each field is documented in the [Settings form](#settings-form) section below.

### Device mappings

View and edit the logical slot assigned to each device and soil probe (e.g. `dp1`, `ps5`). Entity IDs re-align when you submit.

### Device accessories

Per-device checkboxes for the accessories a controller actually reports: **Light 1**, **Light 2**, **Fan**. Uncheck one to hide it and tear down its entities — useful for a phantom second light, or a fan-only setup. Older builds labelled this "Hide Light 2".

### Migrate device

Replace hardware while keeping identity: pick the old device and the new one (the same type is enforced). Entity IDs, history, automations and the logical slot transfer to the replacement, and the old device is removed.

### Replace soil probe

Swap a soil probe while keeping its slot: the new probe inherits the old probe's entity IDs and history, then the old probe is removed. Both probes must be on the same device and must have reported at least once.

### Adaptive climate (AI)

Choose which panels are learned, with per-panel opt-in. Leave the selection empty and every controller that reports humidity is learned. The learn on/off, store and retention settings themselves live in the [Settings form](#settings-form). This section is observe-only — it never actuates anything. See the [AI Climate](AI%20Climate) page.

### Climate zones

Group a panel with external Home Assistant devices — third-party smart plugs running a heater, humidifier, dehumidifier, cooler, fan or light — and give each a role, so the adaptive-climate model can learn from climate gear outside the Spider Farmer ecosystem. See the [AI Climate](AI%20Climate) page.

### Spider Farmer account

Sign in with your account email and a one-time login code to:

- pull the custom outlet names you set in the Spider Farmer app into Home Assistant;
- enable firmware-update checks;
- import your saved planting profiles (admins).

A name you set yourself in Home Assistant always wins. Only Spider Farmer accounts (email + one-time code) work; "Sign in with Google" accounts are not supported, because that sign-in is tied to the Spider Farmer app.

## Settings form

Every field in the **Settings** section, with its default and range.

### Listen port

Default **8000**. The proxy's MQTT listen port. Set it to something other than 8883 when the Mosquitto / MQTT broker add-on runs on the Home Assistant host, because that add-on already binds 8883. Some connection methods, such as the AdGuard DNS rewrite, require 8883 — only possible when no Mosquitto add-on is using it.

### Upstream host / port

The Spider Farmer cloud broker the proxy relays to: `sf.mqtt.spider-farmer.com` port `8883`. Read-only in the public build.

### Allow device control

Default **OFF**. Gates every Home Assistant -> device write, and is a live toggle. With control off the integration is read-only and commands raise a visible error. Required for outlet schedules, manual control, the Reboot button, and the AI learning layer (which needs to see devices switch on and off).

### Adaptive climate learning

- **Learn** — default **OFF**.
- **Store learning data** — default **OFF**.
- **Retention days** — default **0** (keep forever), range **0–3650**.

Observe-only. See the [AI Climate](AI%20Climate) page.

### Keep offline entities

Default **ON**. Keeps a device's entities when it goes offline instead of pruning them. Turn it off for a tidy registry that drops devices which disappear.

### Block cloud

Default **OFF**. When on, the bridge blocks the controller's own outbound connection to Spider Farmer's cloud, so it talks only to your proxy. Changing this reconnects every device. Use it to keep controllers fully local.

### Preserve customizations & history on removal

Default **ON**. Snapshots entity renames, icons, areas and hidden/disabled flags to `config/sf/preserved_registry.json` — outside the integration folder, so it survives a full reinstall and restores automatically. Uncheck it for a clean removal that also purges the integration's recorder history and statistics.

### Diagnostic log

- **Toggle** — default **OFF**.
- **Path** — default under `/config`.
- **Retention** — **1–30 days**, default **7**.

The log is daily-rotating, written off the event loop, and separate from Home Assistant's own log.

### Offline timeout

Default **30 seconds**, range **0–600**, step **5**. A device that sends no frame for this long is flagged offline. `0` disables offline detection.

## Configured outside the Configure menu

These are set from the dashboard card or by calling services, not in the Configure menu:

- **External sensor source** — service `sf.set_strip_sensor` (or the card): feed a controller's climate readings from an external Home Assistant temperature/humidity sensor instead of its own.
- **Smart control / outlet-environment loops** — services `sf.set_smart_control` and `sf.set_outlet_env` (or the card): drive an outlet from a target with deadband and minimum on/off times.
- **Per-card display options** — service `sf.set_card_option`, or each card's own settings.

See the [Dashboard card](Dashboard%20Card) page for the card side of this.

## Hotspot add-on

The Spider Farmer Hotspot add-on is configured in the add-on itself, not here. See the [Connecting the devices](Connecting%20the%20devices) page for that.

---

<div align="center">

---

**[← Connecting the devices](Connecting%20the%20devices)** · **[Dashboard card →](Dashboard%20Card)** · **[Troubleshooting →](Troubleshooting)** · **[← Installation](Installation)**

</div>