# 12. Router-on-a-stick inter-VLAN routing: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/12-enrutamiento-inter-vlan-router-on-a-stick/) · [Português](../../pt/12-roteamento-entre-vlans-router-on-a-stick/)

![Packet Tracer workspace of the lab: R1, SW1, PC-S1, PC-S2, PC-H1, PC-H2, PC-I1, PC-I2](images/topology.png)

One 2911 router routes between three VLANs on a 2960 switch over a single 802.1Q trunk, with two PCs in each VLAN.

**Section:** 2. Switching and Network Access · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 1.3 (IPv4 addressing and subnetting), 2.1.b (802.1Q trunks).

**v1.1, last test day 2 February 2027:** 1.6 (IPv4 addressing and subnetting), 2.1 (VLANs), 2.2 (Trunks and 802.1Q).

## What you learn

- Put switch ports in VLANs and carry them on one 802.1Q trunk
- Route between VLANs with router sub-interfaces
- Read `show vlan brief`, `show interfaces trunk` and `show ip interface brief` to find a fault

## Download

| File | What it is |
|---|---|
| [`router-on-a-stick-inter-vlan-routing-start.pkt`](router-on-a-stick-inter-vlan-routing-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`router-on-a-stick-inter-vlan-routing-solution.pkt`](router-on-a-stick-inter-vlan-routing-solution.pkt) | The finished lab |
| [`router-on-a-stick-inter-vlan-routing-broken.pkt`](router-on-a-stick-inter-vlan-routing-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20router-on-a-stick%20inter-VLAN%20routing.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20and%20six%20PCs%3A%20PC-S1%20and%20PC-S2%20in%20VLAN%2010%20%28Sales%2C%20192.168.10.0%2F24%29%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC-H1%20and%20PC-H2%20in%20VLAN%2020%20%28HR%2C%20192.168.20.0%2F24%29%20on%20F0%2F3%20and%20F0%2F4%2C%20PC-I1%20and%20PC-I2%20in%20VLAN%2030%20%28IT%2C%20192.168.30.0%2F24%29%20on%20F0%2F5%20and%20F0%2F6.%20R1%20G0%2F0%20is%20an%20802.1Q%20trunk%20to%20SW1%20G0%2F1%20with%20sub-interfaces%20G0%2F0.10%2C%20G0%2F0.20%2C%20G0%2F0.30%20using%20.1%20as%20each%20gateway.%20PCs%20use%20static%20addresses%20.10%20and%20.11.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=12-router-on-a-stick-inter-vlan-routing-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Video

[Router on a Stick Not Working? 3 Faults in Cisco Packet Tracer](https://www.youtube.com/watch?v=TZIhPIQ1cTM) finds and fixes all three faults in the broken file. Try the file first: the video gives the answers.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC-S1 | PC-PT | PC |
| PC-S2 | PC-PT | PC |
| PC-H1 | PC-PT | PC |
| PC-H2 | PC-PT | PC |
| PC-I1 | PC-PT | PC |
| PC-I2 | PC-PT | PC |

## Tasks

Open the start file and:

1. On SW1, create VLAN 10 Sales, VLAN 20 HR and VLAN 30 IT. Put F0/1 and F0/2 in VLAN 10, F0/3 and F0/4 in VLAN 20, F0/5 and F0/6 in VLAN 30.
2. Make SW1 G0/1 an 802.1Q trunk.
3. On R1, bring up G0/0 and add sub-interfaces G0/0.10, G0/0.20 and G0/0.30, each with `encapsulation dot1Q <vlan>` and the .1 address of its VLAN.
4. Give PC-S1, PC-H1 and PC-I1 the .10 address of their VLAN and the others .11, each with its VLAN's .1 as the default gateway.
5. Ping from each VLAN to the other two.

## Check your work

1. On PC-S1, Desktop > Command Prompt: `ping 192.168.20.10` and `ping 192.168.30.11`. Replies from both. The first ping can time out while ARP resolves.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On SW1: `show interfaces trunk`. G0/1 trunking, VLANs 10, 20 and 30 allowed and active.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show ip interface brief`. G0/0.10, G0/0.20 and G0/0.30 up/up with 192.168.10.1, 192.168.20.1 and 192.168.30.1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- The sub-interface number (G0/0.20) is only a label: the `encapsulation dot1Q 20` line decides the VLAN.
- A trunk's allowed list can silently drop one VLAN while the trunk itself shows up.

<details>
<summary>Hints</summary>

- A sub-interface needs `encapsulation dot1Q` before it takes an IP address.
- The physical G0/0 needs `no shutdown`. The sub-interfaces follow it.
- If one VLAN cannot leave its subnet, compare its sub-interface tag with the VLAN number.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 no ip address
 no shutdown
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
!
end
```

**SW1**

```
hostname SW1
!
vlan 10
 name Sales
vlan 20
 name HR
vlan 30
 name IT
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
!
interface FastEthernet0/5
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/6
 switchport mode access
 switchport access vlan 30
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** HR PCs cannot ping their gateway 192.168.20.1. **Fix:** On R1 G0/0.20, `encapsulation dot1Q 20` (it was tagged 21).

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC-H2 still cannot reach other VLANs after that fix, while PC-H1 can. **Fix:** On PC-H2, set the default gateway to 192.168.20.1 (it was 192.168.20.254).

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** IT PCs cannot reach anything outside VLAN 30. **Fix:** On SW1 G0/1, `switchport trunk allowed vlan 10,20,30` (VLAN 30 was left out).

   ![Symptom 3](images/fault-3.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20router-on-a-stick%20inter-VLAN%20routing.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20and%20six%20PCs%3A%20PC-S1%20and%20PC-S2%20in%20VLAN%2010%20%28Sales%2C%20192.168.10.0%2F24%29%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC-H1%20and%20PC-H2%20in%20VLAN%2020%20%28HR%2C%20192.168.20.0%2F24%29%20on%20F0%2F3%20and%20F0%2F4%2C%20PC-I1%20and%20PC-I2%20in%20VLAN%2030%20%28IT%2C%20192.168.30.0%2F24%29%20on%20F0%2F5%20and%20F0%2F6.%20R1%20G0%2F0%20is%20an%20802.1Q%20trunk%20to%20SW1%20G0%2F1%20with%20sub-interfaces%20G0%2F0.10%2C%20G0%2F0.20%2C%20G0%2F0.30%20using%20.1%20as%20each%20gateway.%20PCs%20use%20static%20addresses%20.10%20and%20.11.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=12-router-on-a-stick-inter-vlan-routing-bottom).
