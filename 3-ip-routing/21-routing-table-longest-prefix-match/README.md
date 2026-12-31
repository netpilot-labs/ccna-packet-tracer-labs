# 21. Reading the routing table: codes, AD, metric and longest prefix match: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/21-tabla-de-enrutamiento-prefijo-mas-largo/) · [Português](../../pt/21-tabela-de-roteamento-prefixo-mais-longo/)

![Packet Tracer workspace of the lab: R1, R2, R3, SW1, SW2, SW3, PC1, PC2, PC3](images/topology.png)

Three 2911 routers where one destination matches two routes: an OSPF /24 through R2 and a static /16 through R3. The longest prefix wins, whatever the administrative distance.

**Section:** 3. IP Routing · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 3.1 (Routing table).

**v1.1, last test day 2 February 2027:** 3.1 (Routing table), 3.2 (Router forwarding decisions).

## What you learn

- Read the codes, administrative distance and metric in `show ip route`
- Predict which route a packet takes when two routes match: the longest prefix wins
- Follow a path hop by hop with `tracert`

## Download

| File | What it is |
|---|---|
| [`routing-table-longest-prefix-match-start.pkt`](routing-table-longest-prefix-match-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`routing-table-longest-prefix-match-solution.pkt`](routing-table-longest-prefix-match-solution.pkt) | The finished lab |
| [`routing-table-longest-prefix-match-broken.pkt`](routing-table-longest-prefix-match-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20reading%20the%20routing%20table%20and%20longest%20prefix%20match.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R1%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%20with%20one%20PC%20on%20the%20switch%20F0%2F1%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%2C%20R2%20LAN%2010.1.1.0%2F24%20with%20PC2%20at%2010.1.1.10%2C%20R3%20LAN%2010.1.2.0%2F24%20with%20PC3%20at%2010.1.2.10.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20R1%20and%20R2%20run%20OSPF%20process%201%20area%200%20on%20the%2010.0.12.0%2F30%20link%20and%20their%20LANs.%20R1%20has%20the%20static%20route%2010.1.0.0%2F16%20via%2010.0.13.2%20and%20R3%20the%20static%20route%20192.168.1.0%2F24%20via%2010.0.13.1.%20PC1%20must%20reach%20PC2%20through%20R2%20and%20PC3%20through%20R3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=21-routing-table-longest-prefix-match-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the links: R1 G0/0 10.0.12.1/30 and R2 G0/0 10.0.12.2/30, R1 G0/1 10.0.13.1/30 and R3 G0/0 10.0.13.2/30.
2. Address the LANs on G0/2: R1 192.168.1.1/24, R2 10.1.1.1/24, R3 10.1.2.1/24. Give PC1 192.168.1.10, PC2 10.1.1.10 and PC3 10.1.2.10, each with its router's .1 as the gateway.
3. Run OSPF process 1 area 0 on R1 and R2 for 10.0.12.0/30 and their LANs.
4. On R1, `ip route 10.1.0.0 255.255.0.0 10.0.13.2`. On R3, `ip route 192.168.1.0 255.255.255.0 10.0.13.1`.
5. Before you test, write down which path you expect PC1 to take to 10.1.1.10 and to 10.1.2.10.

## Check your work

1. On R1: `show ip route`. C and L routes for each connected network, O 10.1.1.0/24 [110/2] via 10.0.12.2 and S 10.1.0.0/16 [1/0] via 10.0.13.2.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC1, Desktop > Command Prompt: `tracert 10.1.1.10`. The second hop is 10.0.12.2 (R2): the /24 beats the /16, though OSPF's distance 110 is higher than the static route's 1.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1: `tracert 10.1.2.10`. The second hop is 10.0.13.2 (R3): only the /16 matches 10.1.2.10.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- A lower administrative distance does not beat a longer prefix.
- The L routes are the router's own addresses as /32s, not networks you can route to.

<details>
<summary>Hints</summary>

- Administrative distance only breaks a tie between routes to the same prefix and length. A longer prefix is a different route.
- In `[110/2]` the first number is the administrative distance and the second the metric.
- `show ip route ospf` and `show ip route static` list one source at a time.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
interface GigabitEthernet0/0
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 10.0.13.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 192.168.1.1 255.255.255.0
 no shutdown
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
ip route 10.1.0.0 255.255.0.0 10.0.13.2
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 10.1.1.1 255.255.255.0
 no shutdown
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.1.1.0 0.0.0.255 area 0
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
interface GigabitEthernet0/0
 ip address 10.0.13.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 10.1.2.1 255.255.255.0
 no shutdown
ip route 192.168.1.0 255.255.255.0 10.0.13.1
```

**SW1**

```
hostname SW1
```

**SW2**

```
hostname SW2
```

**SW3**

```
hostname SW3
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** On R1, `show ip route` has no O route for 10.1.1.0/24, and `tracert 10.1.1.10` from PC1 shows 192.168.1.1 and then only `Request timed out.`: the packets now follow the /16 to R3, which has no route back to PC1 until you fix fault 2. **Fix:** On R2, add `network 10.1.1.0 0.0.0.255 area 0` under `router ospf 1`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC1 cannot ping PC3, while R1 can. On R3, `show ip route static` lists 192.168.10.0/24 and no route to 192.168.1.0/24. **Fix:** On R3, `no ip route 192.168.10.0 255.255.255.0 10.0.13.1` and `ip route 192.168.1.0 255.255.255.0 10.0.13.1`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/22-ipv4-static-default-host-routes/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20reading%20the%20routing%20table%20and%20longest%20prefix%20match.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R1%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%20with%20one%20PC%20on%20the%20switch%20F0%2F1%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%2C%20R2%20LAN%2010.1.1.0%2F24%20with%20PC2%20at%2010.1.1.10%2C%20R3%20LAN%2010.1.2.0%2F24%20with%20PC3%20at%2010.1.2.10.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20R1%20and%20R2%20run%20OSPF%20process%201%20area%200%20on%20the%2010.0.12.0%2F30%20link%20and%20their%20LANs.%20R1%20has%20the%20static%20route%2010.1.0.0%2F16%20via%2010.0.13.2%20and%20R3%20the%20static%20route%20192.168.1.0%2F24%20via%2010.0.13.1.%20PC1%20must%20reach%20PC2%20through%20R2%20and%20PC3%20through%20R3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=21-routing-table-longest-prefix-match-bottom).
