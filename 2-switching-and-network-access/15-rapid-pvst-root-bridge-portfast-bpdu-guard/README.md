# 15. Rapid PVST+: root bridge, port roles, PortFast and BPDU guard: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/15-rapid-pvst-puente-raiz-portfast-bpdu-guard/) · [Português](../../pt/15-rapid-pvst-root-bridge-portfast-bpdu-guard/)

![Packet Tracer workspace of the lab: SW1, SW2, SW3, PC1, PC2, PC3, PC4](images/topology.png)

Three 2960 switches in a loop run Rapid PVST+ with a different root bridge per VLAN, and every PC port has PortFast and BPDU guard.

**Section:** 2. Switching and Network Access · **Level:** ⭐⭐ · **Time:** about 40 minutes

**CCNA 200-301 v2.0:** 2.5 (Rapid PVST+).

**v1.1, last test day 2 February 2027:** 2.5 (Rapid PVST+).

## What you learn

- Choose the root bridge per VLAN with the bridge priority
- Read root, designated and alternate port roles in `show spanning-tree`
- Protect access ports with PortFast and BPDU guard

## Download

| File | What it is |
|---|---|
| [`rapid-pvst-root-bridge-portfast-bpdu-guard-start.pkt`](rapid-pvst-root-bridge-portfast-bpdu-guard-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`rapid-pvst-root-bridge-portfast-bpdu-guard-solution.pkt`](rapid-pvst-root-bridge-portfast-bpdu-guard-solution.pkt) | The finished lab |
| [`rapid-pvst-root-bridge-portfast-bpdu-guard-broken.pkt`](rapid-pvst-root-bridge-portfast-bpdu-guard-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20Rapid%20PVST%2B%20lab.%20Three%202960%20switches%20in%20a%20triangle%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW3%20G0%2F1%2C%20SW2%20G0%2F2%20to%20SW3%20G0%2F2%2C%20every%20link%20an%20802.1Q%20trunk.%20VLAN%2010%20%28192.168.10.0%2F24%29%20and%20VLAN%2020%20%28192.168.20.0%2F24%29%20on%20all%20three.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20root%20for%20VLAN%2010%20with%20priority%204096%20and%20SW2%20is%20root%20for%20VLAN%2020%20with%20priority%204096.%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC3%20on%20SW3%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC4%20on%20SW3%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20Every%20PC%20port%20is%20an%20access%20port%20with%20spanning-tree%20portfast%20and%20spanning-tree%20bpduguard%20enable.%20PC1%20pings%20PC3%20and%20PC2%20pings%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=15-rapid-pvst-root-bridge-portfast-bpdu-guard-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tasks

Open the start file and:

1. Cable the triangle and make every switch-to-switch link a trunk.
2. Create VLAN 10 and VLAN 20 on all three switches and put each PC's port in its VLAN.
3. Set `spanning-tree mode rapid-pvst` on every switch.
4. Make SW1 the root for VLAN 10 and SW2 the root for VLAN 20 with priority 4096.
5. On every PC port, `spanning-tree portfast` and `spanning-tree bpduguard enable`.
6. Give PC1 192.168.10.11, PC3 192.168.10.12, PC2 192.168.20.11 and PC4 192.168.20.12, all /24, and ping PC3 from PC1 and PC4 from PC2.

## Check your work

1. On SW3: `show spanning-tree vlan 10`. Spanning tree enabled protocol rstp, root ID priority 4106 with SW1's MAC, one root port, one alternate port (Altn BLK).

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On SW2: `show spanning-tree vlan 20`. This bridge is the root, priority 4116, both trunk ports designated forwarding.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1, Desktop > Command Prompt: `ping 192.168.10.12`. On PC2: `ping 192.168.20.12`. Replies from PC3 and from PC4.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- `spanning-tree vlan 10 root primary` only sets a priority once. A switch given a lower priority later still takes over.
- BPDU guard shuts a port to err-disabled when a BPDU arrives. PortFast alone does not.

<details>
<summary>Hints</summary>

- The lowest bridge ID wins: priority first, then the lowest MAC.
- The priority you set is added to the VLAN number, so 4096 shows as 4106 for VLAN 10.
- The blocked port sits on the switch farthest from the root, on its path with the higher cost or bridge ID.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
vlan 10
 name VLAN10
vlan 20
 name VLAN20
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

**SW2**

```
hostname SW2
spanning-tree mode rapid-pvst
spanning-tree vlan 20 priority 4096
spanning-tree vlan 10 priority 8192
vlan 10
 name VLAN10
vlan 20
 name VLAN20
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
```

**SW3**

```
hostname SW3
spanning-tree mode rapid-pvst
vlan 10
 name VLAN10
vlan 20
 name VLAN20
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `show spanning-tree vlan 10` on every switch shows SW3 as the root, and the blocked port has moved. **Fix:** On SW3, `no spanning-tree vlan 10 priority 0` (SW3 took the root with priority 0).

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** `show spanning-tree` on SW1 says protocol ieee, while SW2 and SW3 say rstp. **Fix:** On SW1, `spanning-tree mode rapid-pvst`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/53-root-guard-storm-control/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20Rapid%20PVST%2B%20lab.%20Three%202960%20switches%20in%20a%20triangle%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW3%20G0%2F1%2C%20SW2%20G0%2F2%20to%20SW3%20G0%2F2%2C%20every%20link%20an%20802.1Q%20trunk.%20VLAN%2010%20%28192.168.10.0%2F24%29%20and%20VLAN%2020%20%28192.168.20.0%2F24%29%20on%20all%20three.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20root%20for%20VLAN%2010%20with%20priority%204096%20and%20SW2%20is%20root%20for%20VLAN%2020%20with%20priority%204096.%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC3%20on%20SW3%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC4%20on%20SW3%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20Every%20PC%20port%20is%20an%20access%20port%20with%20spanning-tree%20portfast%20and%20spanning-tree%20bpduguard%20enable.%20PC1%20pings%20PC3%20and%20PC2%20pings%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=15-rapid-pvst-root-bridge-portfast-bpdu-guard-bottom).
