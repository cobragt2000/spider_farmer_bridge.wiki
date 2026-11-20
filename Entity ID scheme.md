<div align="center">

# 🏷️ Entity ID Scheme

**Naming convention and structure for all Spider Farmer Bridge entities.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-0969da?style=for-the-badge)](Dashboard%20Card)
[![Supported lights](https://img.shields.io/badge/💡_Lights-8250df?style=for-the-badge)](Supported%20Lights)
[![FAQ](https://img.shields.io/badge/❓_FAQ-cf222e?style=for-the-badge)](FAQ)

---
</div>

> [!TIP]
> **Quick Summary:** Entity IDs follow the pattern `sf_<panel_mac>_<type>_<field>`. Panel MAC addresses are lowercase hex without colons. Types include `temp`, `humi`, `ppfd`, `co2`, `vpd`, `light`, `fan`, `blower`, `outlet`, `soil`, and more.

---

## Naming convention

All entities use the `sf` domain prefix:

```
sf_<panel_mac>_<type>_<field>
```

| Component | Format | Example |
|---|---|---|
| **Domain** | `sf` | `sensor.sf_dp1_temp_air` |
| **Panel MAC** | Lowercase hex, no colons | `dp1` = `f478...` → `sf_f478...` |
| **Type** | Short descriptor | `temp`, `humi`, `ppfd`, `co2`, `vpd`, `light`, `fan`, `blower`, `outlet`, `soil` |
| **Field** | Specific measurement | `air`, `leaf`, `brightness`, `speed`, `mode` |

---

## Entity types by category

### Sensors (read-only)

| Type | Example ID | Description |
|---|---|---|
| Temperature | `sensor.sf_<mac>_temp_air` | Air temperature |
| Temperature | `sensor.sf_<mac>_temp_leaf` | Leaf temperature |
| Humidity | `sensor.sf_<mac>_humi_air` | Air humidity |
| Humidity | `sensor.sf_<mac>_humi_leaf` | Leaf humidity |
| VPD | `sensor.sf_<mac>_vpd` | Vapor pressure deficit |
| CO₂ | `sensor.sf_<mac>_co2` | CO₂ concentration |
| PPFD | `sensor.sf_<mac>_ppfd` | Photosynthetic photon flux |
| WiFi Signal | `sensor.sf_<mac>_wifi_rssi` | Current RSSI in dBm |

### Controls

| Type | Example ID | Description |
|---|---|---|
| Light | `light.sf_<mac>_light_1` | Light on/off + brightness |
| Fan | `fan.sf_<mac>_fan_1` | Fan speed control |
| Blower | `fan.sf_<mac>_blower` | Blower speed control |
| Switch | `switch.sf_<mac>_outlet_<n>` | Power strip outlet |
| Select | `select.sf_<mac>_outlet_<n>_mode` | Outlet mode (Manual/Auto/Linked) |
| Number | `number.sf_<mac>_target_temp` | Target temperature |

### Text entities

| Type | Example ID | Description |
|---|---|---|
| Custom name | `text.sf_<mac>_outlet_<n>_name` | Custom outlet name |
| Schedule | `text.sf_<mac>_outlet_<n>_schedule` | Outlet schedule |

---

## Device nesting

- **Power strips** (AC5/AC10) are nested under their host panel automatically.
- **SE-series lights** in Linked mode sit top-level (not nested) — see **[Features & Backlog](Features%20%26%20Backlog)** for the nesting backlog item.
- **Environment sub-devices** are nested under their controller via `_relink_via_device`.

---

<div align="center">

---

**[← Supported lights](Supported%20Lights)** · **[← Firmware compatibility](Firmware%20Compatibility)** · **[← FAQ](FAQ)** · **[← Home](Home)**

</div>
