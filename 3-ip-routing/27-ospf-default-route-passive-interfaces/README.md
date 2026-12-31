# 27. OSPF: a default route, passive interfaces and cost: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/27-ospf-ruta-por-defecto-interfaces-pasivas/) · [Português](../../pt/27-ospf-rota-padrao-interfaces-passivas/)

![Packet Tracer workspace of the lab: ISP, R1, R2, R3, SW2, SW3, PC2, PC3](images/topology.png)

An edge router hands its default route to the ISP into OSPF, the LAN interfaces are passive, and an interface cost steers one router's traffic the long way round.

**Section:** 3. IP Routing · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 3.1 (Routing table), 3.3 (Single-area OSPFv2 and OSPFv3).

**v1.1, last test day 2 February 2027:** 3.1 (Routing table), 3.4 (Single-area OSPFv2).

## What you learn

- Advertise a default route into OSPF with `default-information originate`
- Stop OSPF hellos on LAN interfaces with `passive-interface`
- Change the path OSPF picks with `ip ospf cost`

## Download

| File | What it is |
|---|---|
| [`ospf-default-route-passive-interfaces-start.pkt`](ospf-default-route-passive-interfaces-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ospf-default-route-passive-interfaces-solution.pkt`](ospf-default-route-passive-interfaces-solution.pkt) | The finished lab |
| [`ospf-default-route-passive-interfaces-broken.pkt`](ospf-default-route-passive-interfaces-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20with%20a%20default%20route%2C%20passive%20interfaces%20and%20cost.%20Four%202911%20routers%20ISP%2C%20R1%2C%20R2%20and%20R3.%20ISP%20G0%2F0%20to%20R1%20G0%2F0%20on%20203.0.113.0%2F30%20%28ISP%20.1%2C%20R1%20.2%29.%20ISP%20has%20Loopback0%208.8.8.8%2F32%20and%20the%20static%20route%20192.168.0.0%2F16%20via%20203.0.113.2.%20R1%20G0%2F1%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%2C%20R1%20G0%2F2%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20their%2010.0.x.x%20links%20and%20LANs%20but%20not%20toward%20the%20ISP%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3.%20R1%20has%20a%20static%20default%20route%20via%20203.0.113.1%20and%20advertises%20it%20into%20OSPF%20with%20default-information%20originate.%20R2%20G0%2F2%20and%20R3%20G0%2F2%20are%20passive%20interfaces.%20R2%20G0%2F0%20has%20OSPF%20cost%20100%2C%20so%20R2%20reaches%20R1%20through%20R3.%20PC2%20and%20PC3%20must%20ping%208.8.8.8.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=27-ospf-default-route-passive-interfaces-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| ISP | 2911 | Router |
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address ISP G0/0 203.0.113.1/30 and R1 G0/0 203.0.113.2/30. On ISP, Loopback0 8.8.8.8/32 and `ip route 192.168.0.0 255.255.0.0 203.0.113.2`.
2. Address the triangle: R1 G0/1 10.0.12.1/30 to R2 G0/0 .2, R1 G0/2 10.0.13.1/30 to R3 G0/0 .2, R2 G0/1 10.0.23.1/30 to R3 G0/1 .2. R2 G0/2 192.168.2.1/24 and R3 G0/2 192.168.3.1/24. PC2 192.168.2.10 and PC3 192.168.3.10, gateway .1.
3. Run OSPF process 1 area 0 on R1, R2 and R3 (router IDs 1.1.1.1, 2.2.2.2, 3.3.3.3) for their 10.0.x.x links and LANs, not the ISP link.
4. On R1, `ip route 0.0.0.0 0.0.0.0 203.0.113.1` and `default-information originate`. On R2 and R3, `passive-interface g0/2`.
5. On R2 G0/0, `ip ospf cost 100`. Ping 8.8.8.8 from both PCs.

## Check your work

1. On R2: `show ip route`. O*E2 0.0.0.0/0 via 10.0.23.2 (through R3, not the direct link to R1) and Gateway of last resort 10.0.23.2.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R2: `show ip protocols`. Passive Interface(s): GigabitEthernet0/2, and neighbors 1.1.1.1 and 3.3.3.3 under Routing Information Sources.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC2, Desktop > Command Prompt: `ping 8.8.8.8`. On PC3: `ping 8.8.8.8`. Replies from 8.8.8.8 on both.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- A passive interface on a router-to-router link silently kills that adjacency.
- The default route arrives as an external route, O*E2, not as O.

<details>
<summary>Hints</summary>

- `default-information originate` only advertises a default route the router already has in its table.
- OSPF cost is set per interface, on the side that sends the traffic out.
- `show ip ospf interface brief` lists each interface's cost and neighbor count.

</details>

<details>
<summary>Full solution configs</summary>

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
!
interface Loopback0
 ip address 8.8.8.8 255.255.255.255
!
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
!
ip route 192.168.0.0 255.255.0.0 203.0.113.2
!
end
```

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.13.1 255.255.255.252
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 ip ospf cost 100
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 passive-interface GigabitEthernet0/2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.2.0 0.0.0.255 area 0
!
end
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
!
interface GigabitEthernet0/0
 ip address 10.0.13.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 passive-interface GigabitEthernet0/2
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.255 area 0
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW3**

```
hostname SW3
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC2 and PC3 cannot ping 8.8.8.8, and R2 and R3 show Gateway of last resort is not set, though every LAN reaches every LAN. **Fix:** On R1, under `router ospf 1`, `default-information originate`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** R3's `show ip ospf neighbor` lists only 1.1.1.1, and R2 sends traffic for 192.168.3.0/24 through R1. `show ip protocols` on R3 lists GigabitEthernet0/1 as passive. **Fix:** On R3, under `router ospf 1`, `no passive-interface g0/1` and `passive-interface g0/2`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/52-ospfv3-single-area-ipv6/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20with%20a%20default%20route%2C%20passive%20interfaces%20and%20cost.%20Four%202911%20routers%20ISP%2C%20R1%2C%20R2%20and%20R3.%20ISP%20G0%2F0%20to%20R1%20G0%2F0%20on%20203.0.113.0%2F30%20%28ISP%20.1%2C%20R1%20.2%29.%20ISP%20has%20Loopback0%208.8.8.8%2F32%20and%20the%20static%20route%20192.168.0.0%2F16%20via%20203.0.113.2.%20R1%20G0%2F1%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%2C%20R1%20G0%2F2%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20their%2010.0.x.x%20links%20and%20LANs%20but%20not%20toward%20the%20ISP%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3.%20R1%20has%20a%20static%20default%20route%20via%20203.0.113.1%20and%20advertises%20it%20into%20OSPF%20with%20default-information%20originate.%20R2%20G0%2F2%20and%20R3%20G0%2F2%20are%20passive%20interfaces.%20R2%20G0%2F0%20has%20OSPF%20cost%20100%2C%20so%20R2%20reaches%20R1%20through%20R3.%20PC2%20and%20PC3%20must%20ping%208.8.8.8.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=27-ospf-default-route-passive-interfaces-bottom).
