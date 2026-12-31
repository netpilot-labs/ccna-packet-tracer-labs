# 24. IPv6 static routing and SLAAC: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/24-enrutamiento-estatico-ipv6-slaac/) · [Português](../../pt/24-roteamento-estatico-ipv6-slaac/)

![Packet Tracer workspace of the lab: R1, R2, SW1, SW2, PC1, PC2, PC3, PC4](images/topology.png)

Two 1941 routers route IPv6 between two LANs with static routes, and every PC takes its address and gateway by SLAAC.

**Section:** 3. IP Routing · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 1.4 (IPv6 addressing and prefixes), 3.2 (IPv4 and IPv6 static routing).

**v1.1, last test day 2 February 2027:** 1.8 (IPv6 addressing and prefix), 3.3 (IPv4 and IPv6 static routing).

## What you learn

- Turn on IPv6 routing and address router interfaces with global and link-local addresses
- Let hosts build their own address with SLAAC
- Write IPv6 static routes and read `show ipv6 route`

## Download

| File | What it is |
|---|---|
| [`ipv6-static-routing-slaac-start.pkt`](ipv6-static-routing-slaac-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ipv6-static-routing-slaac-solution.pkt`](ipv6-static-routing-slaac-solution.pkt) | The finished lab |
| [`ipv6-static-routing-slaac-broken.pkt`](ipv6-static-routing-slaac-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv6%20static%20routing%20and%20SLAAC.%20Two%201941%20routers%20R1%20and%20R2%20with%20ipv6%20unicast-routing%2C%20joined%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%202001%3Adb8%3A12%3A%3A%2F64%20%28R1%202001%3Adb8%3A12%3A%3A1%2C%20R2%202001%3Adb8%3A12%3A%3A2%29.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20with%20R1%20at%202001%3Adb8%3A1%3A%3A1.%20R2%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A2%3A%3A%2F64%20with%20R2%20at%202001%3Adb8%3A2%3A%3A1.%20Link-local%20fe80%3A%3A1%20on%20both%20R1%20interfaces%20and%20fe80%3A%3A2%20on%20both%20R2%20interfaces.%20Every%20PC%20takes%20its%20IPv6%20address%20and%20gateway%20by%20SLAAC.%20R1%20has%20the%20static%20route%202001%3Adb8%3A2%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A2%20and%20R2%20the%20static%20route%202001%3Adb8%3A1%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A1.%20Every%20PC%20must%20ping%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=24-ipv6-static-routing-slaac-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 1941 | Router |
| R2 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tasks

Open the start file and:

1. On R1 and R2, `ipv6 unicast-routing`.
2. Address the link: R1 G0/0 2001:db8:12::1/64 and R2 G0/0 2001:db8:12::2/64.
3. Address the LANs on G0/1: R1 2001:db8:1::1/64, R2 2001:db8:2::1/64. Set link-local fe80::1 on both R1 interfaces and fe80::2 on both R2 interfaces.
4. On R1, `ipv6 route 2001:db8:2::/64 2001:db8:12::2`. On R2, `ipv6 route 2001:db8:1::/64 2001:db8:12::1`.
5. On every PC, Desktop > IP Configuration > IPv6 Configuration: Automatic. Then ping across.

## Check your work

1. On PC3, Desktop > Command Prompt: `ipconfig`. An IPv6 address in 2001:db8:2::/64 and default gateway FE80::2.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R1: `show ipv6 route`. S 2001:DB8:2::/64 [1/0] via 2001:DB8:12::2. Packet Tracer's 1941 does not accept `show ipv6 route static`, so read the whole table.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1: `ping` PC3's address from its `ipconfig`. Replies from PC3.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- An IPv6 static route's next hop must be a neighbor's address on a connected link.
- Every router on the path needs `ipv6 unicast-routing`, not just the first one.

<details>
<summary>Hints</summary>

- Without `ipv6 unicast-routing` a router sends no Router Advertisements, so SLAAC hosts get no prefix or gateway.
- A SLAAC host's gateway is the router's link-local address, not its global one.
- If a PC shows no address, switch it to Static and back to Automatic.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c1900 technology-package securityk9
!
hostname R1
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:12::1/64
 no shutdown
interface GigabitEthernet0/1
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:1::1/64
 no shutdown
ipv6 route 2001:db8:2::/64 2001:db8:12::2
```

**R2**

```
license boot module c1900 technology-package securityk9
!
hostname R2
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:12::2/64
 no shutdown
interface GigabitEthernet0/1
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:2::1/64
 no shutdown
ipv6 route 2001:db8:1::/64 2001:db8:12::1
```

**SW1**

```
hostname SW1
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 no shutdown
interface FastEthernet0/1
 spanning-tree portfast
!
interface FastEthernet0/2
 spanning-tree portfast
!
interface GigabitEthernet0/1
 spanning-tree portfast
!
```

**SW2**

```
hostname SW2
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 no shutdown
interface FastEthernet0/1
 spanning-tree portfast
!
interface FastEthernet0/2
 spanning-tree portfast
!
interface GigabitEthernet0/1
 spanning-tree portfast
!
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC3 and PC4 get no 2001:db8:2:: address and no gateway, while PC1 and PC2 do. **Fix:** On R2, `ipv6 unicast-routing`. Then set PC3 and PC4 back to Automatic.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

   ![Symptom 1](images/fault-1c.png)

2. **Symptom:** R1 pings 2001:db8:12::2 but not 2001:db8:2::1. `show ipv6 route` on R1 shows the next hop 2001:DB8:12::3. **Fix:** On R1, `no ipv6 route 2001:db8:2::/64 2001:db8:12::3` and `ipv6 route 2001:db8:2::/64 2001:db8:12::2`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/23-floating-static-route-backup-link/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/25-ospf-single-area-point-to-point/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv6%20static%20routing%20and%20SLAAC.%20Two%201941%20routers%20R1%20and%20R2%20with%20ipv6%20unicast-routing%2C%20joined%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%202001%3Adb8%3A12%3A%3A%2F64%20%28R1%202001%3Adb8%3A12%3A%3A1%2C%20R2%202001%3Adb8%3A12%3A%3A2%29.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20with%20R1%20at%202001%3Adb8%3A1%3A%3A1.%20R2%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A2%3A%3A%2F64%20with%20R2%20at%202001%3Adb8%3A2%3A%3A1.%20Link-local%20fe80%3A%3A1%20on%20both%20R1%20interfaces%20and%20fe80%3A%3A2%20on%20both%20R2%20interfaces.%20Every%20PC%20takes%20its%20IPv6%20address%20and%20gateway%20by%20SLAAC.%20R1%20has%20the%20static%20route%202001%3Adb8%3A2%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A2%20and%20R2%20the%20static%20route%202001%3Adb8%3A1%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A1.%20Every%20PC%20must%20ping%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=24-ipv6-static-routing-slaac-bottom).
