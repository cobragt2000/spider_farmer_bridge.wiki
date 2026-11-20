<div align="center">

# 📡 Connecting the Devices

**Route your Spider Farmer controllers' traffic to Home Assistant — three paths.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Installation](https://img.shields.io/badge/⚙️_Install-0969da?style=for-the-badge)](Installation)
[![Configuration](https://img.shields.io/badge/⚙️_Config-8250df?style=for-the-badge)](Configuration)
[![Troubleshooting](https://img.shields.io/badge/🩺_Support-cf222e?style=for-the-badge)](Troubleshooting)

---
</div>

> [!TIP]
> **Quick Summary:** Three paths to route device traffic to HA: (A) Wi-Fi Hotspot add-on — easiest, no router config needed, (B) Router NAT redirect — for advanced users with compatible routers, (C) OpenWrt / travel-router — portable option. All three use the same proxy and DNS override mechanism.

---

## How it works

All three paths share the same underlying mechanism:

```mermaid
flowchart LR
    A[📱 SF Phone App] --> B[☁️ SF Cloud]
    C[🌡️ GGS Controller] --> D[📡 Local DNS Override]
    D --> E[🔄 Bridge Proxy on HA]
    E --> B
    B --> E
    E --> F[🏠 HA Entities]
    F --> G[🖥️ Dashboard Card]
    style A fill:#0969da,color:#fff,stroke:none
    style C fill:#0969da,color:#fff,stroke:none
    style E fill:#2ea44f,color:#fff,stroke:none
    style F fill:#2ea44f,color:#fff,stroke:none
    style G fill:#8250df,color:#fff,stroke:none
    style B fill:#6e4b8e,color:#fff,stroke:none
```

The proxy relays to the real cloud so the phone app keeps working. Your devices still dial `8883`; only the HA-side listener differs.

---

## Option A — Wi-Fi Hotspot add-on (no router config)

The **Spider Farmer Hotspot** add-on (shipped from this same repo) turns your HA host into a small Wi-Fi access point the controllers join directly. It runs a local DNS override so `sf.mqtt.spider-farmer.com` resolves to your host's proxy, and the integration relays to the real cloud so the phone app keeps working. **Nothing changes on your router** — this is the easiest path, and the right one if your router can't do NAT/DNS overrides.

**Needs:** Home Assistant OS / Supervised, a wired uplink, and a **dedicated 2.4 GHz Wi-Fi radio** for the AP (a Pi's built-in Wi-Fi or a USB dongle).

1. Add this repo to the **Add-on Store**: **Settings → Add-ons → Add-on Store → ⋮ → Repositories** → the same repo URL you used in Marketplace. (HA installs *integrations* and *add-ons* from separate stores, so you add the URL in both — same repo.)
2. Install the **Spider Farmer Hotspot** add-on, set an **SSID / password**, and start it.
3. Pair each controller to the hotspot with the Spider Farmer app (hold the controller's mode button ~5 s to enter pairing).

The add-on's **status page** lists every connected controller with its signal, link speed, and lease, so you can confirm the gear joined at a glance. Full steps are in the add-on's `DOCS.md`.

> [!NOTE]
> **Firmware updates:** controllers can still download OTA updates while on the AP. To **hold** them on a known-good firmware, turn on the add-on's **`block_updates`** option — it blackholes only the firmware-download host; MQTT/control and time sync keep working. (See **[Firmware compatibility](Firmware%20Compatibility)** for why that matters.)

---

## Option B — Router NAT redirect

> [!NOTE]
> Your router must support NAT/DNS override rules. Compatible routers include pfSense, OPNsense, OpenWrt, UniFi, and many others.

Configure your router to:
1. **NAT-redirect** outbound `TCP 8883` from your controllers' IPs to your HA host's IP and the proxy listen port (e.g. `8000`).
2. **DNS override** `sf.mqtt.spider-farmer.com` to resolve to your HA host's IP.

The devices still dial `8883`; the router forwards that traffic to your HA proxy. The phone app works normally through the real cloud.

---

## Option C — OpenWrt / travel-router redirect

Similar to Option B but using a dedicated OpenWrt or travel router as an intermediate AP. The controllers join the travel router's Wi-Fi, and the router performs the NAT/DNS redirect to your HA host. This is useful when:
- Your main router can't do NAT/DNS overrides
- You want a portable, repeatable setup
- You need multiple HA hosts sharing one router

---

## Comparison

| Method | Router config needed | Hardware needed | Best for |
|---|---|---|---|
| **A — Hotspot add-on** | ❌ No | HA host with 2.4 GHz radio | Easiest setup, HAOS/Supervised |
| **B — Router redirect** | ✅ Yes | Compatible router | Existing router with NAT/DNS support |
| **C — Travel router** | ✅ Yes (on travel router) | OpenWrt/travel router | Portable, multi-host setups |

---

<div align="center">

---

**[← Installation](Installation)** · **[Configuration →](Configuration)** · **[Troubleshooting →](Troubleshooting)** · **[← Home](Home)**

</div>
