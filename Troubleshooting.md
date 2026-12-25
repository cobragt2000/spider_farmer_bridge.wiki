<div align="center">

# 🩺 Troubleshooting

**Common issues, fixes, and known behaviors for Spider Farmer Bridge.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Installation](https://img.shields.io/badge/⚙️_Install-0969da?style=for-the-badge)](Installation)
[![Connecting the devices](https://img.shields.io/badge/📡_Connect-8250df?style=for-the-badge)](Connecting%20the%20devices)
[![Configuration](https://img.shields.io/badge/⚙️_Config-cf222e?style=for-the-badge)](Configuration)

---
</div>

> [!TIP]
> **Quick Summary:** Most setup problems are traffic-routing related. Check Wi-Fi signal strength, verify device control is enabled, and review the integration logs. The WiFi Signal sensor (`sensor.sf_<panel>_wifi_signal`) shows current RSSI in dBm.

---

## Common issues

### Devices show "offline" in the SF app but entities appear in HA

This is **expected**. The proxy relays to the real cloud, so the SF app may show slightly stale status. Your HA entities reflect the latest status frame.

### Entities appear but don't update

Check that the controller's Wi-Fi signal is strong enough. Weak signals cause dropped connections and stale data. The **WiFi Signal** sensor (`sensor.sf_<panel>_wifi_signal`) shows current RSSI in dBm.

### Device control doesn't work

Make sure **Allow device control** is enabled in **Configure → Settings**. Without this, the integration only reads status — it won't send commands back.

### AI Climate learning isn't starting

1. Check that **Enable adaptive climate (AI)** is on under **Configure → Settings**.
2. If you picked controllers under **Adaptive climate panels**, check that this panel is one of them.
3. Check that the panel reports humidity (required for learning).
4. Wait — the model needs several device on/off cycles before showing meaningful confidence.

### Time-lapse captures aren't happening

1. Verify the camera entity exists and is accessible.
2. Check the storage folder path — it must not be under `/www`.
3. Look for errors in the integration log.
4. The capture **resumes its own session** after a HA reboot, so restarts shouldn't break continuity.

### Outlet schedules don't save

Changes are staged as you edit and committed as one atomic write when you press **Save**. If you navigate away without pressing Save, changes are discarded. Under the hood, the card calls `sf.apply_bundle`.

### Firmware update broke things

Firmware updates can change the protocol. Check **[Firmware compatibility](Firmware%20Compatibility)** for verified versions. To hold devices on a known-good firmware:

1. Use the Hotspot add-on's **`block_updates`** option (blackholes only the firmware-download host).
2. Or configure your router to block the firmware server.

### Can't sign in to the Spider Farmer account (or cloud features missing)

1. Cloud sign-in (**Configure → Spider Farmer account**) requires a Spider Farmer email account — the app's "Sign in with Google" button is not supported.
2. Sign in with your account password, or leave the password blank to have a one-time login code emailed to your account address.
3. The cloud features — pulling app outlet names and firmware-update checks — only work while signed in.
4. If the session stops working (for example after another login elsewhere invalidates it), sign in again under **Configure → Spider Farmer account** in [Configuration](Configuration).

---

## Diagnostic checklist

> [!NOTE]
> If entities still don't appear after checking the above:

1. **Verify the proxy is listening** — confirm the integration is listening on its configured **listen port** (e.g. `:8000`), *not* `:8883` (the MQTT broker add-on owns `:8883` on the HA host; the devices still dial `:8883`, and your redirect or the hotspot forwards that to the proxy's port)
2. **Check Wi-Fi clients** — confirm controllers are joined to the hotspot (or router redirect is active)
3. **Review integration logs** — look for connection errors or frame parsing warnings
4. **Test with a single controller** — isolate to one device to rule out multi-device conflicts
5. **Restart the integration** — sometimes a clean reload fixes stale connections

---

<div align="center">

---

**[← Configuration](Configuration)** · **[← Connecting the devices](Connecting%20the%20devices)** · **[← Installation](Installation)** · **[← Home](Home)**

</div>
