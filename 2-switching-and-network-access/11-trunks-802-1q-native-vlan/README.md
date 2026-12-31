# 11. Trunks: 802.1Q, allowed VLANs and the native VLAN: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/11-troncales-802-1q-vlan-nativa/) · [Português](../../pt/11-trunks-802-1q-vlan-nativa/)

![Packet Tracer workspace of the lab: SW1, SW2, PC-A1, PC-B1, PC-A2, PC-B2](images/topology.png)

Two 2960 switches carry two VLANs over one static 802.1Q trunk with native VLAN 99 and a pruned allowed list.

**Section:** 2. Switching and Network Access · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 2.1.b (802.1Q trunks), 2.4 (Layer 2 and layer 3 connectivity with show, ping and traceroute).

**v1.1, last test day 2 February 2027:** 2.1 (VLANs), 2.2 (Trunks and 802.1Q).

## What you learn

- Build a static 802.1Q trunk and turn off DTP
- Set the native VLAN and the allowed VLANs on both ends
- Spot a native VLAN mismatch and a VLAN missing from a trunk

## Download

| File | What it is |
|---|---|
| [`trunks-802-1q-native-vlan-start.pkt`](trunks-802-1q-native-vlan-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`trunks-802-1q-native-vlan-solution.pkt`](trunks-802-1q-native-vlan-solution.pkt) | The finished lab |
| [`trunks-802-1q-native-vlan-broken.pkt`](trunks-802-1q-native-vlan-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20802.1Q%20trunk%20lab.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2099%20NATIVE%20on%20both%20switches.%20PC-A1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC-B1%20on%20SW1%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC-A2%20on%20SW2%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC-B2%20on%20SW2%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20G0%2F1%20on%20both%20switches%20is%20a%20static%20802.1Q%20trunk%20with%20switchport%20nonegotiate%2C%20native%20VLAN%2099%20and%20allowed%20VLANs%2010%2C%2020%20and%2099.%20PC-A1%20pings%20PC-A2%20and%20PC-B1%20pings%20PC-B2%20across%20the%20trunk.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=11-trunks-802-1q-native-vlan-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC-A1 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

## Tasks

Open the start file and:

1. On both switches, create VLAN 10 SALES, VLAN 20 ENG and VLAN 99 NATIVE.
2. Put F0/1 in VLAN 10 and F0/2 in VLAN 20 on both switches.
3. Make G0/1 on both switches a trunk: `switchport mode trunk`, `switchport nonegotiate`, native VLAN 99, allowed VLANs 10, 20 and 99.
4. Give PC-A1 and PC-A2 192.168.10.11 and .12, PC-B1 and PC-B2 192.168.20.11 and .12, all /24.
5. Ping PC-A2 from PC-A1 and PC-B2 from PC-B1.

## Check your work

1. On PC-A1, Desktop > Command Prompt: `ping 192.168.10.12`. On PC-B1: `ping 192.168.20.12`. Replies from PC-A2 and from PC-B2.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On SW1: `show interfaces trunk`. Gig0/1 mode on, encapsulation 802.1q, trunking, native VLAN 99, VLANs 10, 20 and 99 allowed and active.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On SW2: `show interfaces g0/1 switchport`. Administrative Mode: trunk, Negotiation of Trunking: Off, Trunking Native Mode VLAN: 99 (NATIVE).

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- A native VLAN mismatch does not drop the trunk: it logs a CDP message and leaks untagged frames between two VLANs.
- `switchport trunk allowed vlan 10,99` replaces the list. Use `allowed vlan add 20` to add one VLAN.

<details>
<summary>Hints</summary>

- Set the trunk on both ends: one side as trunk and the other as access is not a trunk.
- `switchport nonegotiate` stops DTP frames, so set the mode to trunk by hand first.
- Compare `show interfaces trunk` on both switches line by line: the native VLAN and allowed list must match.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
!
vlan 10
 name SALES
vlan 20
 name ENG
vlan 99
 name NATIVE
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
!
end
```

**SW2**

```
hostname SW2
!
vlan 10
 name SALES
vlan 20
 name ENG
vlan 99
 name NATIVE
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** SW1 and SW2 log %CDP-4-NATIVE_VLAN_MISMATCH on G0/1, and `show interfaces trunk` on SW2 shows native VLAN 1. **Fix:** On SW2 G0/1, `switchport trunk native vlan 99`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC-A1 pings PC-A2, but PC-B1 cannot ping PC-B2. `show interfaces trunk` on SW1 lists only VLANs 10 and 99 allowed. **Fix:** On SW1 G0/1, `switchport trunk allowed vlan 10,20,99`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20802.1Q%20trunk%20lab.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2099%20NATIVE%20on%20both%20switches.%20PC-A1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC-B1%20on%20SW1%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC-A2%20on%20SW2%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC-B2%20on%20SW2%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20G0%2F1%20on%20both%20switches%20is%20a%20static%20802.1Q%20trunk%20with%20switchport%20nonegotiate%2C%20native%20VLAN%2099%20and%20allowed%20VLANs%2010%2C%2020%20and%2099.%20PC-A1%20pings%20PC-A2%20and%20PC-B1%20pings%20PC-B2%20across%20the%20trunk.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=11-trunks-802-1q-native-vlan-bottom).
