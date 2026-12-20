# Lesson 28: OSPFv3 for IPv6: single area, beside OSPFv2

[Free CCNA course](../../README.md) · Part 3. IP Routing · CCNA 200-301 v2.0: 3.3

**Video:** coming

Run OSPFv3 for IPv6 next to OSPFv2 for IPv4 on the same routers.

## What you learn

- Turn on OSPFv3 per interface
- Set a router ID on an IPv6-only router
- Read OSPFv3 neighbors and routes

## Lab

- [Lab 52. OSPFv3 for IPv6: single area, beside OSPFv2](../../../3-ip-routing/52-ospfv3-single-area-ipv6/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 28 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which interface command adds an interface to OSPFv3 process 1, area 0?
   - A) `ipv6 ospf 1 area 0`
   - B) `ip ospf 1 area 0`
   - C) `ospfv3 area 0`
   - D) `network ::/0 area 0`
2. What format is an OSPFv3 router ID?
   - A) 128-bit IPv6
   - B) 32-bit, written like an IPv4 address
   - C) A MAC address
   - D) A hostname
3. Which addresses do OSPFv3 neighbors use to talk to each other?
   - A) Global unicast
   - B) Link-local
   - C) Unique local
   - D) Loopback
4. Which multicast group reaches all OSPFv3 routers?
   - A) 224.0.0.5
   - B) FF02::5
   - C) FF02::1
   - D) FF02::A
5. Which command shows OSPFv3 neighbors?
   - A) `show ipv6 ospf neighbor`
   - B) `show ip ospf neighbor`
   - C) `show ipv6 neighbors`
   - D) `show ospf all`

<details>
<summary>Answers</summary>

1. **A.** OSPFv3 is enabled per interface with `ipv6 ospf <process> area <area>`.
2. **B.** It is still 32 bits. A router with no IPv4 address needs `router-id` set by hand.
3. **B.** OSPFv3 hellos come from link-local addresses.
4. **B.** FF02::5 is all OSPF routers and FF02::6 is the DRs.
5. **A.** `show ipv6 ospf neighbor` lists OSPFv3 neighbors. `show ipv6 neighbors` is the ND cache.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [29. First hop redundancy with HSRP](../../3-ip-routing/29-hsrp/)
