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
> **Quick Summary:** The integration's own configuration options are accessed via Settings -> Devices & Services -> Spider Farmer Bridge -> Configure. There are eight sections in the Configure menu: Settings, Device mappings, Device accessories, Migrate device, Replace soil probe, Adaptive climate (AI), Climate zones, and Spider Farmer account.

---

## The Configure menu

| Section | What it does |
|---|---|
| Settings | The listen port, the upstream host / port, Allow device control (a live toggle), Preserve customizations & history on removal, and the diagnostic log toggle / path / retention. |
| Device mappings | View and edit every device's and soil probe's logical slot; entity IDs re-align on submit. |
| Migrate device | Hardware replacement with identity transfer (pick old and new; same type enforced; entity IDs, history, automations and the logical slot transfer to the replacement, and the old device is removed). |
| Adaptive climate (AI) | Turn learning on and, optionally, pick which panels learn (per-panel opt-in; leave it empty and every controller that reports humidity is learned). It is observe-only — it never actuates anything. |
| Climate zones | Group a panel with external Home Assistant devices (third-party smart plugs running a heater, humidifier, dehumidifier, cooler, fan or light) and give each one a role, so the adaptive-climate model can learn from climate gear outside the Spider Farmer ecosystem. |
| Spider Farmer account | Sign in with your account email and a one-time login code to pull your app's custom outlet names into Home Assistant and enable firmware-update checks; Google-login accounts are not supported. |
| Device accessories | Per-device checkboxes for the accessories a controller actually reports (Light 1, Light 2, Fan). Uncheck one to hide it and tear down its entities — handy for a phantom second light, or a fan-only setup. |
| Replace soil probe | Swap a soil probe while keeping its slot: the new probe takes the old probe's entity IDs and history, then the old probe is removed. Both must be on the same device and have reported at least once. |

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_09.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_09.png" width="250"></a><br><sub><b>Settings</b> — device control, keep-offline, block-cloud, preserve history, diagnostic log</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_10.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_10.png" width="250"></a><br><sub><b>Device mappings</b> — every device &amp; soil probe's logical slot (drives entity IDs)</sub></td>
</tr>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_11.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_11.png" width="250"></a><br><sub><b>Migrate device</b> — replace hardware, keep entity IDs, history &amp; automations</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_12.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_12.png" width="250"></a><br><sub><b>Replace soil probe</b> — new probe inherits the old probe's slot &amp; history</sub></td>
</tr>
</table>

</div>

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

### Spider Farmer account (cloud)
Sign in with your Spider Farmer account email and the one-time login code Spider Farmer emails you. Signing in pulls the custom outlet names you set in the Spider Farmer app into Home Assistant and applies them to your outlet switches — a name you have set yourself in Home Assistant always takes precedence, the cloud only names outlets you have not named, and it reverts its own names if you sign out. Signing in also enables firmware-update checks: a standard Home Assistant Update entity per controller shows when newer firmware is available. It is report-only — it never downloads or installs firmware, which is installed from the Spider Farmer app. Only Spider Farmer accounts (an email address plus a one-time login code) are supported; accounts that sign in with Google are not, because that sign-in is tied to the Spider Farmer app. If you use a Google account, move your devices to an email/password Spider Farmer account to use these cloud features.

---

## Hotspot add-on

The Spider Farmer Hotspot add-on (AP backends, first-time pairing, its status page) is configured in the add-on itself, not here. See the [Connecting the devices](Connecting%20the%20devices) page for that.

---

<div align="center">

---

**[← Connecting the devices](Connecting%20the%20devices)** · **[Dashboard card →](Dashboard%20Card)** · **[Troubleshooting →](Troubleshooting)** · **[← Installation](Installation)**

</div>