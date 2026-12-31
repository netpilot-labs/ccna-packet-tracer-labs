# 52. OSPFv3 for IPv6: single area, beside OSPFv2: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/52-ospfv3-area-unica-ipv6/) · [Português](../../pt/52-ospfv3-area-unica-ipv6/)

![Packet Tracer workspace of the lab: R1, R2, R3, SW1, SW2, PC1, PC2](images/topology.png)

Three routers run OSPFv2 for IPv4 and OSPFv3 for IPv6 side by side in area 0, so you can compare the two line by line.

**Section:** 3. IP Routing · **Level:** ⭐⭐ · **Time:** about 40 minutes

**CCNA 200-301 v2.0:** 1.4 (IPv6 addressing and prefixes), 3.3 (Single-area OSPFv2 and OSPFv3).

**v1.1, last test day 2 February 2027:** 1.8 (IPv6 addressing and prefix), 3.4 (Single-area OSPFv2).

## What you learn

- Turn on OSPFv3 per interface with `ipv6 ospf 1 area 0`
- Set a router ID in a process that has no IPv4 address of its own
- Read `show ipv6 ospf neighbor` and `show ipv6 route` beside their IPv4 versions

## Download

| File | What it is |
|---|---|
| [`ospfv3-single-area-ipv6-start.pkt`](ospfv3-single-area-ipv6-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ospfv3-single-area-ipv6-solution.pkt`](ospfv3-single-area-ipv6-solution.pkt) | The finished lab |
| [`ospfv3-single-area-ipv6-broken.pkt`](ospfv3-single-area-ipv6-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPFv3%20on%20an%20IPv6%20network%2C%20with%20OSPFv2%20beside%20it.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3%20in%20a%20line%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F2%20to%20R3%20G0%2F1.%20Two%202960%20switches%3A%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R3%20G0%2F0%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1.%20ipv6%20unicast-routing%20on%20every%20router.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%202001%3Adb8%3A1%3A%3A1%2F64%2C%20R3%20G0%2F0%20is%20192.168.3.1%2F24%20and%202001%3Adb8%3A3%3A%3A1%2F64.%20The%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20and%202001%3Adb8%3A12%3A%3A%2F64%20with%20R1%20on%20.1%20and%20%3A%3A1%20and%20R2%20on%20.2%20and%20%3A%3A2.%20The%20R2%20to%20R3%20link%20is%2010.0.23.0%2F30%20and%202001%3Adb8%3A23%3A%3A%2F64%20with%20R2%20on%20.1%20and%20%3A%3A2%20and%20R3%20on%20.2%20and%20%3A%3A3.%20OSPFv2%20process%201%20runs%20in%20area%200%20with%20network%20statements%20under%20router%20ospf%201.%20OSPFv3%20process%201%20runs%20in%20area%200%20with%20ipv6%20ospf%201%20area%200%20on%20every%20router%20interface.%20The%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%20are%20set%20in%20both%20processes.%20PC1%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1%20and%202001%3Adb8%3A1%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A1%3A%3A1.%20PC2%20is%20192.168.3.10%20with%20the%20gateway%20192.168.3.1%20and%202001%3Adb8%3A3%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A3%3A%3A1.%20PC1%20pings%20PC2%20over%20IPv4%20and%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=52-ospfv3-single-area-ipv6-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-16: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. On every router, turn on `ipv6 unicast-routing`.
2. Address the links: R1 G0/1 10.0.12.1/30 and 2001:db8:12::1/64, R2 G0/1 10.0.12.2/30 and 2001:db8:12::2/64, R2 G0/2 10.0.23.1/30 and 2001:db8:23::2/64, R3 G0/1 10.0.23.2/30 and 2001:db8:23::3/64. Bring each interface up.
3. Address the LANs: R1 G0/0 192.168.1.1/24 and 2001:db8:1::1/64, R3 G0/0 192.168.3.1/24 and 2001:db8:3::1/64. Bring both up.
4. Run OSPFv2 process 1 with `network` statements in area 0 for every network, with the router IDs 1.1.1.1, 2.2.2.2 and 3.3.3.3.
5. Create `ipv6 router ospf 1` with the same router IDs, then add `ipv6 ospf 1 area 0` to every router interface.
6. Give PC1 192.168.1.10/24 and 2001:db8:1::10/64 with the gateways 192.168.1.1 and 2001:db8:1::1. Give PC2 192.168.3.10/24 and 2001:db8:3::10/64 with the gateways 192.168.3.1 and 2001:db8:3::1.
7. Ping PC2 from PC1 over IPv4, then over IPv6.

## Check your work

1. On PC1, Desktop > Command Prompt: `ping 2001:db8:3::10`. Replies from PC2. The first ping can time out.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R2: `show ipv6 ospf neighbor`. Two neighbors, 1.1.1.1 on G0/1 and 3.3.3.3 on G0/2, both FULL.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show ipv6 route`. An O route to 2001:DB8:3::/64, with a next hop that starts with FE80.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- An OSPFv3 router ID is still a 32-bit number written like an IPv4 address, even on an IPv6-only router.
- OSPFv2 and OSPFv3 are two processes: a neighbor in one says nothing about the other.

<details>
<summary>Hints</summary>

- OSPFv3 has no `network` command: each interface joins with its own `ipv6 ospf` line.
- OSPFv3 neighbors talk from their link-local addresses, so the next hop is an FE80 address.
- If IPv4 works and IPv6 does not, compare `show ip ospf neighbor` with `show ipv6 ospf neighbor` first.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 ipv6 address 2001:db8:1::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 ipv6 address 2001:db8:12::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 1.1.1.1
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
ipv6 unicast-routing
!
interface GigabitEthernet0/1
 ip address 10.0.12.2 255.255.255.252
 ipv6 address 2001:db8:12::2/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.23.1 255.255.255.252
 ipv6 address 2001:db8:23::2/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 2.2.2.2
!
end
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 ip address 192.168.3.1 255.255.255.0
 ipv6 address 2001:db8:3::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.2 255.255.255.252
 ipv6 address 2001:db8:23::3/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 network 192.168.3.0 0.0.0.255 area 0
 network 10.0.23.0 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 3.3.3.3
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

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1 pings PC2 over IPv4 but not over IPv6. On R2, `show ip ospf neighbor` lists R1 and R3, and `show ipv6 ospf neighbor` lists only R1. **Fix:** On R2 G0/2, `no ipv6 ospf hello-interval 5`, so both ends use 10 seconds.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** After that fix IPv6 still fails. On R3, `show ipv6 route` has no 2001:DB8:1::/64. **Fix:** On R1 G0/0, `ipv6 ospf 1 area 0`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/27-ospf-default-route-passive-interfaces/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/28-hsrp-first-hop-redundancy/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPFv3%20on%20an%20IPv6%20network%2C%20with%20OSPFv2%20beside%20it.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3%20in%20a%20line%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F2%20to%20R3%20G0%2F1.%20Two%202960%20switches%3A%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R3%20G0%2F0%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1.%20ipv6%20unicast-routing%20on%20every%20router.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%202001%3Adb8%3A1%3A%3A1%2F64%2C%20R3%20G0%2F0%20is%20192.168.3.1%2F24%20and%202001%3Adb8%3A3%3A%3A1%2F64.%20The%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20and%202001%3Adb8%3A12%3A%3A%2F64%20with%20R1%20on%20.1%20and%20%3A%3A1%20and%20R2%20on%20.2%20and%20%3A%3A2.%20The%20R2%20to%20R3%20link%20is%2010.0.23.0%2F30%20and%202001%3Adb8%3A23%3A%3A%2F64%20with%20R2%20on%20.1%20and%20%3A%3A2%20and%20R3%20on%20.2%20and%20%3A%3A3.%20OSPFv2%20process%201%20runs%20in%20area%200%20with%20network%20statements%20under%20router%20ospf%201.%20OSPFv3%20process%201%20runs%20in%20area%200%20with%20ipv6%20ospf%201%20area%200%20on%20every%20router%20interface.%20The%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%20are%20set%20in%20both%20processes.%20PC1%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1%20and%202001%3Adb8%3A1%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A1%3A%3A1.%20PC2%20is%20192.168.3.10%20with%20the%20gateway%20192.168.3.1%20and%202001%3Adb8%3A3%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A3%3A%3A1.%20PC1%20pings%20PC2%20over%20IPv4%20and%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=52-ospfv3-single-area-ipv6-bottom).
