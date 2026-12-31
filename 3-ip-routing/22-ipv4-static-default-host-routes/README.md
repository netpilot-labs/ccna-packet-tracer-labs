# 22. IPv4 static routes: network, host and default routes: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/22-rutas-estaticas-ipv4-red-host-por-defecto/) · [Português](../../pt/22-rotas-estaticas-ipv4-rede-host-padrao/)

![Packet Tracer workspace of the lab: R1, R2, R3, SW1, SW2, SW3, SRV1, PC1, PC2](images/topology.png)

Three 2911 routers in a line with no routing protocol: a stub router with only a default route, a host route to one server and network routes back.

**Section:** 3. IP Routing · **Level:** ⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 3.2 (IPv4 and IPv6 static routing).

**v1.1, last test day 2 February 2027:** 3.3 (IPv4 and IPv6 static routing).

## What you learn

- Write network, host (/32) and default static routes
- Choose a default route for a stub network with one way out
- Read the S and S* entries in `show ip route`

## Download

| File | What it is |
|---|---|
| [`ipv4-static-default-host-routes-start.pkt`](ipv4-static-default-host-routes-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ipv4-static-default-host-routes-solution.pkt`](ipv4-static-default-host-routes-solution.pkt) | The finished lab |
| [`ipv4-static-default-host-routes-broken.pkt`](ipv4-static-default-host-routes-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv4%20static%20routes%3A%20network%2C%20host%20and%20default%20routes.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%20on%20SW1%20F0%2F1%2C%20R2%20LAN%20192.168.2.0%2F24%20with%20PC2%20at%20192.168.2.10%20on%20SW2%20F0%2F1%2C%20R3%20LAN%20203.0.113.0%2F24%20with%20server%20SRV1%20at%20203.0.113.10%20on%20SW3%20F0%2F1%20running%20a%20web%20page.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20host%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20No%20dynamic%20routing.%20R1%20has%20only%20a%20default%20route%20via%2010.0.12.2.%20R2%20has%20the%20network%20route%20192.168.1.0%2F24%20via%2010.0.12.1%20and%20the%20host%20route%20203.0.113.10%2F32%20via%2010.0.23.2%2C%20and%20no%20other%20route%20into%20203.0.113.0%2F24.%20R3%20has%20the%20network%20routes%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20via%2010.0.23.1.%20PC1%20and%20PC2%20must%20ping%20each%20other%20and%20open%20SRV1%27s%20web%20page.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=22-ipv4-static-default-host-routes-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the links: R1 G0/0 10.0.12.1/30 and R2 G0/0 10.0.12.2/30, R2 G0/1 10.0.23.1/30 and R3 G0/0 10.0.23.2/30.
2. Address the LANs on G0/2: R1 192.168.1.1/24, R2 192.168.2.1/24, R3 203.0.113.1/24. Give PC1 192.168.1.10, PC2 192.168.2.10 and SRV1 203.0.113.10, each with its router's .1 as the gateway, and turn on SRV1's HTTP service.
3. On R1, one default route: `ip route 0.0.0.0 0.0.0.0 10.0.12.2`.
4. On R2, the network route to 192.168.1.0/24 via 10.0.12.1 and only the host route `ip route 203.0.113.10 255.255.255.255 10.0.23.2` toward R3's LAN.
5. On R3, network routes to 192.168.1.0/24 and 192.168.2.0/24 via 10.0.23.1. Then ping and open SRV1's page from both PCs.

## Check your work

1. On R1: `show ip route`. S* 0.0.0.0/0 [1/0] via 10.0.12.2 and Gateway of last resort is 10.0.12.2.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R2: `show ip route static`. S 192.168.1.0/24 [1/0] via 10.0.12.1 and S 203.0.113.10/32 [1/0] via 10.0.23.2.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1, Desktop > Web Browser: `http://203.0.113.10`. On PC2, Command Prompt: `ping 192.168.1.10`. SRV1's web page opens, and PC1 replies to PC2. The first pings can time out while the routers learn MAC addresses (ARP): ping again.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- R2 has no route to 203.0.113.1, only to .10, so `ping 203.0.113.1` from R2 fails. That is the host route doing its job.
- A default route on a router in the middle of the network can loop traffic between two routers.

<details>
<summary>Hints</summary>

- A host route uses the mask 255.255.255.255.
- A static route only works one way: every router on the path needs a route back.
- `show ip route` names the gateway of last resort once a default route is in the table.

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
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.2
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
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
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 203.0.113.10 255.255.255.255 10.0.23.2
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
!
interface GigabitEthernet0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 203.0.113.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.23.1
ip route 192.168.2.0 255.255.255.0 10.0.23.1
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

1. **Symptom:** PC1 pings its gateway and 10.0.12.2, but nothing past R2. On R1, `show ip route` says Gateway of last resort is not set. **Fix:** On R1, `ip route 0.0.0.0 0.0.0.0 10.0.12.2`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC2 cannot ping or open 203.0.113.10. On R2, `show ip route static` lists 203.0.113.100/32. **Fix:** On R2, `no ip route 203.0.113.100 255.255.255.255 10.0.23.2` and `ip route 203.0.113.10 255.255.255.255 10.0.23.2`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/21-routing-table-longest-prefix-match/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/23-floating-static-route-backup-link/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv4%20static%20routes%3A%20network%2C%20host%20and%20default%20routes.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%20on%20SW1%20F0%2F1%2C%20R2%20LAN%20192.168.2.0%2F24%20with%20PC2%20at%20192.168.2.10%20on%20SW2%20F0%2F1%2C%20R3%20LAN%20203.0.113.0%2F24%20with%20server%20SRV1%20at%20203.0.113.10%20on%20SW3%20F0%2F1%20running%20a%20web%20page.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20host%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20No%20dynamic%20routing.%20R1%20has%20only%20a%20default%20route%20via%2010.0.12.2.%20R2%20has%20the%20network%20route%20192.168.1.0%2F24%20via%2010.0.12.1%20and%20the%20host%20route%20203.0.113.10%2F32%20via%2010.0.23.2%2C%20and%20no%20other%20route%20into%20203.0.113.0%2F24.%20R3%20has%20the%20network%20routes%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20via%2010.0.23.1.%20PC1%20and%20PC2%20must%20ping%20each%20other%20and%20open%20SRV1%27s%20web%20page.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=22-ipv4-static-default-host-routes-bottom).
