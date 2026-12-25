<div align="center">

# 📡 Connecting the Devices

**Route your Spider Farmer controllers' traffic to Home Assistant — four paths, plus Bluetooth.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Installation](https://img.shields.io/badge/⚙️_Install-0969da?style=for-the-badge)](Installation)
[![Configuration](https://img.shields.io/badge/⚙️_Config-8250df?style=for-the-badge)](Configuration)
[![Troubleshooting](https://img.shields.io/badge/🩺_Support-cf222e?style=for-the-badge)](Troubleshooting)

---
</div>

> [!TIP]
> **Quick Summary:** Four paths to route device traffic to HA: (A) Wi-Fi Hotspot add-on — easiest, no router config needed, (B) Router NAT redirect — for advanced users with compatible routers, (C) OpenWrt / travel-router — portable option, (D) AdGuard Home DNS rewrite — HA add-on does the DNS rewrite, no extra hardware (needs the proxy on 8883). All four use the same proxy and DNS override mechanism. (E) Bluetooth only works without any Wi-Fi.

---

## How it works

All four paths share the same underlying mechanism:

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
3. Pair each controller to the hotspot with the Spider Farmer app (hold the controller's mode button ~5 s to enter pairing), or without the app [over Bluetooth](Bluetooth).

The add-on's **status page** lists every connected controller with its signal, link speed, and lease, so you can confirm the gear joined at a glance. Full steps are in the add-on's `DOCS.md`.

<div align="center">

<a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Hotspot_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Hotspot_01.png" width="820"></a><br>
<sub>The add-on's status page — SSID, the DNS redirect, proxy state, and every joined controller with its signal, link speed &amp; lease (MACs redacted).</sub>

</div>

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

> [!WARNING]
> **Same subnet? Enable Masquerade / SNAT on the rule.** If the controllers and the HA host sit on the **same subnet**, a destination-NAT-only redirect breaks: HA replies *directly* to the device from its own IP instead of the cloud IP the device dialed, the device drops the reply, the TCP handshake never completes, and the proxy log stays silent **even though the rule's hit counter climbs**. Turn on the rule's **Masquerade / SNAT / NAT reflection** option so replies go back through the router. (pfSense: NAT reflection + associated outbound NAT; UniFi/others: tick Masquerade on the NAT rule.) Putting the controllers on their own VLAN avoids this, as does Option A.

> [!IMPORTANT]
> **A DNS override by itself is not enough — the most common setup mistake.** Pointing `sf.mqtt.spider-farmer.com` at the HA host only changes *where* the device connects, not *which port*: it still dials `8883` while the proxy listens on `8000`, so the connection lands on a port nothing is proxying and the device stays offline. You also need the **port redirect `8883 → 8000`**, and the DNS record should point at **the router that performs the redirect**, not straight at HA — otherwise, on a flat LAN, the device talks to HA directly and the router never sees the traffic to redirect.

---

## Option C — OpenWrt / travel-router redirect

Similar to Option B but using a dedicated OpenWrt or travel router as an intermediate AP. The controllers join the travel router's Wi-Fi, and the router performs the NAT/DNS redirect to your HA host. This is useful when:
- Your main router can't do NAT/DNS overrides
- You want a portable, repeatable setup
- You need multiple HA hosts sharing one router

---

## Option D — AdGuard Home DNS rewrite

For routers that can't do NAT redirects or per-host DNS overrides (many ISP-supplied routers) but **can** hand out a custom DNS server over DHCP. The **AdGuard Home** add-on does the hostname rewrite and you point the LAN's DNS at HA — no dongle, no travel router, no config-file editing, all in the AdGuard GUI. It's the software equivalent of Option C's dnsmasq rewrite, using an HA-native add-on many people already run.

> [!IMPORTANT]
> **The proxy must listen on `8883`.** This rewrites DNS only, not ports: controllers dial `sf.mqtt.spider-farmer.com:8883` and must land on the proxy directly. Set the integration's listen port to `8883` (**gear → Configure → Settings**). This only works if nothing else on the HA host owns `8883` — in particular you **cannot** also run the Mosquitto / MQTT broker add-on (it binds `8883`). If you need Mosquitto on `8883`, use Option A/B/C (they redirect `8883 → 8000`).

1. Install the **AdGuard Home** add-on and start it.
2. **AdGuard → Filters → DNS rewrites → Add**: domain `sf.mqtt.spider-farmer.com`, answer = your HA host's IP (a single-host rewrite is enough).
3. Set the integration's listen port to `8883`.
4. In the router's **DHCP settings**, set the DNS server it hands out to your HA host's IP. Give HA a static IP / DHCP reservation first; if the router allows a secondary DNS, add a public resolver like `1.1.1.1` as fallback (otherwise all LAN DNS stops if HA is down).
5. Reboot / power-cycle a controller so it picks up HA as its DNS and re-resolves.
6. Verify: `nslookup sf.mqtt.spider-farmer.com` from a LAN client returns the HA IP, and the proxy log shows the controller connecting on `:8883`.

> [!NOTE]
> **Trade-offs:** this routes all LAN DNS through HA/AdGuard, so DNS depends on HA being up (set the secondary resolver), and AdGuard's filtering applies to every LAN device. A device that hardcodes its own DNS and ignores DHCP won't be caught — the GGS controllers honor DHCP DNS, so they're fine. Suits setups **without** the Mosquitto broker add-on.

---

## Option E — Bluetooth only

Home Assistant can use a controller over Bluetooth alone, like the Spider Farmer app does: no Wi-Fi, no router changes, no internet. Add the controller under **Discovered** and switch on **Bluetooth only, without Wi-Fi**. Requirements, steps and limits: [Bluetooth](Bluetooth).

---

## Symptom decoder

Run `tcpdump -i any -n port 8883 or port 8000` on the HA host while a controller retries — where it gets stuck tells you what to fix:

| What you see | What it means | Fix |
|---|---|---|
| **SYN → SYN/ACK → RST, no TLS** | DNAT without SNAT — HA replies from its own IP and the device drops it | Enable **masquerade / SNAT** on the redirect rule |
| **No `:8883` at all, only `:1883`** | The controller is reaching HA's MQTT broker directly — a leftover retry while the `8883` path never completes | Fix the `8883` redirect + masquerade first; the `:1883` noise stops once the real TLS session lands |
| **Nothing reaches HA** | DNS still points at HA on a flat LAN (device talks to HA directly), or the firewall rule / interface is wrong | Point DNS at the router doing the redirect, and recheck the rule |

---

## Comparison

| Method | Router config needed | Hardware needed | Best for |
|---|---|---|---|
| **A — Hotspot add-on** | ❌ No | HA host with 2.4 GHz radio | Easiest setup, HAOS/Supervised |
| **B — Router redirect** | ✅ Yes | Compatible router | Existing router with NAT/DNS support |
| **C — Travel router** | ✅ Yes (on travel router) | OpenWrt/travel router | Portable, multi-host setups |
| **D — AdGuard DNS rewrite** | ✅ DHCP custom DNS only | ❌ None (HA add-on) | ISP routers that can't NAT or override DNS (proxy on 8883, no Mosquitto) |
| **E — Bluetooth only** | ❌ No | Bluetooth adapter or proxy near the device | A few devices close to Home Assistant or a proxy |

---

<div align="center">

---

**[← Installation](Installation)** · **[Configuration →](Configuration)** · **[Troubleshooting →](Troubleshooting)** · **[← Home](Home)**

</div>
