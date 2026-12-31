# 19. A wireless LAN controller, lightweight APs and the WLAN GUI: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/19-controlador-inalambrico-aps-ligeros-wlan-gui/) · [Português](../../pt/19-controladora-wireless-aps-lightweight-wlan-gui/)

![Packet Tracer workspace of the lab: MLS1, SRV1, PC-ADMIN, LAP1, LAP2, WLC1, LAPTOP-GUEST, LAPTOP-STAFF](images/topology.png)

A WLC-2504 runs two lightweight access points with a staff WLAN on WPA2-Enterprise and a guest WLAN on WPA2-PSK, set up from its web GUI.

**Section:** 2. Switching and Network Access · **Level:** ⭐⭐⭐ · **Time:** about 50 minutes

**CCNA 200-301 v2.0:** 1.5 (Wireless principles), 2.2.b (Ports for access points).

**v1.1, last test day 2 February 2027:** 2.6 (Wireless architectures and AP modes), 2.7 (WLAN component connections), 2.9 (Wireless LAN GUI configuration).

## What you learn

- Join lightweight APs to a wireless LAN controller
- Create WLANs in the controller's GUI and tie each to a VLAN
- Use WPA2-Enterprise with a RADIUS server and WPA2-PSK side by side

## Download

| File | What it is |
|---|---|
| [`wlc-lightweight-aps-wlan-gui-start.pkt`](wlc-lightweight-aps-wlan-gui-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`wlc-lightweight-aps-wlan-gui-solution.pkt`](wlc-lightweight-aps-wlan-gui-solution.pkt) | The finished lab |
| [`wlc-lightweight-aps-wlan-gui-broken.pkt`](wlc-lightweight-aps-wlan-gui-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20controller%20lab.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20two%20LAP-PT%20lightweight%20access%20points%20LAP1%20and%20LAP2%2C%20one%20server%20SRV1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20two%20laptops%20LAPTOP-STAFF%20and%20LAPTOP-GUEST.%20VLAN%2010%20MGMT%20%2810.0.10.0%2F24%29%2C%20VLAN%2020%20STAFF%20%2810.0.20.0%2F24%29%20and%20VLAN%2030%20GUEST%20%2810.0.30.0%2F24%29%2C%20MLS1%20routes%20all%20three%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20each%20%2810.0.10.1%20to%20.30%20excluded%29.%20WLC1%20on%20MLS1%20F0%2F1%20%28802.1Q%20trunk%2C%20native%20VLAN%2010%29%20with%20management%20address%2010.0.10.5.%20LAP1%20on%20MLS1%20F0%2F2%20and%20LAP2%20on%20MLS1%20F0%2F3%2C%20both%20802.1Q%20trunks%20with%20native%20VLAN%2010%2C%20get%20addresses%20by%20DHCP%20and%20join%20WLC1.%20SRV1%20on%20MLS1%20F0%2F4%20in%20VLAN%2010%20at%2010.0.10.20%20runs%20RADIUS%20with%20client%20WLC1%2010.0.10.5%2C%20key%20Radius123%20and%20user%20staff1%20password%20Staff123.%20PC-ADMIN%20on%20MLS1%20F0%2F5%20in%20VLAN%2010%20at%2010.0.10.50%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.0.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20On%20WLC1%3A%20WLAN%20STAFF%20on%20VLAN%2020%20with%20WPA2-Enterprise%20against%20RADIUS%20server%2010.0.10.20%2C%20WLAN%20GUEST%20on%20VLAN%2030%20with%20WPA2-PSK%20key%20Guest2026.%20LAPTOP-STAFF%20joins%20STAFF%20as%20staff1%20and%20LAPTOP-GUEST%20joins%20GUEST%2C%20each%20by%20DHCP%2C%20and%20each%20pings%20its%20gateway.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=19-wlc-lightweight-aps-wlan-gui-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| MLS1 | 3560-24PS | Layer 3 switch |
| SRV1 | Server-PT | Server |
| PC-ADMIN | PC-PT | PC |
| LAP1 | LAP-PT | Lightweight access point |
| LAP2 | LAP-PT | Lightweight access point |
| WLC1 | WLC-2504 | Wireless LAN controller |
| LAPTOP-GUEST | Laptop-PT | Laptop |
| LAPTOP-STAFF | Laptop-PT | Laptop |

## Tasks

Open the start file and:

1. On MLS1, create VLANs 10 MGMT, 20 STAFF and 30 GUEST with SVIs at .1, `ip routing` and a DHCP pool per VLAN (10.0.10.1 to .30 excluded).
2. Make MLS1 F0/1 to F0/3 (WLC1, LAP1 and LAP2) 802.1Q trunks with native VLAN 10, and F0/4 and F0/5 access ports in VLAN 10.
3. Give WLC1 the management address 10.0.10.5 and let LAP1 and LAP2 get addresses by DHCP and join it.
4. Give SRV1 10.0.10.20/24 and PC-ADMIN 10.0.10.50/24, both with gateway 10.0.10.1. On SRV1, turn on AAA with client WLC1 10.0.10.5, key Radius123 and user staff1 password Staff123.
5. On PC-ADMIN, open http://10.0.10.5 and create the admin account (the solution uses admin and Cisco123). Then sign in at https://10.0.10.5 and create WLAN STAFF (VLAN 20, WPA2-Enterprise, RADIUS 10.0.10.20) and WLAN GUEST (VLAN 30, WPA2-PSK Guest2026).
6. Join LAPTOP-STAFF to STAFF as staff1 and LAPTOP-GUEST to GUEST, then ping each gateway.

## Check your work

1. On PC-ADMIN, Desktop > Web Browser: `https://10.0.10.5`. The Wireless LAN Controller login page opens. In the solution and broken files, sign in as admin with the password Cisco123.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. Look at the workspace. Wireless lines run from the access points to LAPTOP-STAFF and LAPTOP-GUEST. Both laptops can pick the same access point.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On LAPTOP-STAFF, Desktop > Command Prompt: `ipconfig` and `ping 10.0.20.1`. On LAPTOP-GUEST: `ping 10.0.30.1`. LAPTOP-STAFF has a 10.0.20.x address and both laptops get replies from their gateway.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- WPA2-Enterprise asks each user for a username and password checked by RADIUS. WPA2-PSK shares one key.
- An AP's port in the wrong VLAN gives the AP an address but no controller to join. A trunk with the management VLAN as native, or an access port in it, both work.

<details>
<summary>Hints</summary>

- A lightweight AP has no config of its own: it finds the controller on its VLAN and takes the WLANs from it.
- The controller's port carries the WLAN VLANs tagged, so the switch port is a trunk.
- The RADIUS key must match on the controller and the server.
- In the start file PC-ADMIN can show a 192.168.1.x address: a controller with no configuration runs its own DHCP server. The address you set by hand replaces it.

</details>

<details>
<summary>Full solution configs</summary>

**MLS1**

```
hostname MLS1
ip routing
vlan 10
 name MGMT
vlan 20
 name STAFF
vlan 30
 name GUEST
ip dhcp excluded-address 10.0.10.1 10.0.10.30
ip dhcp excluded-address 10.0.20.1 10.0.20.30
ip dhcp excluded-address 10.0.30.1 10.0.30.30
ip dhcp pool MGMT
 network 10.0.10.0 255.255.255.0
 default-router 10.0.10.1
ip dhcp pool STAFF
 network 10.0.20.0 255.255.255.0
 default-router 10.0.20.1
ip dhcp pool GUEST
 network 10.0.30.0 255.255.255.0
 default-router 10.0.30.1
interface Vlan10
 ip address 10.0.10.1 255.255.255.0
 no shutdown
interface Vlan20
 ip address 10.0.20.1 255.255.255.0
 no shutdown
interface Vlan30
 ip address 10.0.30.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/5
 switchport mode access
 switchport access vlan 10
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** LAPTOP-GUEST shows no wireless line and no address. (LAPTOP-STAFF fails too until fault 2 is fixed.) **Fix:** On PC-ADMIN, sign in at https://10.0.10.5 as admin with Cisco123 and set WLAN GUEST's key to Guest2026 (it was Guest2025).

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** LAPTOP-STAFF does not connect to STAFF with staff1 and Staff123. **Fix:** On PC-ADMIN, sign in at https://10.0.10.5 as admin with Cisco123 and set the RADIUS server's shared secret to Radius123 (it was Radius321).

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** LAP2 never joins WLC1 and gets a 10.0.20.x address. **Fix:** On MLS1 F0/3, enter `switchport trunk encapsulation dot1q`, `switchport mode trunk` and `switchport trunk native vlan 10`, as on F0/2 (it was an access port in VLAN 20). `show interfaces trunk` then lists Fa0/3 with native VLAN 10. LAP2 can keep its old 10.0.20.x address, so restart the port: `shutdown`, wait 10 seconds, `no shutdown`. Within about a minute LAP2 takes a 10.0.10.x address, and it joins WLC1.

   ![Symptom 3](images/fault-3.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/18-ip-phones-voice-vlan/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20controller%20lab.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20two%20LAP-PT%20lightweight%20access%20points%20LAP1%20and%20LAP2%2C%20one%20server%20SRV1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20two%20laptops%20LAPTOP-STAFF%20and%20LAPTOP-GUEST.%20VLAN%2010%20MGMT%20%2810.0.10.0%2F24%29%2C%20VLAN%2020%20STAFF%20%2810.0.20.0%2F24%29%20and%20VLAN%2030%20GUEST%20%2810.0.30.0%2F24%29%2C%20MLS1%20routes%20all%20three%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20each%20%2810.0.10.1%20to%20.30%20excluded%29.%20WLC1%20on%20MLS1%20F0%2F1%20%28802.1Q%20trunk%2C%20native%20VLAN%2010%29%20with%20management%20address%2010.0.10.5.%20LAP1%20on%20MLS1%20F0%2F2%20and%20LAP2%20on%20MLS1%20F0%2F3%2C%20both%20802.1Q%20trunks%20with%20native%20VLAN%2010%2C%20get%20addresses%20by%20DHCP%20and%20join%20WLC1.%20SRV1%20on%20MLS1%20F0%2F4%20in%20VLAN%2010%20at%2010.0.10.20%20runs%20RADIUS%20with%20client%20WLC1%2010.0.10.5%2C%20key%20Radius123%20and%20user%20staff1%20password%20Staff123.%20PC-ADMIN%20on%20MLS1%20F0%2F5%20in%20VLAN%2010%20at%2010.0.10.50%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.0.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20On%20WLC1%3A%20WLAN%20STAFF%20on%20VLAN%2020%20with%20WPA2-Enterprise%20against%20RADIUS%20server%2010.0.10.20%2C%20WLAN%20GUEST%20on%20VLAN%2030%20with%20WPA2-PSK%20key%20Guest2026.%20LAPTOP-STAFF%20joins%20STAFF%20as%20staff1%20and%20LAPTOP-GUEST%20joins%20GUEST%2C%20each%20by%20DHCP%2C%20and%20each%20pings%20its%20gateway.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=19-wlc-lightweight-aps-wlan-gui-bottom).
