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
> **Quick Summary:** The integration's own configuration options are accessed via Settings -> Devices & Services -> Spider Farmer Bridge -> Configure. There are five sections in the Configure menu: Settings, Device mappings, Migrate device, Adaptive climate (AI), and Climate zones.

---

## The Configure menu

| Section | What it does |
|---|---|
| Settings | The listen port, the upstream host / port, Allow device control (a live toggle), Preserve customizations & history on removal, and the diagnostic log toggle / path / retention. |
| Device mappings | View and edit every device's and soil probe's logical slot; entity IDs re-align on submit. |
| Migrate device | Hardware replacement with identity transfer (pick old and new; same type enforced; entity IDs, history, automations and the logical slot transfer to the replacement, and the old device is removed). |
| Adaptive climate (AI) | Turn learning on and, optionally, pick which panels learn (per-panel opt-in; leave it empty and every controller that reports humidity is learned). It is observe-only — it never actuates anything. |
| Climate zones | Group a panel with external Home Assistant devices (third-party smart plugs running a heater, humidifier, dehumidifier, cooler, fan or light) and give each one a role, so the adaptive-climate model can learn from climate gear outside the Spider Farmer ecosystem. |

---

## Key options

### Allow device control
Device control (Home Assistant -> device) is gated behind this checkbox, default OFF, and is toggleable live. With control off the integration is read-only and commands raise a visible error. It is required for outlet schedules, manual control, the Reboot button, and the AI learning layer (which needs to see device on/off).

### Preserve customizations & history on removal
Snapshots entity renames, icons, areas, and hidden/disabled flags to config/sf/preserved_registry.json — outside the integration folder, so it survives a full reinstall and restores automatically. Uncheck it for a clean removal that also purges the integration's recorder history and statistics.

### Diagnostic log
Options-toggled, daily-rotating with 1-30 day retention, written off the event loop and separate from Home Assistant's own log. You set the toggle, the path, and the retention here.

### Listen port
The proxy's listen port. Set it to something other than 8883 (for example 8000), because the Mosquitto / MQTT broker add-on already binds 8883 on the Home Assistant host.

---

## Hotspot add-on

The Spider Farmer Hotspot add-on (AP backends, first-time pairing, its status page) is configured in the add-on itself, not here. See the [Connecting the devices](Connecting%20the%20devices) page for that.

---

<div align="center">

---

**[← Connecting the devices](Connecting%20the%20devices)** · **[Dashboard card →](Dashboard%20Card)** · **[Troubleshooting →](Troubleshooting)** · **[← Installation](Installation)**

</div>