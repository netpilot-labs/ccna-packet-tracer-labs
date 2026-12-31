# 50. Controller-based networking with the Packet Tracer network controller: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/50-redes-basadas-en-controlador-network-controller/) · [Português](../../pt/50-redes-baseadas-em-controladora-network-controller/)

![Packet Tracer workspace of the lab: R1, SW1, SW2, PC-ADMIN, PC1, NC1](images/topology.png)

A router and two switches, managed from one place. You give them a login, point the Packet Tracer Network Controller at the first one, and it finds the rest.

**Section:** 5. AI, and Network Operations and Management · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 5.3 (Network management approaches).

**v1.1, last test day 2 February 2027:** 6.2 (Controller-based networking), 6.3 (Software-defined architecture).

## What you learn

- Prepare a router and a switch so a controller can manage them
- Set up the Network Controller and run a CDP discovery from its web page
- Tell the controller's job (one view, one place to change) from the devices' job (moving packets)

## Download

| File | What it is |
|---|---|
| [`network-controller-sdn-start.pkt`](network-controller-sdn-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`network-controller-sdn-solution.pkt`](network-controller-sdn-solution.pkt) | The finished lab |
| [`network-controller-sdn-broken.pkt`](network-controller-sdn-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20controller-based%20networking%20with%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20Network%20Controller%20NC1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%2C%20PC-ADMIN%20to%20SW1%20F0%2F2%20and%20PC1%20to%20SW2%20F0%2F1.%20Everything%20is%20in%20VLAN%201%20on%20192.168.50.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.50.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.50.2%2C%20SW2%20interface%20Vlan1%20is%20192.168.50.3%2C%20NC1%20is%20192.168.50.10%2C%20PC-ADMIN%20is%20192.168.50.20%20and%20PC1%20is%20192.168.50.21%2C%20all%20with%20the%20gateway%20192.168.50.1.%20R1%2C%20SW1%20and%20SW2%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC-ADMIN%20has%20two%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.50.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Arows%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29.json%28%29%5B%22response%22%5D%0Aprint%28str%28len%28rows%29%29%20%2B%20%22%20devices%22%29%0Afor%20d%20in%20rows%3A%0A%20%20%20%20print%28str%28d.get%28%22managementIpAddress%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22hostname%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22collectionStatus%22%29%29%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=50-network-controller-sdn-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | ISR4331 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC-ADMIN | PC-PT | PC |
| PC1 | PC-PT | PC |
| NC1 | NetworkController | NetworkController |

## Tasks

Open the start file and:

1. On R1, G0/0/0 192.168.50.1/24, up. On SW1 and SW2, interface Vlan1 192.168.50.2/24 and 192.168.50.3/24, up, with the default gateway 192.168.50.1.
2. On R1, SW1 and SW2: the enable secret Cisco123, the domain name lab.local, 1024-bit RSA keys, and the local user netops with privilege 15 and the secret Cisco123. On `line vty 0 4`, `login local` and `transport input ssh telnet`.
3. Give NC1 192.168.50.10/24, PC-ADMIN 192.168.50.20/24 and PC1 192.168.50.21/24, all with the gateway 192.168.50.1.
4. On PC-ADMIN, open http://192.168.50.10 in the Web Browser and create the administrator account (the solution uses admin and Cisco123), then sign in.
5. Open Provisioning. Under CREDENTIALS, add the login netops, Cisco123, with the enable password Cisco123.
6. Under DISCOVERY, add a CDP discovery from 192.168.50.1 with that login. When it says Complete, open NETWORK DEVICE: R1, SW1 and SW2 are listed as Managed.
7. Open Assurance and look at the topology the controller drew.

## Check your work

1. In the solution file, on PC-ADMIN, Programming: run `Discover devices`, wait two minutes, then run `List devices`. `Discover devices` prints the login it added and a `discoveryId`. Then `List devices`: `3 devices`, then `192.168.50.1 R1 Managed`, `192.168.50.2 SW1 Managed` and `192.168.50.3 SW2 Managed`. Your own controller shows the same three under NETWORK DEVICE.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On SW1: `show cdp neighbors`. R1 on Gig 0/1 and SW2 on Gig 0/2, the neighbours a CDP discovery follows on real gear.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC-ADMIN, Desktop > Web Browser: `http://192.168.50.10`. The Network Controller's User Login page. In the solution the sign-in is admin with the password Cisco123.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- The controller is the management and control point. The switches and routers still forward every packet: turn NC1 off and PC1 still pings PC-ADMIN.
- Northbound is the API between the controller and your scripts or apps. Southbound is how the controller talks to the devices (SSH, Telnet, SNMP, NETCONF, OpenFlow).
- On real gear a CDP discovery only goes where CDP runs, and the controller needs a working SSH or Telnet login. Packet Tracer's controller is kinder: it finds and manages a device with CDP off or its VTY lines closed, as long as the device answers on its address.

<details>
<summary>Hints</summary>

- Packet Tracer asks on opening whether the controller may use the external network. No is fine: nothing here needs it.
- The controller's web page can take two minutes to answer after the file opens. If the browser shows an empty page, press Go again.
- A finished discovery is not stored in these files. In the solution, the two saved scripts on PC-ADMIN add the login, start it and print the result.
- The controller in Packet Tracer manages the ISR4321, ISR4331, 2960-24TT and 3650-24PS. Any other model is listed as Unsupported.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
hostname R1
enable secret Cisco123
ip domain-name lab.local
username netops privilege 15 secret Cisco123
cdp run
ip ssh version 2
interface GigabitEthernet0/0/0
 ip address 192.168.50.1 255.255.255.0
 no shutdown
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

**SW1**

```
hostname SW1
enable secret Cisco123
ip domain-name lab.local
username netops privilege 15 secret Cisco123
cdp run
ip ssh version 2
interface Vlan1
 ip address 192.168.50.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.50.1
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

**SW2**

```
hostname SW2
enable secret Cisco123
ip domain-name lab.local
username netops privilege 15 secret Cisco123
cdp run
ip ssh version 2
interface Vlan1
 ip address 192.168.50.3 255.255.255.0
 no shutdown
ip default-gateway 192.168.50.1
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `Discover devices` stops on its first call with `TypeError: 'NoneType' does not support indexing on line 8`, and PC-ADMIN's pings to 192.168.50.10 time out. Fix this one first. **Fix:** On NC1, Config, set the address back to 192.168.50.10/24. Wait two minutes for the controller, then run `Discover devices` again.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** With NC1 fixed and a new discovery run, `List devices` prints `192.168.50.3 None Unreachable` for SW2, and PC-ADMIN's pings to 192.168.50.3 time out. **Fix:** On SW2 (`enable` asks for the secret Cisco123), `interface vlan 1`, `no shutdown`. Wait a minute, run `Discover devices` again, wait two minutes and run `List devices`: SW2 is back as `Managed`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../5-ai-and-network-operations/36-snmp-and-syslog/) · [All CCNA labs](../../README.md) · [Next →](../../foundations/03-switching-mac-address-table/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20controller-based%20networking%20with%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20Network%20Controller%20NC1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%2C%20PC-ADMIN%20to%20SW1%20F0%2F2%20and%20PC1%20to%20SW2%20F0%2F1.%20Everything%20is%20in%20VLAN%201%20on%20192.168.50.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.50.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.50.2%2C%20SW2%20interface%20Vlan1%20is%20192.168.50.3%2C%20NC1%20is%20192.168.50.10%2C%20PC-ADMIN%20is%20192.168.50.20%20and%20PC1%20is%20192.168.50.21%2C%20all%20with%20the%20gateway%20192.168.50.1.%20R1%2C%20SW1%20and%20SW2%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC-ADMIN%20has%20two%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.50.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Arows%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29.json%28%29%5B%22response%22%5D%0Aprint%28str%28len%28rows%29%29%20%2B%20%22%20devices%22%29%0Afor%20d%20in%20rows%3A%0A%20%20%20%20print%28str%28d.get%28%22managementIpAddress%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22hostname%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22collectionStatus%22%29%29%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=50-network-controller-sdn-bottom).
