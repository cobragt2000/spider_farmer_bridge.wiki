<div align="center">

# 🏷️ Entity ID Scheme

**How the integration names Home Assistant entities.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-0969da?style=for-the-badge)](Dashboard%20Card)
[![Supported lights](https://img.shields.io/badge/💡_Lights-8250df?style=for-the-badge)](Supported%20Lights)
[![FAQ](https://img.shields.io/badge/❓_FAQ-cf222e?style=for-the-badge)](FAQ)

---
</div>

> [!TIP]
> **Quick Summary:** Entity IDs follow the pattern `<domain>.sf_<slot>_<field>`, where the slot is stable and the field describes the role.

---

## The pattern

The pattern is:

```
<domain>.sf_<slot>_<field>
```

- `<domain>` is the Home Assistant domain: `sensor`, `binary_sensor`, `switch`, `select`, `number`, `text`, `light`, `fan`, `button`, `update`.
- `sf` is the integration's fixed prefix.
- `<slot>` is the logical slot assigned first-seen and persisted.
- `<field>` is the role suffix for that entity.

---

## Slots

- Display Panels / controllers: `dp1`, `dp2`, ...
- AC5 / AC10 power strips: `ac5`, `ac10`
- S-Station: `st1`, ...
- Soil probes: `soil1`, `soil2`, ... (scoped per controller, so `sf_dp1_soil1` and `sf_dp2_soil1` are different probes)
- SE-series standalone light: its own slot, `se1`, ...

---

## Examples

| Entity ID | What it is |
|---|---|
| `sensor.sf_dp1_temperature` | air temperature on Display Panel 1 |
| `sensor.sf_dp1_humidity` | air humidity on Display Panel 1 |
| `sensor.sf_dp1_co2` | air CO2 on Display Panel 1 |
| `sensor.sf_dp1_vpd` | vapor pressure deficit on Display Panel 1 |
| `sensor.sf_dp1_ppfd` | photosynthetic photon flux density on Display Panel 1 |
| `light.sf_dp2_light_1` | Display Panel 2, light port 1 |
| `fan.sf_dp1_fan` | fan |
| `fan.sf_dp1_blower` | exhaust blower |
| `switch.sf_ac10_outlet_3` | AC10 strip, outlet 3 |
| `select.sf_ac10_outlet_3_mode` | outlet 3 mode: Manual / Time Slot / Cycle / Temperature / Humidity / CO2 / Drip Irrigation / Substrate Heating / Auto Refill (the last two need firmware 3.23) |
| `sensor.sf_dp1_soil2_moisture` | probe 2 on Display Panel 1 |
| `sensor.sf_dp1_soil2_temperature` | probe 2 temperature on Display Panel 1 |
| `sensor.sf_dp1_soil2_ec` | probe 2 electrical conductivity on Display Panel 1 |
| `sensor.sf_dp1_soil_avg_moisture` | per-device soil average across all probes on dp1 |
| `sensor.sf_se1_schedule` | SE light decoded schedule: period count as state, periods list as an attribute |
| `sensor.sf_dp1_firmware_version` | controller firmware |
| `sensor.sf_dp1_hardware_version` | controller hardware revision |
| `sensor.sf_dp1_uptime` | controller uptime |
| `sensor.sf_dp1_wifi_signal` | Wi-Fi RSSI in dBm |
| `button.sf_dp1_reboot` | reboots the controller |
| `sensor.sf_dp1_ai_confidence` | adaptive-climate learning confidence, 0-100 % |
| `number.sf_dp1_env_temp_day` | an environment day/night target |

<div align="center">

### These entities in Home Assistant

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_03.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_03.png" width="250"></a><br><sub><b>Sensors</b> — every reported reading is a <code>sensor.*</code> (climate, per-probe soil, VPD, firmware)</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_02.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_02.png" width="250"></a><br><sub><b>Controls</b> — each outlet is a <code>switch.*</code> with its own <code>select.*</code> mode (AC10 shown)</sub></td>
</tr>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_05.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_05.png" width="250"></a><br><sub><b>Device controls</b> — Blower, Fan, Heater, Humidifier &amp; lights as switch / number entities</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_07.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Integration_07.png" width="250"></a><br><sub><b>Diagnostic</b> — calibration offsets &amp; substrate as number / select entities</sub></td>
</tr>
</table>

</div>

---

## How it behaves

- **Role-based and slot-stable:** The entity ID stays the same when you swap hardware, so history, automations and dashboards keep working.
- **Display NAMES stay physical:** For example, "SF Display Panel A1B2"; the integration uses `has_entity_name`, so the full friendly name is "<device name> <entity>". Only the entity ID is slot-based.
- **Unique IDs are MAC / serial-based underneath:** Editing a slot never touches a device's identity or its history.
- **Slots (soil probes included) are editable in Configure -> Device mappings:** History follows the slot.
- **Evidence-based:** An entity appears only when the controller actually reports the matching block or field, so a partial setup shows exactly what it has and nothing more.
- **Where an accessory has both a read-only value sensor and a settable control for the same quantity**, the control's display name is suffixed `(set)` so the two are distinguishable in pickers. Both share the same field slug, so their entity IDs differ only in the domain. Mode controls are the exception: their IDs end in `_mode_set`, e.g. `select.sf_dp1_blower_mode_set`.

---

## Full reference

The complete list of every entity the integration creates — grouped by function, with each field suffix and description (including the metered S-Station's power and energy sensors) — is in [docs/ENTITIES.md](https://github.com/cobragt2000/spider_farmer_bridge/blob/main/docs/ENTITIES.md) in the repository.

---

<div align="center">

**[← Supported lights](Supported%20Lights)** · **[← Firmware compatibility](Firmware%20Compatibility)** · **[← FAQ](FAQ)** · **[← Home](Home)**

</div>