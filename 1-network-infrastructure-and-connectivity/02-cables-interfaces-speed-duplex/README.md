# 2. Cables and interfaces: speed, duplex and interface errors: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/02-cables-interfaces-velocidad-duplex/) · [Português](../../pt/02-cabos-interfaces-velocidade-duplex/)

![Packet Tracer workspace of the lab: SW1, SW2, PC1, PC2](images/topology.png)

Two switches on a cross-over link and two PCs: set speed and duplex by hand, shut the unused ports, and read the interface counters.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐ · **Time:** about 25 minutes

**CCNA 200-301 v2.0:** 1.1 (Interface and cable issues).

**v1.1, last test day 2 February 2027:** 1.3 (Interface and cabling types), 1.4 (Interface and cable issues).

## What you learn

- Pick the cable for each link: straight-through to a PC, cross-over between two switches
- Set speed and duplex and read them in `show interfaces status`
- Spot a duplex mismatch and a shut port from the interface output

## Download

| File | What it is |
|---|---|
| [`cables-interfaces-speed-duplex-start.pkt`](cables-interfaces-speed-duplex-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`cables-interfaces-speed-duplex-solution.pkt`](cables-interfaces-speed-duplex-solution.pkt) | The finished lab |
| [`cables-interfaces-speed-duplex-broken.pkt`](cables-interfaces-speed-duplex-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20cables%2C%20interfaces%2C%20speed%20and%20duplex.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20F0%2F24%20to%20SW2%20F0%2F24%20with%20a%20copper%20cross-over%20cable.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1%20with%20straight-through%20cables%2C%20addresses%20192.168.1.10%20and%20192.168.1.11%20in%20192.168.1.0%2F24.%20On%20both%20switches%20F0%2F24%20has%20speed%20100%2C%20duplex%20full%20and%20the%20description%20link%20to%20the%20other%20switch%2C%20and%20the%20unused%20ports%20F0%2F2%20to%20F0%2F23%20are%20shut%20down.%20PC1%20must%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=02-cables-interfaces-speed-duplex-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Check the cables: PCs on straight-through, F0/24 to F0/24 on a cross-over.
2. On both switches, set F0/24 to `speed 100` and `duplex full` with a description.
3. Shut down the unused ports F0/2 to F0/23 with `interface range`.
4. Give PC1 192.168.1.10/24 and PC2 192.168.1.11/24.
5. Ping PC2 from PC1.

## Check your work

1. On PC1, Desktop > Command Prompt: `ping 192.168.1.11`. Replies from PC2.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On SW1: `show interfaces status`. F0/24 connected, full, 100. F0/2 to F0/23 disabled.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On SW1: `show interfaces f0/24`. Full-duplex, 100Mb/s, and no rising error counters.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- On real switches a half and full mismatch leaves the link up: the cost is late collisions and slow traffic. Packet Tracer takes the link down instead.
- A shut port shows administratively down. Fix it with `no shutdown`, not with a new cable.

<details>
<summary>Hints</summary>

- `interface range f0/2 - 23` configures all the unused ports at once.
- Set speed and duplex the same on both ends of a link, or leave both on auto.
- In Packet Tracer the link light turns green when both ends are up and the cable is right.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/24
 description link to the other switch
 speed 100
 duplex full
!
interface FastEthernet0/2
 shutdown
interface FastEthernet0/3
 shutdown
interface FastEthernet0/4
 shutdown
interface FastEthernet0/5
 shutdown
interface FastEthernet0/6
 shutdown
interface FastEthernet0/7
 shutdown
interface FastEthernet0/8
 shutdown
interface FastEthernet0/9
 shutdown
interface FastEthernet0/10
 shutdown
interface FastEthernet0/11
 shutdown
interface FastEthernet0/12
 shutdown
interface FastEthernet0/13
 shutdown
interface FastEthernet0/14
 shutdown
interface FastEthernet0/15
 shutdown
interface FastEthernet0/16
 shutdown
interface FastEthernet0/17
 shutdown
interface FastEthernet0/18
 shutdown
interface FastEthernet0/19
 shutdown
interface FastEthernet0/20
 shutdown
interface FastEthernet0/21
 shutdown
interface FastEthernet0/22
 shutdown
interface FastEthernet0/23
 shutdown
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/24
 description link to the other switch
 speed 100
 duplex full
!
interface FastEthernet0/2
 shutdown
interface FastEthernet0/3
 shutdown
interface FastEthernet0/4
 shutdown
interface FastEthernet0/5
 shutdown
interface FastEthernet0/6
 shutdown
interface FastEthernet0/7
 shutdown
interface FastEthernet0/8
 shutdown
interface FastEthernet0/9
 shutdown
interface FastEthernet0/10
 shutdown
interface FastEthernet0/11
 shutdown
interface FastEthernet0/12
 shutdown
interface FastEthernet0/13
 shutdown
interface FastEthernet0/14
 shutdown
interface FastEthernet0/15
 shutdown
interface FastEthernet0/16
 shutdown
interface FastEthernet0/17
 shutdown
interface FastEthernet0/18
 shutdown
interface FastEthernet0/19
 shutdown
interface FastEthernet0/20
 shutdown
interface FastEthernet0/21
 shutdown
interface FastEthernet0/22
 shutdown
interface FastEthernet0/23
 shutdown
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** The link between SW1 and SW2 is down, and `show interfaces f0/24` on SW1 says half-duplex. **Fix:** On SW1 F0/24, `duplex full`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC1 cannot ping PC2, and `show interfaces f0/1` on SW2 says administratively down. **Fix:** On SW2 F0/1, `no shutdown`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/) · [All CCNA labs](../../README.md) · [Next →](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20cables%2C%20interfaces%2C%20speed%20and%20duplex.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20F0%2F24%20to%20SW2%20F0%2F24%20with%20a%20copper%20cross-over%20cable.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1%20with%20straight-through%20cables%2C%20addresses%20192.168.1.10%20and%20192.168.1.11%20in%20192.168.1.0%2F24.%20On%20both%20switches%20F0%2F24%20has%20speed%20100%2C%20duplex%20full%20and%20the%20description%20link%20to%20the%20other%20switch%2C%20and%20the%20unused%20ports%20F0%2F2%20to%20F0%2F23%20are%20shut%20down.%20PC1%20must%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=02-cables-interfaces-speed-duplex-bottom).
