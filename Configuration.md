<div align="center">

# ⚙️ Configuration

**Integration options, AP backends, status dashboard, and first-time pairing.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Connecting the devices](https://img.shields.io/badge/📡_Connect-0969da?style=for-the-badge)](Connecting%20the%20devices)
[![Dashboard card](https://img.shields.io/badge/🖥️_Card-8250df?style=for-the-badge)](Dashboard%20Card)
[![Troubleshooting](https://img.shields.io/badge/🩺_Support-cf222e?style=for-the-badge)](Troubleshooting)

---
</div>

> [!TIP]
> **Quick Summary:** The integration has a handful of options behind the gear icon. The AP backend defaults to `auto` (works for most setups). First-time pairing involves creating the hotspot, putting the controller in pairing mode, and selecting the hotspot in the SF app.

---

## AP backends explained

| Backend | What it does | When to use |
|---|---|---|
| `auto` *(default)* | Uses NetworkManager if running, else hostapd. | Leave this unless you hit trouble. |
| `nmcli` | NetworkManager creates the AP connection (mode `ap`, static IP). Our dnsmasq still does DHCP + DNS override. | HAOS/Supervised — coexists with the NM that already runs there. |
| `hostapd` | Raw hostapd owns the radio directly. | When NM isn't present, or you've already freed the interface from it. |

---

## Status dashboard

The add-on has a Web UI (the **Open Web UI** button on the add-on page). It shows:

- AP settings and DNS redirect target
- Whether the Bridge proxy is **listening on :8883**
- A live table of **Wi-Fi clients** currently joined (name / IP / MAC / lease)

---

## First-time pairing

1. Install and start the add-on; confirm the `SF-Bridge` network appears.
2. Put the GGS controller into pairing mode: **hold the mode button ~5 seconds** until it advertises for setup.
3. In the **Spider Farmer phone app**, add/pair the device and, when it asks which Wi-Fi network to join, choose the **`SF-Bridge`** hotspot (enter the password you set).
4. The controller joins the hotspot, resolves the cloud endpoint to your local proxy, and the integration's entities come to life.

> [!NOTE]
> The controller must join the `SF-Bridge` hotspot for the DNS override to work. The proxy relays to the real cloud so the phone app keeps working normally.

---

## Settings overview

> [!NOTE]
> Settings are accessed via the integration's gear icon in **Settings → Devices & Services → Spider Farmer Bridge → Configure**. Key options include:
> - **Allow device control** — enables command injection back to devices (required for AI Climate, outlet schedules, and manual control)
> - **Adaptive climate (AI)** — enables the AI climate learning layer
> - **AP backend** — see table above
> - **Listen port** — default port for the proxy listener (not 8883)

---

<div align="center">

---

**[← Connecting the devices](Connecting%20the%20devices)** · **[Dashboard card →](Dashboard%20Card)** · **[Troubleshooting →](Troubleshooting)** · **[← Installation](Installation)**

</div>
