# 53. Root guard and storm control on switch ports: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/53-root-guard-y-storm-control/) · [Português](../../pt/53-root-guard-e-storm-control/)

![Packet Tracer workspace of the lab: SW1, SW2, SW3, PC1, PC2, PC3](images/topology.png)

Three switches in a line: root guard stops the last one from taking over as spanning tree root, and storm control caps broadcasts on the PC ports.

**Section:** 2. Switching and Network Access · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 2.5.d (Root guard and BPDU guard), 4.7.c (Storm control).

**v1.1, last test day 2 February 2027:** 2.5 (Rapid PVST+).

## What you learn

- Put root guard on the right port, the one that must never lead to the root
- See a port go root-inconsistent and come back by itself
- Cap broadcast traffic on an access port with `storm-control broadcast level`

## Download

| File | What it is |
|---|---|
| [`root-guard-storm-control-start.pkt`](root-guard-storm-control-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`root-guard-storm-control-solution.pkt`](root-guard-storm-control-solution.pkt) | The finished lab |
| [`root-guard-storm-control-broken.pkt`](root-guard-storm-control-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20switch%20protection%20lab%20with%20root%20guard%20and%20storm%20control.%20Three%202960%20switches%20in%20a%20line%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%20and%20SW2%20G0%2F2%20to%20SW3%20G0%2F1%2C%20both%20links%20802.1Q%20trunks.%20VLAN%2010%20USERS%20%28192.168.10.0%2F24%29%20on%20all%20three%20switches.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20the%20root%20for%20VLAN%2010%20with%20priority%204096.%20SW2%20G0%2F2%20has%20spanning-tree%20guard%20root.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20at%20192.168.10.12%20and%20PC3%20on%20SW3%20F0%2F1%20at%20192.168.10.13.%20Every%20PC%20port%20is%20an%20access%20port%20in%20VLAN%2010%20with%20spanning-tree%20portfast%2C%20spanning-tree%20bpduguard%20enable%20and%20storm-control%20broadcast%20level%2010.%20Every%20PC%20pings%20the%20other%20two.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=53-root-guard-storm-control-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tasks

Open the start file and:

1. On all three switches, create VLAN 10 USERS and set `spanning-tree mode rapid-pvst`.
2. Make SW1 G0/1, SW2 G0/1, SW2 G0/2 and SW3 G0/1 802.1Q trunks.
3. Make SW1 the root of VLAN 10 with priority 4096.
4. On SW2 G0/2, the port toward SW3, add `spanning-tree guard root`.
5. Make F0/1 on each switch an access port in VLAN 10 with PortFast, BPDU guard and `storm-control broadcast level 10`.
6. Give PC1 192.168.10.11, PC2 192.168.10.12 and PC3 192.168.10.13, all /24, and ping between them.
7. Try to take over: on SW3, `spanning-tree vlan 10 priority 0`. Watch SW2 G0/2, then undo it with `no spanning-tree vlan 10 priority`.

## Check your work

1. On PC1, Desktop > Command Prompt: `ping 192.168.10.12`, then `ping 192.168.10.13`. Replies from PC2 and PC3.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On SW2: `show spanning-tree vlan 10`. The root has priority 4106 (4096 plus VLAN 10) and is reached through G0/1. G0/2 is a designated port in forwarding.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On SW3, in configuration mode: `spanning-tree vlan 10 priority 0`. Then on SW2: `show spanning-tree vlan 10`. SW2 logs `%SPANTREE-2-ROOTGUARDBLOCK` for port 0/2, G0/2 changes to BLK, and SW1 stays the root. Packet Tracer 9.0.1 leaves the `show spanning-tree inconsistentports` list empty here, where a real switch names G0/2. Undo it on SW3 with `no spanning-tree vlan 10 priority`.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- BPDU guard shuts a port on any BPDU. Root guard lets BPDUs in and blocks only when one claims a better root.
- `storm-control broadcast level 100` sets no limit at all.

<details>
<summary>Hints</summary>

- Root guard belongs on ports that point away from the root, never on the port toward it.
- A root-inconsistent port needs no `shutdown` and `no shutdown`: it recovers when the better BPDUs stop.
- The bridge ID priority shows the VLAN number added: 4096 becomes 4106 in VLAN 10.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 4096
vlan 10
 name USERS
interface GigabitEthernet0/1
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 storm-control broadcast level 10
```

**SW2**

```
hostname SW2
spanning-tree mode rapid-pvst
vlan 10
 name USERS
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
 spanning-tree guard root
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 storm-control broadcast level 10
```

**SW3**

```
hostname SW3
spanning-tree mode rapid-pvst
vlan 10
 name USERS
interface GigabitEthernet0/1
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 storm-control broadcast level 10
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** SW2 says it is the root of VLAN 10, and `show spanning-tree inconsistentports` on it lists G0/1. In Packet Tracer 9.0.1 PC1 still pings PC2 and PC3 through the blocked port. On real switches those pings fail. **Fix:** On SW2, `no spanning-tree guard root` on G0/1 and `spanning-tree guard root` on G0/2.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** On SW2, `show running-config` has no storm-control line under F0/1. Packet Tracer does not print `storm-control broadcast level 100`, which is no limit, so a broadcast storm from PC2 is never dropped. **Fix:** On SW2 F0/1, `storm-control broadcast level 10`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20switch%20protection%20lab%20with%20root%20guard%20and%20storm%20control.%20Three%202960%20switches%20in%20a%20line%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%20and%20SW2%20G0%2F2%20to%20SW3%20G0%2F1%2C%20both%20links%20802.1Q%20trunks.%20VLAN%2010%20USERS%20%28192.168.10.0%2F24%29%20on%20all%20three%20switches.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20the%20root%20for%20VLAN%2010%20with%20priority%204096.%20SW2%20G0%2F2%20has%20spanning-tree%20guard%20root.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20at%20192.168.10.12%20and%20PC3%20on%20SW3%20F0%2F1%20at%20192.168.10.13.%20Every%20PC%20port%20is%20an%20access%20port%20in%20VLAN%2010%20with%20spanning-tree%20portfast%2C%20spanning-tree%20bpduguard%20enable%20and%20storm-control%20broadcast%20level%2010.%20Every%20PC%20pings%20the%20other%20two.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=53-root-guard-storm-control-bottom).
