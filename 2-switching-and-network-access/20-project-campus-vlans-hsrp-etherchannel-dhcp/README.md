# 20. Project: a campus with VLANs, EtherChannel, HSRP and DHCP: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/20-proyecto-campus-vlans-hsrp-etherchannel-dhcp/) · [Português](../../pt/20-projeto-campus-vlans-hsrp-etherchannel-dhcp/)

![Packet Tracer workspace of the lab: CORE1, CORE2, ACC1, ACC2, SRV1, PC1, PC2, PC3, PC4](images/topology.png)

A two-core campus: LACP EtherChannel trunks to every access switch, HSRP gateways for four VLANs, DHCP on the active core and a DNS and web server.

**Section:** 2. Switching and Network Access · **Level:** ⭐⭐⭐ · **Time:** about 90 minutes

**CCNA 200-301 v2.0:** 1.7 (DHCPv4 client, server and relay), 2.1.c (LACP EtherChannel), 2.1.d (Switch virtual interfaces (SVI)), 3.4 (First hop redundancy status (HSRP and VRRP)).

**v1.1, last test day 2 February 2027:** 2.1 (VLANs), 2.2 (Trunks and 802.1Q), 2.4 (EtherChannel (LACP)), 3.5 (First hop redundancy), 4.3 (DHCP and DNS).

## What you learn

- Join a section's skills in one network: VLANs, trunks, EtherChannel, spanning tree and inter-VLAN routing
- Share each VLAN's gateway between two switches with HSRP
- Hand out addresses with DHCP from a core switch and resolve names with a DNS server

## Download

