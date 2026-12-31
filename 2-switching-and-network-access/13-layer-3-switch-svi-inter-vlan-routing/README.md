# 13. Inter-VLAN routing on a layer 3 switch with SVIs: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/13-enrutamiento-inter-vlan-switch-capa-3-svi/) · [Português](../../pt/13-roteamento-entre-vlans-switch-camada-3-svi/)

![Packet Tracer workspace of the lab: MLS1, SW1, PC1, PC2, PC3, PC4, PC5](images/topology.png)

A 3560 multilayer switch routes between three VLANs with SVIs, one of them on its own ports and two over a trunk to a 2960.

**Section:** 2. Switching and Network Access · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 2.1.a (Layer 2 and layer 3 interfaces), 2.1.d (Switch virtual interfaces (SVI)), 2.4 (Layer 2 and layer 3 connectivity with show, ping and traceroute).

**v1.1, last test day 2 February 2027:** 2.1 (VLANs), 3.1 (Routing table).

## What you learn

- Turn on routing in a multilayer switch with `ip routing`
- Create SVIs as each VLAN's gateway
- Build a trunk on a 3560, which asks for its encapsulation first

## Download

| File | What it is |
|---|---|
| [`layer-3-switch-svi-inter-vlan-routing-start.pkt`](layer-3-switch-svi-inter-vlan-routing-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`layer-3-switch-svi-inter-vlan-routing-solution.pkt`](layer-3-switch-svi-inter-vlan-routing-solution.pkt) | The finished lab |
| [`layer-3-switch-svi-inter-vlan-routing-broken.pkt`](layer-3-switch-svi-inter-vlan-routing-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20inter-VLAN%20routing%20on%20a%20layer%203%20switch.%20One%203560-24PS%20multilayer%20switch%20MLS1%20and%20one%202960%20switch%20SW1%20joined%20MLS1%20G0%2F1%20to%20SW1%20G0%2F1%20as%20an%20802.1Q%20trunk%20%28switchport%20trunk%20encapsulation%20dot1q%20on%20MLS1%29.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2030%20IT%20%28192.168.30.0%2F24%29%20on%20both%20switches.%20MLS1%20has%20ip%20routing%20and%20SVIs%20Vlan10%2C%20Vlan20%20and%20Vlan30%20at%20.1%20in%20each%20VLAN.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20.11%20and%20.12%2C%20PC3%20and%20PC4%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20.11%20and%20.12%2C%20PC5%20on%20MLS1%20F0%2F1%20in%20VLAN%2030%20at%20.11%2C%20each%20with%20its%20VLAN%27s%20.1%20as%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=13-layer-3-switch-svi-inter-vlan-routing-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| MLS1 | 3560-24PS | Layer 3 switch |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| PC5 | PC-PT | PC |

## Tasks

Open the start file and:

1. On MLS1 and SW1, create VLAN 10 SALES, VLAN 20 ENG and VLAN 30 IT.
2. On SW1, put F0/1 and F0/2 in VLAN 10 and F0/3 and F0/4 in VLAN 20. On MLS1, put F0/1 in VLAN 30.
3. Make MLS1 G0/1 and SW1 G0/1 a trunk (on MLS1: `switchport trunk encapsulation dot1q` first).
4. On MLS1, `ip routing` and interfaces Vlan10, Vlan20 and Vlan30 with the .1 address of each VLAN.
5. Give each PC its .11 or .12 address and its VLAN's .1 as the gateway, then ping across VLANs.

## Check your work

1. On PC1, Desktop > Command Prompt: `ping 192.168.20.12` and `ping 192.168.30.11`. Replies from PC4 and PC5. The first ping can time out while ARP resolves.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On MLS1: `show ip route`. C routes for 192.168.10.0/24, 192.168.20.0/24 and 192.168.30.0/24 on Vlan10, Vlan20 and Vlan30.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On MLS1: `show ip interface brief`. Vlan10, Vlan20 and Vlan30 up/up with 192.168.10.1, 192.168.20.1 and 192.168.30.1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- A PC that pings its own gateway but no other VLAN points to routing being off, not to a wrong address.
- `show ip route` on a switch without `ip routing` lists no connected routes at all.

<details>
<summary>Hints</summary>

- An SVI stays down until its VLAN exists and has an active port, local or on a trunk.
- Without `ip routing`, the 3560 answers pings to each SVI but routes nothing.
- `switchport mode trunk` on a 3560 fails until the encapsulation is set.

</details>

<details>
<summary>Full solution configs</summary>

**MLS1**

```
hostname MLS1
ip routing
vlan 10
 name SALES
vlan 20
 name ENG
vlan 30
 name IT
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 30
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface Vlan30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
```

**SW1**

```
hostname SW1
vlan 10
 name SALES
vlan 20
 name ENG
vlan 30
 name IT
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1, PC2 and PC5 ping their own gateway, but no PC reaches another VLAN. `show ip route` on MLS1 has no C routes. **Fix:** On MLS1, `ip routing`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC3 and PC4 cannot ping 192.168.20.1, and `show ip interface brief` lists Vlan20 administratively down. **Fix:** On MLS1 interface Vlan20, `no shutdown`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20inter-VLAN%20routing%20on%20a%20layer%203%20switch.%20One%203560-24PS%20multilayer%20switch%20MLS1%20and%20one%202960%20switch%20SW1%20joined%20MLS1%20G0%2F1%20to%20SW1%20G0%2F1%20as%20an%20802.1Q%20trunk%20%28switchport%20trunk%20encapsulation%20dot1q%20on%20MLS1%29.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2030%20IT%20%28192.168.30.0%2F24%29%20on%20both%20switches.%20MLS1%20has%20ip%20routing%20and%20SVIs%20Vlan10%2C%20Vlan20%20and%20Vlan30%20at%20.1%20in%20each%20VLAN.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20.11%20and%20.12%2C%20PC3%20and%20PC4%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20.11%20and%20.12%2C%20PC5%20on%20MLS1%20F0%2F1%20in%20VLAN%2030%20at%20.11%2C%20each%20with%20its%20VLAN%27s%20.1%20as%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=13-layer-3-switch-svi-inter-vlan-routing-bottom).
