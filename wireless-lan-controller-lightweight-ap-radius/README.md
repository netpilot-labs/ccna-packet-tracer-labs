# Wireless LAN controller with lightweight APs and WPA2-Enterprise: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/controlador-wlc-ap-ligeros-wpa2-enterprise-radius/) · [Português](../pt/controladora-wlc-ap-lightweight-radius-wpa2-enterprise/)

A WLC-2504 runs two lightweight access points with a staff WLAN on WPA2-Enterprise against a RADIUS server and a guest WLAN on WPA2-PSK.

**Download:** [`wireless-lan-controller-lightweight-ap-radius.pkt`](wireless-lan-controller-lightweight-ap-radius.pkt) (9 devices, 6 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 2.6 (Wireless architectures and AP modes), 2.7 (WLAN component connections), 2.9 (Wireless LAN GUI configuration), 5.8 (AAA), 5.9 (Wireless security protocols), 5.10 (WLAN with WPA2 PSK).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 1941 | Router |
| SW1 | 3650-24PS | Layer 3 switch |
| PoE1 | 3560-24PS | Layer 3 switch |
| RADIUS | Server-PT | Server |
| LAP1 | LAP-PT | Lightweight access point |
| LAP2 | LAP-PT | Lightweight access point |
| WLC1 | WLC-2504 | Wireless LAN controller |
| Laptop-Guest | Laptop-PT | Laptop |
| Laptop-Staff | Laptop-PT | Laptop |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. On the 3650, create VLAN 10 management, VLAN 20 STAFF and VLAN 30 GUEST, and route between them.
2. Give the WLC 10.0.10.5 and let the two lightweight APs get addresses by DHCP and join it.
3. Point the WLC at the RADIUS server 10.0.10.20 with key Radius123, and add the user staff1 on the server.
4. Create WLAN STAFF with WPA2-Enterprise and WLAN GUEST with WPA2-PSK Guest2026.
5. Join one laptop to each WLAN and ping its gateway.

## Check your work

1. The two LAP-PT access points join the controller (their link lights turn green).
2. Laptop-Staff joins STAFF with the RADIUS user and pings its gateway. Laptop-Guest joins GUEST and pings its gateway.

Step-by-step guide: [Wireless LAN controller with lightweight APs and WPA2-Enterprise on the NetPilot blog](https://netpilot.io/blog/configure-wireless-cisco-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer controller-based wireless lab: a WLC-2504, two LAP-PT lightweight access points, a 3650 layer-3 switch and a 1941 router. VLAN 10 management (10.0.10.0/24, the WLC at .5 and the APs by DHCP), VLAN 20 STAFF and VLAN 30 GUEST. WLAN STAFF uses WPA2-Enterprise against a RADIUS server (10.0.10.20, key Radius123, user staff1 / Staff123). WLAN GUEST uses WPA2-PSK Guest2026. One laptop joins each WLAN and pings its gateway. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20controller-based%20wireless%20lab%3A%20a%20WLC-2504%2C%20two%20LAP-PT%20lightweight%20access%20points%2C%20a%203650%20layer-3%20switch%20and%20a%201941%20router.%20VLAN%2010%20management%20%2810.0.10.0%2F24%2C%20the%20WLC%20at%20.5%20and%20the%20APs%20by%20DHCP%29%2C%20VLAN%2020%20STAFF%20and%20VLAN%2030%20GUEST.%20WLAN%20STAFF%20uses%20WPA2-Enterprise%20against%20a%20RADIUS%20server%20%2810.0.10.20%2C%20key%20Radius123%2C%20user%20staff1%20%2F%20Staff123%29.%20WLAN%20GUEST%20uses%20WPA2-PSK%20Guest2026.%20One%20laptop%20joins%20each%20WLAN%20and%20pings%20its%20gateway.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
