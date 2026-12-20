# Lesson 24: IPv6 static routing and SLAAC

[Free CCNA course](../../README.md) · Part 3. IP Routing · CCNA 200-301 v2.0: 1.4, 3.2

**Video:** coming

Route IPv6 between two sites with static routes and let the hosts address themselves with SLAAC.

## What you learn

- Write IPv6 static and default routes
- Use a link-local next hop correctly
- Watch hosts build addresses with SLAAC

## Lab

- [Lab 24. IPv6 static routing and SLAAC](../../../3-ip-routing/24-ipv6-static-routing-slaac/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 24 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which is an IPv6 default route?
   - A) `ipv6 route ::/0 2001:db8::1`
   - B) `ipv6 route ::/128 2001:db8::1`
   - C) `ip route ::/0 2001:db8::1`
   - D) `ipv6 default ::1`
2. A static route uses a link-local next hop. What else must it include?
   - A) The AD
   - B) The exit interface
   - C) A /64 mask
   - D) Nothing
3. How does a host get its prefix with SLAAC?
   - A) From a DHCPv6 server
   - B) From router advertisements
   - C) From DNS
   - D) From ARP
4. Which command must be on for a router to send router advertisements and route IPv6?
   - A) `ipv6 enable`
   - B) `ipv6 unicast-routing`
   - C) `ipv6 nd ra`
   - D) `ip routing`
5. Which protocol replaces ARP in IPv6?
   - A) ICMPv6 Neighbor Discovery
   - B) DHCPv6
   - C) RARP
   - D) LLDP

<details>
<summary>Answers</summary>

1. **A.** `::/0` matches every IPv6 destination.
2. **B.** Link-local addresses are only unique per link, so the router needs the interface.
3. **B.** Routers advertise the prefix in RA messages and the host builds its own address.
4. **B.** With `ipv6 unicast-routing` the router forwards IPv6 and sends RAs.
5. **A.** Neighbor Solicitation and Neighbor Advertisement do ARP's job.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [25. Single-area OSPF: neighbors on point-to-point links](../../3-ip-routing/25-ospf-point-to-point/)
