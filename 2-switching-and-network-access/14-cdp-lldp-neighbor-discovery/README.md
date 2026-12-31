# 14. CDP and LLDP: map a network you cannot see: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/14-cdp-lldp-descubrimiento-de-vecinos/) · [Português](../../pt/14-cdp-lldp-descoberta-de-vizinhos/)

![Packet Tracer workspace of the lab: R1, R2, SW1, SW2, PC1](images/topology.png)

Two routers, two switches and a PC in one subnet, mapped from the command line with CDP and LLDP.

**Section:** 2. Switching and Network Access · **Level:** ⭐ · **Time:** about 20 minutes

**CCNA 200-301 v2.0:** 2.3 (CDP and LLDP against the documentation).

**v1.1, last test day 2 February 2027:** 2.3 (CDP and LLDP).

## What you learn

- Read `show cdp neighbors` and `show cdp neighbors detail` to draw a topology
- Turn on LLDP and read `show lldp neighbors`
- Turn CDP off for a device or a single port and see what disappears

## Download

| File | What it is |
|---|---|
| [`cdp-lldp-neighbor-discovery-start.pkt`](cdp-lldp-neighbor-discovery-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`cdp-lldp-neighbor-discovery-solution.pkt`](cdp-lldp-neighbor-discovery-solution.pkt) | The finished lab |
| [`cdp-lldp-neighbor-discovery-broken.pkt`](cdp-lldp-neighbor-discovery-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20CDP%20and%20LLDP%20neighbor%20discovery%20lab.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%20and%20one%20PC%20PC1%2C%20all%20in%20192.168.1.0%2F24.%20R1%20G0%2F0%20%28192.168.1.1%29%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20R2%20G0%2F0%20%28192.168.1.2%29%20to%20SW2%20F0%2F24%2C%20PC1%20%28192.168.1.100%2C%20gateway%20192.168.1.1%29%20on%20SW1%20F0%2F1.%20SW1%20interface%20Vlan1%20192.168.1.11%20and%20SW2%20interface%20Vlan1%20192.168.1.12.%20CDP%20runs%20on%20every%20device%20and%20lldp%20run%20is%20set%20on%20R1%2C%20R2%2C%20SW1%20and%20SW2.%20PC1%20must%20ping%20every%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=14-cdp-lldp-neighbor-discovery-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |

## Tasks

Open the start file and:

1. Cable and address the devices: R1 G0/0 192.168.1.1, R2 G0/0 192.168.1.2, SW1 Vlan1 .11, SW2 Vlan1 .12, PC1 .100 with gateway .1.
2. Leave CDP on everywhere (it is on by default).
3. Run `lldp run` on R1, R2, SW1 and SW2.
4. Without looking at the workspace, draw the topology from `show cdp neighbors` on SW1 and SW2.
5. Find R2's address from SW2 with `show cdp neighbors detail`.

## Check your work

1. On SW1: `show cdp neighbors`. R1 on Gig 0/1 (port Gig 0/0) and SW2 on Gig 0/2 (port Gig 0/1).

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On SW2: `show cdp neighbors detail`. R2 on Fas 0/24 with IP address 192.168.1.2 and its IOS version.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show lldp neighbors`. SW1 on Gig0/0 with its port Gig0/1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- `no cdp run` turns CDP off for the whole device, `no cdp enable` for one interface.
- A PC sends no CDP, so it never shows in a switch's neighbor list.

<details>
<summary>Hints</summary>

- CDP and LLDP only see directly connected devices. SW1 never lists R2.
- `show cdp neighbors` names the local port first and the neighbor's port last.
- Neighbor entries take up to a minute to show after a change.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
cdp run
lldp run
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
cdp run
lldp run
interface GigabitEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
```

**SW1**

```
hostname SW1
cdp run
lldp run
interface Vlan1
 ip address 192.168.1.11 255.255.255.0
 no shutdown
ip default-gateway 192.168.1.1
```

**SW2**

```
hostname SW2
cdp run
lldp run
interface Vlan1
 ip address 192.168.1.12 255.255.255.0
 no shutdown
ip default-gateway 192.168.1.1
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `show cdp neighbors` on SW2 does not list R2, while R2 answers pings. **Fix:** On R2, `cdp run`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** SW1 and SW2 do not list each other in `show cdp neighbors`, though PC1 pings SW2. **Fix:** On SW1 G0/2, `cdp enable`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

3. **Symptom:** `show lldp neighbors` on SW1 lists SW2 but not R1. **Fix:** On R1, `lldp run`.

   ![Symptom 3](images/fault-3.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20CDP%20and%20LLDP%20neighbor%20discovery%20lab.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%20and%20one%20PC%20PC1%2C%20all%20in%20192.168.1.0%2F24.%20R1%20G0%2F0%20%28192.168.1.1%29%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20R2%20G0%2F0%20%28192.168.1.2%29%20to%20SW2%20F0%2F24%2C%20PC1%20%28192.168.1.100%2C%20gateway%20192.168.1.1%29%20on%20SW1%20F0%2F1.%20SW1%20interface%20Vlan1%20192.168.1.11%20and%20SW2%20interface%20Vlan1%20192.168.1.12.%20CDP%20runs%20on%20every%20device%20and%20lldp%20run%20is%20set%20on%20R1%2C%20R2%2C%20SW1%20and%20SW2.%20PC1%20must%20ping%20every%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=14-cdp-lldp-neighbor-discovery-bottom).
