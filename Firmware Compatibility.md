<div align="center">

# 🔧 Firmware Compatibility

**Device firmware versions verified against Spider Farmer Bridge.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Entity ID scheme](https://img.shields.io/badge/🏷️_Entity%20IDs-0969da?style=for-the-badge)](Entity%20ID%20scheme)
[![Supported lights](https://img.shields.io/badge/💡_Lights-8250df?style=for-the-badge)](Supported%20Lights)
[![Troubleshooting](https://img.shields.io/badge/🩺_Support-cf222e?style=for-the-badge)](Troubleshooting)

---
</div>

> [!TIP]
> **Quick Summary:** The bridge speaks the devices' own cloud protocol, so it isn't tied to one firmware build — but these are the versions it has been **verified against**. Each device reports its firmware in the Spider Farmer app under the device's **Device info / About** screen. Before updating, check this table for the known-working version.

---

## Verified firmware

| Device | Hardware rev | Current firmware | Older known firmware |
|---|---|---|---|
| **Display controller** (DP-series, e.g. the panel controllers) | 2.x | **3.20** | 3.14 |
| **Power Strip AC5** | S-ZC5 | **3.14** | — |
| **Power Strip AC10** | S-ZC10 | **3.14** | — |
| **SE-series light** (SE 4500) | S-TG-A | **1.7** | — |
| **S-Station** (single outlet) | US-110 | **1.12** | 1.9 |

> [!WARNING]
> **Be cautious about updating firmware.** The bridge is validated against the versions in the table above. Device firmware updates can change the protocol in ways that break tile state, hide accessories, or stop a device from being controlled — and the device firmware generally **can't be rolled back**. Before you let a device update its firmware, check this table for the known-working version. If a device is offering a newer firmware that isn't listed here as verified, hold off and first [open a GitHub request](https://github.com/cobragt2000/spider_farmer_bridge/issues) with the device model and the new firmware version, so support can be confirmed (or added) before you commit to the upgrade.

> [!NOTE]
> If a device on a firmware **not** in the table misbehaves, please [open an issue](https://github.com/cobragt2000/spider_farmer_bridge/issues) with the device model and its firmware version so the list can be kept current.

---

## Firmware update checks

Signing in to your Spider Farmer account (see the [Configuration](Configuration) page) enables firmware-update checks: each controller then gets a standard Home Assistant **Update** entity — shown under **Settings -> Updates** and on the device page — that reports when the Spider Farmer cloud offers newer firmware for it. The installed version is read from the controller itself; the latest version comes from the Spider Farmer cloud.

This is report-only: it tells you an update exists but never downloads or installs firmware — install from the Spider Farmer app, and heed the update caution above (or use the hotspot add-on's **`block_updates`** option to hold a controller on its current firmware). Cloud sign-in needs a Spider Farmer account (email + a one-time login code); accounts that sign in with Google are not supported.

---

## Holding firmware versions

The hotspot add-on's **`block_updates`** option can hold your controllers on their current firmware — see **[Connecting the devices](Connecting%20the%20devices)**.

---

## Planned firmware features (backlogged)

> [!NOTE]
> **Passive firmware catalog** — record every `ota` {model, ver, url, len, md5} the bridge witnesses into `firmware_catalog.json`. Grows as updates happen; the only reliable "what's available" we can get.

Planned related features:

| Feature | Status | Notes |
|---|---|---|
| **Firmware version sensor + `update` entity** | ✅ Shipped | Shipped as a cloud check — installed = device firmware; latest from the Spider Farmer cloud while signed in; report-only. See Firmware update checks above. |
| **Flash/rollback action** | 🔵 Backlogged | Opt-in, gated + warned. Injects `ota` command to flash any catalogued version. Real brick risk — behind allow-control + explicit confirmation. |

---

<div align="center">

---

**[← AI Climate](AI%20Climate)** · **[← FAQ](FAQ)** · **[← Features & Backlog](Features%20%26%20Backlog)** · **[← Home](Home)**

</div>
