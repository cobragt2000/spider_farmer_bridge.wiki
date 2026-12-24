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
> **Quick Summary:** Common questions about cloud dependency, entity counts, firmware compatibility, cloud-account sign-in, and device control. See the linked pages for detailed answers.

---

## General questions

### Does this replace the Spider Farmer app?

**No.** Your devices keep working in the SF app exactly as before. The integration proxies the existing TLS connection — the phone app and HA run side by side.

### Does it work without internet?

**Yes.** Because everything is local, it keeps working if the internet drops. The proxy relays to the real cloud when available, but HA entities maintain the last known state.

### How many entities does a typical setup create?

A full setup with 1 panel, 2 power strips, SE lights, and soil probes can create **300+ entities**. See **[Entity ID scheme](Entity%20ID%20scheme)** for the naming convention.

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

## Cloud account

### Can I pull my app's outlet names into Home Assistant?

**Yes.** Sign in under **Configure → Spider Farmer account** with your account email and either your password or a one-time login code Spider Farmer emails you. The custom outlet names you set in the Spider Farmer app are pulled into Home Assistant, but a name you set yourself in Home Assistant always takes precedence. Signing in also enables firmware-update checks. See [Configuration](Configuration).

### Can I sign in with a Google account?

**No.** Cloud sign-in supports Spider Farmer email accounts only (email with a password or a one-time code). The app's "Sign in with Google" button is not supported, because that sign-in is tied to the Spider Farmer app and cannot be performed from Home Assistant. A Gmail *address* is fine as your account email — that's just a normal email-and-password account. If you actually sign in to the app with the Google button, move your devices to an email/password Spider Farmer account to use the cloud features.

### Does it tell me when firmware updates are available?

**Yes, while signed in to your Spider Farmer account.** Each controller gets a standard Home Assistant Update entity on its device page, and from version 4.4.10 a notice also appears on Home Assistant's main **Settings** page when newer firmware is available, with no automation needed. It is report-only — firmware is installed from the Spider Farmer app. See **[Firmware compatibility](Firmware%20Compatibility)**.

---

<div align="center">

---

**[← Features & Backlog](Features%20%26%20Backlog)** · **[← Time-lapse](Time-lapse)** · **[← PPFD visualizer](PPFD%20Visualizer)** · **[← Home](Home)**

</div>
