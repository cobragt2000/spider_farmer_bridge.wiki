<div align="center">

# ❓ FAQ

**Frequently asked questions about Spider Farmer Bridge.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Installation](https://img.shields.io/badge/⚙️_Install-0969da?style=for-the-badge)](Installation)
[![Troubleshooting](https://img.shields.io/badge/🩺_Support-8250df?style=for-the-badge)](Troubleshooting)
[![Features & Backlog](https://img.shields.io/badge/📋_Backlog-cf222e?style=for-the-badge)](Features%20%26%20Backlog)

---
</div>

> [!TIP]
> **Quick Summary:** Common questions about cloud dependency, entity counts, firmware compatibility, and device control. See the linked pages for detailed answers.

---

## General questions

### Does this replace the Spider Farmer app?

**No.** Your devices keep working in the SF app exactly as before. The integration proxies the existing TLS connection — the phone app and HA run side by side.

### Does it work without internet?

**Yes.** Because everything is local, it keeps working if the internet drops. The proxy relays to the real cloud when available, but HA entities maintain the last known state.

### How many entities does a typical setup create?

A full setup with 3 panels, 2 power strips, SE lights, and soil probes can create **300+ entities**. See **[Entity ID scheme](Entity%20ID%20scheme)** for the naming convention.

### Can I control devices from HA?

**Yes, if enabled.** Go to **Configure → Settings** and turn on **Allow device control**. Without this, the integration only reads status.

---

## Technical questions

### Why does the integration use port 8000 instead of 8883?

The Mosquitto/MQTT broker add-on already binds `8883`. The proxy uses a different port (e.g. `8000`). Your router redirect forwards the devices' `8883` traffic to that port — the devices still dial `8883`; only the HA-side listener differs.

### Is the data encrypted?

**Yes.** The integration proxies the existing TLS connection between your devices and the Spider Farmer cloud. Traffic between devices and the proxy is still TLS-encrypted.

### Can I use this with multiple HA instances?

The integration is designed for a single HA instance. Multi-controller setups are supported (multiple panels under one integration), but not multiple HA hosts.

---

## Feature questions

### What's the AI Climate feature?

The AI Climate layer learns your tent's climate profile — how each device moves temperature, humidity, VPD, etc. It is **observe-only**: it watches your sensors and each device's on/off to learn how the room responds, and **never switches anything**. See **[AI Climate](AI%20Climate)** for the full spec.

### What devices are supported?

See **[Supported lights](Supported%20Lights)** for light fixtures, and the **[Home](Home)** page for the full hardware list (panels, power strips, SE-series lights, soil probes).

### What firmware versions are compatible?

See **[Firmware compatibility](Firmware%20Compatibility)** for verified versions and known issues.

---

<div align="center">

---

**[← Features & Backlog](Features%20%26%20Backlog)** · **[← Time-lapse](Time-lapse)** · **[← PPFD visualizer](PPFD%20Visualizer)** · **[← Home](Home)**

</div>
