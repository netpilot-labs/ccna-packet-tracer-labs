# 26. OSPF on a shared LAN: DR and BDR election and the router ID: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/26-ospf-eleccion-dr-bdr-router-id/) · [Português](../../pt/26-ospf-eleicao-dr-bdr-router-id/)

![Packet Tracer workspace of the lab: R1, R2, R3, R4, SW1, SW2, SW3, PC1, PC4](images/topology.png)

Four 2911 routers share one Ethernet LAN, and OSPF elects a DR and a BDR by interface priority and router ID.

**Section:** 3. IP Routing · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 3.3 (Single-area OSPFv2 and OSPFv3).

**v1.1, last test day 2 February 2027:** 3.4 (Single-area OSPFv2).

## What you learn

- Set OSPF router IDs and interface priorities
- Predict the DR, BDR and DROTHER roles on a shared LAN
- Read FULL and 2WAY states in `show ip ospf neighbor`

## Download

| File | What it is |
|---|---|
| [`ospf-dr-bdr-election-router-id-start.pkt`](ospf-dr-bdr-election-router-id-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ospf-dr-bdr-election-router-id-solution.pkt`](ospf-dr-bdr-election-router-id-solution.pkt) | The finished lab |
| [`ospf-dr-bdr-election-router-id-broken.pkt`](ospf-dr-bdr-election-router-id-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20DR%20and%20BDR%20election%20on%20a%20shared%20LAN.%20Four%202911%20routers%20R1%2C%20R2%2C%20R3%20and%20R4%20on%20one%202960%20switch%20SW1%3A%20R1%20G0%2F0%20to%20SW1%20F0%2F1%2C%20R2%20G0%2F0%20to%20F0%2F2%2C%20R3%20G0%2F0%20to%20F0%2F3%20and%20R4%20G0%2F0%20to%20F0%2F4%2C%20LAN%2010.0.0.0%2F24%20with%20R1%20.1%2C%20R2%20.2%2C%20R3%20.3%20and%20R4%20.4.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC1%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.1.0%2F24%20%28R1%20.1%2C%20PC1%20.10%29.%20R4%20G0%2F1%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC4%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.4.0%2F24%20%28R4%20.1%2C%20PC4%20.10%29.%20Each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%2C%203.3.3.3%20and%204.4.4.4%20set%20with%20router-id.%20OSPF%20priority%20on%20G0%2F0%3A%20R1%20100%2C%20R2%2050%2C%20R3%20the%20default%201%20and%20R4%200%2C%20so%20R1%20is%20the%20DR%20and%20R2%20the%20BDR.%20PC1%20must%20ping%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=26-ospf-dr-bdr-election-router-id-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| R4 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the shared LAN on G0/0: R1 10.0.0.1/24, R2 .2, R3 .3, R4 .4.
2. Address the LANs on G0/1: R1 192.168.1.1/24 and R4 192.168.4.1/24. Give PC1 192.168.1.10 and PC4 192.168.4.10 with gateway .1.
3. On each router, `router ospf 1` with `router-id` 1.1.1.1 to 4.4.4.4 and every interface in area 0.
4. On G0/0, `ip ospf priority`: R1 100, R2 50, R3 left at 1, R4 0.
5. Ping PC4 from PC1, then read the neighbor table on each router.

## Check your work

1. On R3: `show ip ospf neighbor`. 1.1.1.1 FULL/DR, 2.2.2.2 FULL/BDR and 4.4.4.4 2WAY/DROTHER. All four routers start together when the file opens, so now and then R3 becomes BDR first and keeps the role, because OSPF does not preempt (second screenshot). Close the file without saving and open it again to repeat the election.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On R1: `show ip ospf interface g0/0`. Router ID 1.1.1.1, State DR and Priority 100. The Backup Designated Router is 2.2.2.2, or 3.3.3.3 when R3 got there first, as in this screenshot.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1, Desktop > Command Prompt: `ping 192.168.4.10`. Replies from PC4.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- A higher router ID does not take over from a sitting DR.
- Neighbors on a shared LAN must have the same subnet mask, or they never become neighbors.

<details>
<summary>Hints</summary>

- The highest priority wins. On a tie the highest router ID wins. Priority 0 never becomes DR or BDR.
- The election does not preempt: a DR keeps the role until it goes down. Use `clear ip ospf process` on all routers to re-run it.
- Two DROTHERs stop at 2WAY with each other. That is normal.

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
 ip address 10.0.0.1 255.255.255.0
 ip ospf priority 100
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.255 area 0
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
 ip address 10.0.0.2 255.255.255.0
 ip ospf priority 50
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 network 10.0.0.0 0.0.0.255 area 0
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
 ip address 10.0.0.3 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 network 10.0.0.0 0.0.0.255 area 0
!
end
```

**R4**

```
license boot module c2900 technology-package securityk9
!
hostname R4
!
interface GigabitEthernet0/0
 ip address 10.0.0.4 255.255.255.0
 ip ospf priority 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.4.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 4.4.4.4
 network 10.0.0.0 0.0.0.255 area 0
 network 192.168.4.0 0.0.0.255 area 0
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW2**

```
hostname SW2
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

1. **Symptom:** On R3, `show ip ospf neighbor` lists 4.4.4.4 as DR or BDR. `show ip ospf interface g0/0` on R4 shows Priority 255. **Fix:** On R4 G0/0, `ip ospf priority 0`, then `clear ip ospf process` on every router.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** No router lists 2.2.2.2 as a neighbor, and R2's `show ip ospf neighbor` is empty. `show ip interface g0/0` on R2 shows 10.0.0.2/25. **Fix:** On R2 G0/0, `ip address 10.0.0.2 255.255.255.0`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/25-ospf-single-area-point-to-point/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/27-ospf-default-route-passive-interfaces/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20DR%20and%20BDR%20election%20on%20a%20shared%20LAN.%20Four%202911%20routers%20R1%2C%20R2%2C%20R3%20and%20R4%20on%20one%202960%20switch%20SW1%3A%20R1%20G0%2F0%20to%20SW1%20F0%2F1%2C%20R2%20G0%2F0%20to%20F0%2F2%2C%20R3%20G0%2F0%20to%20F0%2F3%20and%20R4%20G0%2F0%20to%20F0%2F4%2C%20LAN%2010.0.0.0%2F24%20with%20R1%20.1%2C%20R2%20.2%2C%20R3%20.3%20and%20R4%20.4.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC1%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.1.0%2F24%20%28R1%20.1%2C%20PC1%20.10%29.%20R4%20G0%2F1%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC4%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.4.0%2F24%20%28R4%20.1%2C%20PC4%20.10%29.%20Each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%2C%203.3.3.3%20and%204.4.4.4%20set%20with%20router-id.%20OSPF%20priority%20on%20G0%2F0%3A%20R1%20100%2C%20R2%2050%2C%20R3%20the%20default%201%20and%20R4%200%2C%20so%20R1%20is%20the%20DR%20and%20R2%20the%20BDR.%20PC1%20must%20ping%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=26-ospf-dr-bdr-election-router-id-bottom).