| File | What it is |
|---|---|
| [`project-campus-vlans-hsrp-etherchannel-dhcp-start.pkt`](project-campus-vlans-hsrp-etherchannel-dhcp-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`project-campus-vlans-hsrp-etherchannel-dhcp-solution.pkt`](project-campus-vlans-hsrp-etherchannel-dhcp-solution.pkt) | The finished lab |
| [`project-campus-vlans-hsrp-etherchannel-dhcp-broken.pkt`](project-campus-vlans-hsrp-etherchannel-dhcp-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20campus%20network%20project.%20Two%203650-24PS%20core%20switches%20CORE1%20and%20CORE2%20%28each%20with%20its%20power%20supply%29%2C%20two%202960%20access%20switches%20ACC1%20and%20ACC2%2C%20one%20server%20SRV1%20and%20four%20PCs.%20Every%20switch-to-switch%20link%20is%20an%20802.1Q%20trunk%20in%20a%20two-link%20LACP%20EtherChannel%20%28mode%20active%29%3A%20ACC1%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20ACC1%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20CORE1%20G1%2F0%2F23%20and%20G1%2F0%2F24%20to%20CORE2%20G1%2F0%2F23%20and%20G1%2F0%2F24.%20VLANs%2010%20ADMIN%2C%2020%20STAFF%2C%2030%20STUDENTS%20and%2050%20SERVERS%20on%20every%20switch%2C%20subnets%2010.10.%3Cvlan%3E.0%2F24.%20CORE1%20is%20spanning-tree%20root%20for%20every%20VLAN.%20Both%20cores%20route%20with%20SVIs%2C%20CORE1%20at%20.2%20and%20CORE2%20at%20.3%2C%20and%20HSRP%20group%20%3Cvlan%3E%20with%20virtual%20gateway%20.1%20in%20every%20VLAN%2C%20CORE1%20priority%20110%20with%20preempt%20and%20active.%20CORE1%20is%20the%20DHCP%20server%20for%20VLANs%2010%2C%2020%20and%2030%20%28.1%20to%20.10%20excluded%2C%20gateway%20.1%2C%20DNS%2010.10.50.10%29.%20SRV1%20on%20CORE1%20G1%2F0%2F5%20in%20VLAN%2050%20at%2010.10.50.10%20with%20gateway%2010.10.50.1%20runs%20DNS%20with%20an%20A%20record%20for%20www.campus.lab%20and%20a%20web%20page.%20PC1%20on%20ACC1%20F0%2F1%20in%20VLAN%2010%2C%20PC2%20on%20ACC1%20F0%2F2%20in%20VLAN%2020%2C%20PC3%20on%20ACC2%20F0%2F1%20in%20VLAN%2030%2C%20PC4%20on%20ACC2%20F0%2F2%20in%20VLAN%2020%2C%20all%20by%20DHCP.%20Every%20PC%20gets%20an%20address%20and%20opens%20www.campus.lab.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=20-project-campus-vlans-hsrp-etherchannel-dhcp-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| CORE1 | 3650-24PS | Layer 3 switch |
| CORE2 | 3650-24PS | Layer 3 switch |
| ACC1 | 2960-24TT | Switch |
| ACC2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tasks

Open the start file and:

1. Create VLANs 10 ADMIN, 20 STAFF, 30 STUDENTS and 50 SERVERS on every switch and put each PC and SRV1 in its VLAN.
2. Build the five two-link LACP EtherChannels as trunks: each access switch to each core, and CORE1 to CORE2.
3. Make CORE1 the spanning-tree root for every VLAN.
4. On both cores, `ip routing` and an SVI per VLAN (CORE1 .2, CORE2 .3) with HSRP group <vlan>, virtual address .1, CORE1 priority 110 with preempt.
5. On CORE1, DHCP pools for VLANs 10, 20 and 30 (.1 to .10 excluded, gateway .1, DNS 10.10.50.10).
6. Give SRV1 10.10.50.10/24 with gateway 10.10.50.1 and run DNS with an A record for www.campus.lab and the web page. Set every PC to DHCP and open www.campus.lab.

## Check your work

1. On PC4, Desktop > Command Prompt: `ipconfig`, then Desktop > Web Browser: `www.campus.lab`. A 10.10.20.x address with gateway 10.10.20.1 and DNS 10.10.50.10, and the campus web page opens. If the page stays blank, press Go again.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On CORE1: `show standby brief`. Vlan10, Vlan20, Vlan30 and Vlan50 with priority 110, state Active, virtual IP .1 in each.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On CORE1: `show etherchannel summary`. Three port-channels, each (SU) with LACP and two (P) ports.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- Without preempt, the core with the higher priority does not take back the active role after a reload.
- The HSRP virtual address, not either core's own address, is the gateway the PCs use.

<details>
<summary>Hints</summary>

- Build and check one EtherChannel at a time with `show etherchannel summary` before adding the next.
- HSRP needs the same group number and virtual address on both cores. The higher priority with preempt becomes active.
- A PC on DHCP gets its gateway and DNS from the pool, so a wrong pool line breaks every PC in that VLAN.

</details>

<details>
<summary>Full solution configs</summary>

**CORE1**

```
hostname CORE1
ip routing
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,50 priority 4096
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
ip dhcp excluded-address 10.10.10.1 10.10.10.10
ip dhcp excluded-address 10.10.20.1 10.10.20.10
ip dhcp excluded-address 10.10.30.1 10.10.30.10
ip dhcp pool VLAN10
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
 dns-server 10.10.50.10
ip dhcp pool VLAN20
 network 10.10.20.0 255.255.255.0
 default-router 10.10.20.1
 dns-server 10.10.50.10
ip dhcp pool VLAN30
 network 10.10.30.0 255.255.255.0
 default-router 10.10.30.1
 dns-server 10.10.50.10
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface Port-channel3
 switchport mode trunk
interface GigabitEthernet1/0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/2
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/3
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/4
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/23
 channel-group 3 mode active
 switchport mode trunk
interface GigabitEthernet1/0/24
 channel-group 3 mode active
 switchport mode trunk
interface GigabitEthernet1/0/5
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
interface Vlan10
 ip address 10.10.10.2 255.255.255.0
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
interface Vlan20
 ip address 10.10.20.2 255.255.255.0
 standby 20 ip 10.10.20.1
 standby 20 priority 110
 standby 20 preempt
interface Vlan30
 ip address 10.10.30.2 255.255.255.0
 standby 30 ip 10.10.30.1
 standby 30 priority 110
 standby 30 preempt
interface Vlan50
 ip address 10.10.50.2 255.255.255.0
 standby 50 ip 10.10.50.1
 standby 50 priority 110
 standby 50 preempt
```

**CORE2**

```
hostname CORE2
ip routing
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,50 priority 8192
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface Port-channel3
 switchport mode trunk
interface GigabitEthernet1/0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/2
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/3
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/4
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/23
 channel-group 3 mode active
 switchport mode trunk
interface GigabitEthernet1/0/24
 channel-group 3 mode active
 switchport mode trunk
interface Vlan10
 ip address 10.10.10.3 255.255.255.0
 standby 10 ip 10.10.10.1
 standby 10 preempt
interface Vlan20
 ip address 10.10.20.3 255.255.255.0
 standby 20 ip 10.10.20.1
 standby 20 preempt
interface Vlan30
 ip address 10.10.30.3 255.255.255.0
 standby 30 ip 10.10.30.1
 standby 30 preempt
interface Vlan50
 ip address 10.10.50.3 255.255.255.0
 standby 50 ip 10.10.50.1
 standby 50 preempt
```

**ACC1**

```
hostname ACC1
spanning-tree mode rapid-pvst
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface GigabitEthernet0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet0/2
 channel-group 1 mode active
 switchport mode trunk
interface FastEthernet0/23
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/24
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
```

**ACC2**

```
hostname ACC2
spanning-tree mode rapid-pvst
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface GigabitEthernet0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet0/2
 channel-group 1 mode active
 switchport mode trunk
interface FastEthernet0/23
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/24
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC2 and PC4 get a 10.10.20.x address but cannot open www.campus.lab. `ipconfig` shows the gateway 10.10.20.254. **Fix:** On CORE1's DHCP pool for VLAN 20, `default-router 10.10.20.1`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** `show etherchannel summary` on ACC2 lists only Gig0/1(P) in the port-channel to CORE1. Gig0/2 is missing. **Fix:** On ACC2 G0/2, `channel-group 1 mode active` (it was mode on).

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** `show standby brief` on CORE1 shows Vlan10 Standby, and CORE2 is active for VLAN 10 only. **Fix:** On CORE2 interface Vlan10, `standby 10 priority 100` (it was 150 with preempt).

   ![Symptom 3](images/fault-3.png)

   ![Symptom 3](images/fault-3b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/21-routing-table-longest-prefix-match/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20campus%20network%20project.%20Two%203650-24PS%20core%20switches%20CORE1%20and%20CORE2%20%28each%20with%20its%20power%20supply%29%2C%20two%202960%20access%20switches%20ACC1%20and%20ACC2%2C%20one%20server%20SRV1%20and%20four%20PCs.%20Every%20switch-to-switch%20link%20is%20an%20802.1Q%20trunk%20in%20a%20two-link%20LACP%20EtherChannel%20%28mode%20active%29%3A%20ACC1%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20ACC1%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20CORE1%20G1%2F0%2F23%20and%20G1%2F0%2F24%20to%20CORE2%20G1%2F0%2F23%20and%20G1%2F0%2F24.%20VLANs%2010%20ADMIN%2C%2020%20STAFF%2C%2030%20STUDENTS%20and%2050%20SERVERS%20on%20every%20switch%2C%20subnets%2010.10.%3Cvlan%3E.0%2F24.%20CORE1%20is%20spanning-tree%20root%20for%20every%20VLAN.%20Both%20cores%20route%20with%20SVIs%2C%20CORE1%20at%20.2%20and%20CORE2%20at%20.3%2C%20and%20HSRP%20group%20%3Cvlan%3E%20with%20virtual%20gateway%20.1%20in%20every%20VLAN%2C%20CORE1%20priority%20110%20with%20preempt%20and%20active.%20CORE1%20is%20the%20DHCP%20server%20for%20VLANs%2010%2C%2020%20and%2030%20%28.1%20to%20.10%20excluded%2C%20gateway%20.1%2C%20DNS%2010.10.50.10%29.%20SRV1%20on%20CORE1%20G1%2F0%2F5%20in%20VLAN%2050%20at%2010.10.50.10%20with%20gateway%2010.10.50.1%20runs%20DNS%20with%20an%20A%20record%20for%20www.campus.lab%20and%20a%20web%20page.%20PC1%20on%20ACC1%20F0%2F1%20in%20VLAN%2010%2C%20PC2%20on%20ACC1%20F0%2F2%20in%20VLAN%2020%2C%20PC3%20on%20ACC2%20F0%2F1%20in%20VLAN%2030%2C%20PC4%20on%20ACC2%20F0%2F2%20in%20VLAN%2020%2C%20all%20by%20DHCP.%20Every%20PC%20gets%20an%20address%20and%20opens%20www.campus.lab.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=20-project-campus-vlans-hsrp-etherchannel-dhcp-bottom).
