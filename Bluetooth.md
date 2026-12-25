<div align="center">

# 📶 Bluetooth

**Add a controller without the Spider Farmer app, and keep it connected when its Wi-Fi is down.**

[![Home](https://img.shields.io/badge/🏠_Home-2ea44f?style=for-the-badge)](Home)
[![Connecting the devices](https://img.shields.io/badge/📡_Connect-0969da?style=for-the-badge)](Connecting%20the%20devices)
[![Configuration](https://img.shields.io/badge/⚙️_Config-8250df?style=for-the-badge)](Configuration)
[![Troubleshooting](https://img.shields.io/badge/🩺_Support-cf222e?style=for-the-badge)](Troubleshooting)

---
</div>

> [!NOTE]
> Needs version **4.6.0** or newer. Bluetooth is optional.

---

## What you need

To use Bluetooth with this integration, you need Home Assistant's **Bluetooth** integration set up with something that can connect to devices within range of your gear — either a built-in or USB Bluetooth adapter, or a Bluetooth proxy that allows active connections. The bridge shares the connection with everything else in Home Assistant. Without Bluetooth, nothing changes and the integration works just fine over Wi-Fi alone.

> [!WARNING]
> **Home Assistant in a virtual machine with a USB Bluetooth stick?** Use a Bluetooth proxy instead. On one VMware system the stick stopped responding while a device was connected: all Zigbee devices dropped out, and once the whole virtual machine crashed.

Before you start adding devices over Bluetooth, make sure:

- The bridge is already set up in Home Assistant.
- The controller you want to add is powered on and within Bluetooth range.
- The Spider Farmer app is closed — a device only accepts one Bluetooth connection at a time, so the app will block Home Assistant from reaching it.

---

## Add a new device

A controller that is new to Home Assistant and has no Wi-Fi yet will show up by itself under **Discovered** on **Settings → Devices & services**, within a minute or two. Here is how to add it:

1. Go to **Settings → Devices & services**.
2. Under **Discovered**, press **Add** on the controller you want to set up.
3. Enter the name and password of the Wi-Fi network that leads to the bridge (it must be a 2.4 GHz network). The form tells you whether the device joined and reached the bridge.
4. Wait — connecting and joining can take up to three minutes.
5. Once done, the form confirms whether the device is connected to the bridge, and its entities appear within a minute.

The Wi-Fi password goes to the device only and is not saved anywhere in Home Assistant. If you press **Ignore** instead, that hides a device that is not yours from the discovered list.

Discovered works even without the backup connection switch turned on.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_01.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_01.png" width="250"></a><br><sub><b>Discovered</b> — a controller that is new to Home Assistant</sub></td>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_02.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_02.png" width="330"></a><br><sub><b>Add</b> — enter your Wi-Fi, or choose Bluetooth only</sub></td>
</tr>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_03.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_03.png" width="330"></a><br><sub><b>Done</b> — it joined and reached the bridge</sub></td>
</tr>
</table>

</div>

---

## Add a device Home Assistant already knows

A device that Home Assistant already knows about will not appear under **Discovered**. To add one over Bluetooth, open **Configure → Add a device over Bluetooth** (the last entry in the menu). That list shows every controller within reach that is not currently connected to the bridge. Pick the controller and enter the Wi-Fi name and password as described above.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_04.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_04.png" width="300"></a><br><sub><b>Configure</b> — the last entry adds a device</sub></td>
</tr>
</table>

</div>

---

## Backup connection

You can turn on a backup so that devices keep working even when their Wi-Fi drops. Go to **Configure → Settings** and tick **"Use Bluetooth when Wi-Fi is down"** near the top, then press **Submit**. This switch is off by default.

When it is on, any device that has been without its Wi-Fi connection for a minute (after a restart of Home Assistant: about four minutes) will be connected over Bluetooth instead. It keeps reporting data and taking commands. When its Wi-Fi comes back, it switches over by itself. Meanwhile the cards show a blue Bluetooth sign in their header; with the connection info on, the tent card also shows blue signal bars: how strong Bluetooth was when the device connected.

Note: without a Bluetooth adapter or proxy available to Home Assistant, this switch cannot be turned on. Also, while the backup connection is in use, the Spider Farmer app will not be able to reach that device over Bluetooth, since a device only accepts one Bluetooth connection at a time.

<div align="center">

<table>
<tr>
<td align="center" valign="top"><a href="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_05.png" target="_blank" rel="noopener"><img src="https://raw.githubusercontent.com/cobragt2000/spider_farmer_bridge/main/docs/images/Bluetooth_05.png" width="300"></a><br><sub><b>Settings</b> — the switch for the backup connection</sub></td>
</tr>
</table>

</div>

---

## Bluetooth only, without Wi-Fi

Home Assistant can use a controller over Bluetooth alone, like the Spider Farmer app does. It needs no Wi-Fi, no router changes and no internet. This also works for a brand-new device.

1. Press **Add** on the controller under **Discovered**, or open **Configure → Add a device over Bluetooth**.
2. Switch on **Bluetooth only, without Wi-Fi** and leave the Wi-Fi fields empty.
3. Press **Submit**. The entities appear within a minute after the connection is made.

After a Home Assistant restart the device is connected again by itself. This does not depend on the backup connection switch.

- **Stay within range.** An adapter or proxy has to stay close enough to the device all the time.
- **Plan for a few devices only.** One adapter or proxy can hold just a few connections at a time, so Wi-Fi is the better choice for a larger setup.
- **To change to Wi-Fi later,** open **Configure → Add a device over Bluetooth** again and enter the Wi-Fi.

---

## If something does not work

- **Device not found:** Close the Spider Farmer app first. It holds the only Bluetooth connection a device accepts.
- **Device does not join even though the Wi-Fi details are correct:** Restart the device and try again.
- **Zigbee devices drop out, or Home Assistant crashes, when Bluetooth connects:** Seen on a VMware virtual machine where a USB Bluetooth stick shared a virtual USB controller with a Zigbee stick. Use a Bluetooth proxy instead of the stick, or turn the Bluetooth connections off.
- **Bridge is not reached after joining:** Check that this Wi-Fi network redirects the devices to the bridge (see [Connecting the devices](Connecting%20the%20devices)).

---

## Good to know

Tried on real devices so far: the display panel (firmware 3.23) was added this way, and moved to the backup connection and back to Wi-Fi by itself. Reports from other devices, and from brand-new ones that were never in the Spider Farmer app, are welcome.

---

<div align="center">

**[← Connecting the devices](Connecting%20the%20devices)** · **[Configuration →](Configuration)** · **[Troubleshooting →](Troubleshooting)** · **[← Home](Home)**

</div>
