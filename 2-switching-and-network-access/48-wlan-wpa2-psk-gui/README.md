# 48. A WLAN with WPA2 PSK in the GUI: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/48-wlan-wpa2-psk-en-la-gui/) · [Português](../../pt/48-wlan-wpa2-psk-na-gui/)

![Packet Tracer workspace of the lab: MLS1, PC-ADMIN, LAP1, WLC1, LAPTOP1, PHONE1](images/topology.png)

In the web GUI of a WLC-2504 you create one WLAN with WPA2-PSK, tie it to the staff VLAN, and join a laptop and a phone.

**Section:** 2. Switching and Network Access · **Level:** ⭐ · **Time:** about 25 minutes

**CCNA 200-301 v2.0:** 1.5 (Wireless principles), 1.6 (Wired and wireless client connectivity), 2.2.b (Ports for access points).

**v1.1, last test day 2 February 2027:** 2.9 (Wireless LAN GUI configuration), 5.9 (Wireless security protocols), 5.10 (WLAN with WPA2 PSK).

## What you learn

- Create a dynamic interface for a client VLAN on the controller
- Create a WLAN with WPA2 and a pre-shared key in the GUI
- Check which VLAN a wireless client lands in

## Download

| File | What it is |
|---|---|
| [`wlan-wpa2-psk-gui-start.pkt`](wlan-wpa2-psk-gui-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`wlan-wpa2-psk-gui-solution.pkt`](wlan-wpa2-psk-gui-solution.pkt) | The finished lab |
| [`wlan-wpa2-psk-gui-broken.pkt`](wlan-wpa2-psk-gui-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20with%20WPA2-PSK%20on%20a%20controller.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20one%20LAP-PT%20lightweight%20access%20point%20LAP1%2C%20one%20admin%20PC%20PC-ADMIN%2C%20one%20laptop%20LAPTOP1%20and%20one%20smartphone%20PHONE1.%20WLC1%20port%201%20to%20MLS1%20F0%2F1%2C%20LAP1%20to%20MLS1%20F0%2F2%20and%20PC-ADMIN%20to%20MLS1%20F0%2F3.%20VLAN%2010%20MGMT%20is%2010.10.10.0%2F24%20and%20VLAN%2040%20STAFF%20is%2010.10.40.0%2F24.%20MLS1%20routes%20both%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20both%2C%20with%20.1%20to%20.30%20excluded%20in%20each.%20MLS1%20F0%2F1%20and%20F0%2F2%20are%20802.1Q%20trunks%20with%20native%20VLAN%2010%20that%20allow%20VLANs%2010%20and%2040%2C%20and%20F0%2F3%20is%20an%20access%20port%20in%20VLAN%2010.%20WLC1%20has%20the%20management%20address%2010.10.10.5%20with%20the%20gateway%2010.10.10.1%2C%20and%20a%20dynamic%20interface%20staff%20in%20VLAN%2040%20at%2010.10.40.5%20with%20the%20gateway%2010.10.40.1.%20LAP1%20gets%20its%20address%20by%20DHCP%20in%20VLAN%2010%20and%20joins%20WLC1.%20PC-ADMIN%20is%2010.10.10.10%20with%20the%20gateway%2010.10.10.1%20and%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.10.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20WLAN%20CORP%20on%20WLC1%20uses%20the%20interface%20staff%20and%20WPA2-PSK%20with%20the%20key%20NetLab2026.%20LAPTOP1%20and%20PHONE1%20join%20CORP%20with%20that%20key%2C%20get%20addresses%20by%20DHCP%20in%20VLAN%2040%20and%20ping%2010.10.40.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=48-wlan-wpa2-psk-gui-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| MLS1 | 3560-24PS | Layer 3 switch |
| PC-ADMIN | PC-PT | PC |
| LAP1 | LAP-PT | Lightweight access point |
| WLC1 | WLC-2504 | Wireless LAN controller |
| LAPTOP1 | Laptop-PT | Laptop |
| PHONE1 | SMARTPHONE-PT | Smartphone |

## Tasks

Open the start file and:

1. On MLS1: `ip routing`, VLANs 10 MGMT and 40 STAFF, `interface vlan 10` 10.10.10.1/24 and `interface vlan 40` 10.10.40.1/24.
2. On MLS1, a DHCP pool for each VLAN with its .1 as the gateway, and .1 to .30 excluded in both.
3. On MLS1, F0/1 (WLC1) and F0/2 (LAP1) as 802.1Q trunks with native VLAN 10 and VLANs 10 and 40 allowed. F0/3 as an access port in VLAN 10.
4. Give WLC1 the management address 10.10.10.5/24 with gateway 10.10.10.1 (Config > Management), and PC-ADMIN 10.10.10.10/24 with the same gateway. Let LAP1 take its address by DHCP and join WLC1.
5. On PC-ADMIN, Desktop > Web Browser, open http://10.10.10.5 and create the admin account (the solution uses admin and Cisco123). Then sign in at https://10.10.10.5. Under Controller > Interfaces, add the interface staff: VLAN 40, port 1, 10.10.40.5/24, gateway and primary DHCP server 10.10.40.1.
6. Under WLANs, create CORP: enabled, interface staff, and on the Security tab WPA2 with PSK and the key NetLab2026. Join LAPTOP1 and PHONE1 to CORP with that key, both on DHCP.

## Check your work

1. On PC-ADMIN, Desktop > Web Browser: `https://10.10.10.5`. The Wireless LAN Controller login page opens. In the solution and broken files, sign in as admin with the password Cisco123.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On LAPTOP1, Desktop > Command Prompt: `ipconfig`, then `ping 10.10.40.1`. A 10.10.40.x address from .31 up, and replies from MLS1.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PHONE1, Desktop > IP Configuration. Then look at the workspace. PHONE1 has a 10.10.40.x address too, and both clients show a wireless line to LAP1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- WPA2-PSK is Personal: one key for everyone. WPA2-Enterprise uses 802.1X and a RADIUS server.
- On the controller, interfaces are logical (management, dynamic) and ports are physical.

<details>
<summary>Hints</summary>

- LAP1 has no settings of its own: it takes every WLAN from WLC1.
- A WLAN is created disabled. Tick Enabled on its General tab.
- The client's VLAN comes from the interface the WLAN uses.

</details>

<details>
<summary>Full solution configs</summary>

**MLS1**

```
hostname MLS1
ip routing
vlan 10
 name MGMT
vlan 40
 name STAFF
ip dhcp excluded-address 10.10.10.1 10.10.10.30
ip dhcp excluded-address 10.10.40.1 10.10.40.30
ip dhcp pool MGMT
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
ip dhcp pool STAFF
 network 10.10.40.0 255.255.255.0
 default-router 10.10.40.1
interface Vlan10
 ip address 10.10.10.1 255.255.255.0
 no shutdown
interface Vlan40
 ip address 10.10.40.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,40
interface FastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,40
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 10
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** LAPTOP1 has no address from the network (169.254.x.x) and cannot ping 10.10.40.1, while PHONE1 is connected to CORP. **Fix:** On LAPTOP1, set the WPA2-PSK key for CORP to NetLab2026 (it was NetLab2025).

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PHONE1 gets a 10.10.10.x address instead of a 10.10.40.x one. **Fix:** On PC-ADMIN, open https://10.10.10.5 and sign in as admin with Cisco123. Under WLANs, set the interface of WLAN CORP to staff (it was management). Then connect PHONE1 again.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20with%20WPA2-PSK%20on%20a%20controller.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20one%20LAP-PT%20lightweight%20access%20point%20LAP1%2C%20one%20admin%20PC%20PC-ADMIN%2C%20one%20laptop%20LAPTOP1%20and%20one%20smartphone%20PHONE1.%20WLC1%20port%201%20to%20MLS1%20F0%2F1%2C%20LAP1%20to%20MLS1%20F0%2F2%20and%20PC-ADMIN%20to%20MLS1%20F0%2F3.%20VLAN%2010%20MGMT%20is%2010.10.10.0%2F24%20and%20VLAN%2040%20STAFF%20is%2010.10.40.0%2F24.%20MLS1%20routes%20both%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20both%2C%20with%20.1%20to%20.30%20excluded%20in%20each.%20MLS1%20F0%2F1%20and%20F0%2F2%20are%20802.1Q%20trunks%20with%20native%20VLAN%2010%20that%20allow%20VLANs%2010%20and%2040%2C%20and%20F0%2F3%20is%20an%20access%20port%20in%20VLAN%2010.%20WLC1%20has%20the%20management%20address%2010.10.10.5%20with%20the%20gateway%2010.10.10.1%2C%20and%20a%20dynamic%20interface%20staff%20in%20VLAN%2040%20at%2010.10.40.5%20with%20the%20gateway%2010.10.40.1.%20LAP1%20gets%20its%20address%20by%20DHCP%20in%20VLAN%2010%20and%20joins%20WLC1.%20PC-ADMIN%20is%2010.10.10.10%20with%20the%20gateway%2010.10.10.1%20and%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.10.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20WLAN%20CORP%20on%20WLC1%20uses%20the%20interface%20staff%20and%20WPA2-PSK%20with%20the%20key%20NetLab2026.%20LAPTOP1%20and%20PHONE1%20join%20CORP%20with%20that%20key%2C%20get%20addresses%20by%20DHCP%20in%20VLAN%2040%20and%20ping%2010.10.40.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=48-wlan-wpa2-psk-gui-bottom).
