# Connecting the devices

The integration is a **local proxy**: your GGS controllers must reach *it* instead of the
Spider Farmer cloud. Pick **one** of the options below — you don't need more than one. The
devices keep working in the Spider Farmer app the whole time; the proxy still relays to the
real cloud.

**The golden rule:** the devices always dial **`TCP 8883`**, but the proxy listens on a
**different port** (e.g. `8000`) because the MQTT broker add-on owns `8883` on the HA host. So
every method below has to do **two** things — send the device to the HA host **and** redirect
`8883 → 8000`. Changing only the DNS (where it connects) without redirecting the port is the
single most common reason the devices stay "offline."

---

## Option A — Wi-Fi Hotspot add-on (no router config)

The **Spider Farmer Hotspot** add-on (shipped from this same repo) turns your HA host into a
small Wi-Fi access point the controllers join directly. It runs a local DNS override so
`sf.mqtt.spider-farmer.com` resolves to this host's proxy, and the integration relays on to the
real cloud so the phone app keeps working. **Nothing changes on your router** — this is the
easiest path, and the right one if your router can't do NAT/DNS overrides.

**Needs:** Home Assistant OS / Supervised, a wired uplink, and a **dedicated 2.4 GHz Wi-Fi
radio** for the AP (a Pi's built-in Wi-Fi or a USB dongle).

1. Add this repo to the **Add-on Store**: **Settings → Add-ons → Add-on Store → ⋮ →
   Repositories** → the same repo URL you used in Marketplace. (HA installs *integrations* and
   *add-ons* from separate stores, so you add the URL in both — same repo.)
2. Install the **Spider Farmer Hotspot** add-on, set an **SSID / password**, and start it.
3. Pair each controller to the hotspot with the Spider Farmer app (hold the controller's mode
   button ~5 s to enter pairing).

The add-on's **status page** lists every connected controller with its signal, link speed, and
lease, so you can confirm the gear joined at a glance. Full steps are in the add-on's `DOCS.md`.

**Firmware updates:** controllers can still download OTA updates while on the AP. To **hold**
them on a known-good firmware, turn on the add-on's **`block_updates`** option — it blackholes
only the firmware-download host; MQTT/control and time sync keep working. (See **[[Firmware
compatibility]]** for why that matters.)

---

## Option B — Router NAT redirect (pfSense / OPNsense / UniFi)

A port-forward on the devices' interface: **match** destination `any:8883` from the GGS devices,
**redirect** to the HA host on the integration's listen port (e.g. `8000`). Devices reconnect
within seconds; no device-side changes. Needs a router that supports NAT/DNS overrides — most
consumer routers don't, which is what Option A is for.

**Checklist:**

- **Match destination port `8883`** (what the devices dial); the **translated/redirect port** is
  the proxy's listen port (e.g. `8000`). Don't put `8000` in the destination-port field — the
  devices never send there, so the rule would match nothing.
- **Source port = Any** (clients use random ephemeral ports).
- **Same subnet as HA? Enable Masquerade / SNAT (NAT reflection) on the rule.** With a
  destination-NAT-only redirect on a flat LAN, the HA host replies *directly* from its own IP
  instead of the cloud IP the device dialed, and the device drops the reply — the handshake
  never completes and the proxy log stays silent even though the rule's hit counter climbs.
  Masquerade/SNAT forces replies back through the router. (pfSense: NAT reflection + associated
  outbound NAT; UniFi/others: tick Masquerade.) Putting the devices on their own VLAN avoids
  this too.

> **A DNS override by itself is not enough.** Pointing `sf.mqtt.spider-farmer.com` at the HA
> host only changes *where* the device connects, not *which port* — it still dials `8883` while
> the proxy listens on `8000`. You also need the **`8883 → 8000` port redirect**, and the DNS
> record should point at **the router that performs the redirect**, not straight at HA.

---

## Option C — OpenWrt / GL.iNet travel router (dnsmasq + firewall redirect)

A small travel router (e.g. a **GL.iNet GL-MT300N-V2** running OpenWrt) makes a tidy, isolated
"device network." Put the SF controllers on the router's Wi-Fi and connect its **WAN** to your
main network where HA lives — so HA is **upstream**, which sidesteps the same-subnet hairpin
problem.

1. **Point DNS at the router itself** (not HA). LuCI → *Network → DHCP and DNS → Addresses*, or
   `/etc/config/dhcp`: `address=/sf.mqtt.spider-farmer.com/<ROUTER_LAN_IP>` (e.g. the GL.iNet
   default `192.168.8.1`).
2. **Redirect the MQTT port to the HA proxy.** In `/etc/config/firewall`:

   ```
   config redirect
       option name 'SF-MQTT'
       option src 'lan'
       option proto 'tcp'
       option src_dport '8883'       # what the controllers dial
       option dest_ip '<HA_IP>'
       option dest_port '8000'       # the integration's listen port
       option target 'DNAT'
   ```

3. **Keep masquerade on** so replies get rewritten back — this is the #1 cause of silent
   failure. A DNAT-only redirect makes the controller RST right after the TCP handshake (it
   dialed the cloud IP and HA replied from its own). With HA upstream of the GL.iNet, the default
   **lan → wan masquerade** already fixes this; on a same-subnet layout, enable masquerade/SNAT
   on the redirect (or put the controllers on their own subnet/VLAN).
4. Apply: `/etc/init.d/dnsmasq restart && /etc/init.d/firewall restart`, then power-cycle a
   controller.
5. **Verify:** `nslookup sf.mqtt.spider-farmer.com` from a client on the router should return the
   **router** IP (not HA); `logread | grep 8883` and the firewall rule's hit counter confirm the
   redirect is firing; the integration log should then show the device connecting on `:8000`.

---

## Symptom decoder

Run `tcpdump -i any -n port 8883 or port 8000` on the HA host while a controller retries:

- **SYN → SYN/ACK → RST, no TLS** → the masquerade / return-path problem (DNAT without SNAT).
  Add masquerade.
- **No `:8883` at all, only connections to `:1883`** → the controller is hitting HA's MQTT
  broker directly (a leftover retry when the 8883 path never completes). Fix the `8883` redirect
  + masquerade first; the `:1883` noise stops once the real TLS session to the proxy is up.
- **Nothing reaches HA** → DNS still points at HA on a flat LAN (device talks to HA directly, the
  router never sees it), or the firewall rule/interface is wrong.

Once a device connects on `:8000`, its entities appear automatically. Still stuck? See
**[[Troubleshooting]]**.
