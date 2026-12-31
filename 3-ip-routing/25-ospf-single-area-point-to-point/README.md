# 25. Single-area OSPF: neighbors on point-to-point links: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/25-ospf-area-unica-punto-a-punto/) · [Português](../../pt/25-ospf-area-unica-ponto-a-ponto/)

![Packet Tracer workspace of the lab: R1, R2, R3, SW1, SW3, PC1, PC3](images/topology.png)

Three 2911 routers in a line run single-area OSPF with point-to-point links between them, set router IDs and passive LAN interfaces.

**Section:** 3. IP Routing · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 3.3 (Single-area OSPFv2 and OSPFv3).

**v1.1, last test day 2 February 2027:** 3.4 (Single-area OSPFv2).

## What you learn

- Turn on OSPFv2 in area 0 and set the router ID
- Make Ethernet router links point-to-point so no DR is elected
- Read `show ip ospf neighbor` and the O routes in `show ip route`

## Download

| File | What it is |
|---|---|
| [`ospf-single-area-point-to-point-start.pkt`](ospf-single-area-point-to-point-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ospf-single-area-point-to-point-solution.pkt`](ospf-single-area-point-to-point-solution.pkt) | The finished lab |
| [`ospf-single-area-point-to-point-broken.pkt`](ospf-single-area-point-to-point-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20single-area%20OSPF%20on%20point-to-point%20links.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%2C%20ip%20ospf%20network%20point-to-point%20on%20all%20four%20router-to-router%20interfaces%2C%20and%20the%20two%20LAN%20interfaces%20passive.%20PC1%20must%20ping%20PC3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=25-ospf-single-area-point-to-point-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the links: R1 G0/0 10.0.12.1/30 and R2 G0/0 10.0.12.2/30, R2 G0/1 10.0.23.1/30 and R3 G0/0 10.0.23.2/30.
2. Address the LANs on G0/2: R1 192.168.1.1/24, R3 192.168.3.1/24. Give PC1 192.168.1.10 and PC3 192.168.3.10 with gateway .1.
3. On each router, `router ospf 1` with router ID 1.1.1.1, 2.2.2.2 or 3.3.3.3, and every interface in area 0: `ip ospf 1 area 0` on the interface (the solution file) or a `network` line under `router ospf 1` (the broken file). Both do the same.
4. On the four router-to-router interfaces, `ip ospf network point-to-point`. Make R1 G0/2 and R3 G0/2 passive.
5. Ping PC3 from PC1.

## Check your work

1. On R2: `show ip ospf neighbor`. 1.1.1.1 and 3.3.3.3 in state FULL/ - (no DR or BDR on a point-to-point link).

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R1: `show ip route ospf`. O 10.0.23.0/30 and O 192.168.3.0/24 via 10.0.12.2.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1, Desktop > Command Prompt: `ping 192.168.3.10`. Replies from PC3. The first pings can time out while the routers learn MAC addresses (ARP): ping again.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- Both ends of a link must use the same network type, or routes can fail even with a FULL neighbor.
- A passive interface still has its network advertised. It just sends no hellos.

<details>
<summary>Hints</summary>

- Neighbors must agree on area, subnet, hello and dead timers, and network type.
- `show ip ospf interface g0/0` shows the network type, the timers and the area.
- Clear the process with `clear ip ospf process` after you change a router ID.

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
 ip address 10.0.12.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.1.1 255.255.255.0
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/2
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
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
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
 ip address 10.0.23.2 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.0
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 passive-interface GigabitEthernet0/2
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW3**

```
hostname SW3
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** R1's `show ip ospf neighbor` is empty and PC1 cannot ping PC3. `show ip ospf interface g0/0` on R2 shows Hello 5. **Fix:** On R2 G0/0, `no ip ospf hello-interval 5` (back to 10, as on R1).

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

   ![Symptom 1](images/fault-1c.png)

2. **Symptom:** R3's `show ip ospf neighbor` is empty, and R2 lists no neighbor on G0/1. On R3, `show ip ospf interface g0/0` says Area 1. **Fix:** On R3, under `router ospf 1`, put 10.0.23.0 0.0.0.3 in area 0 instead of area 1.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/24-ipv6-static-routing-slaac/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20single-area%20OSPF%20on%20point-to-point%20links.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%2C%20ip%20ospf%20network%20point-to-point%20on%20all%20four%20router-to-router%20interfaces%2C%20and%20the%20two%20LAN%20interfaces%20passive.%20PC1%20must%20ping%20PC3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=25-ospf-single-area-point-to-point-bottom).
