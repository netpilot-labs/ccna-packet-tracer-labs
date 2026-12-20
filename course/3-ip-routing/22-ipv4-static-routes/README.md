# Lesson 22: IPv4 static routes: network, host and default routes

[Free CCNA course](../../README.md) · Part 3. IP Routing · CCNA 200-301 v2.0: 3.2

**Video:** coming

Write static routes for a network, a single host and the default route, then find the one that sends traffic the wrong way.

## What you learn

- Write network, host and default static routes
- Choose a next-hop address or an exit interface
- Check that return routes exist

## Lab

- [Lab 22. IPv4 static routes: network, host and default routes](../../../3-ip-routing/22-ipv4-static-default-host-routes/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 22 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which is a default static route?
   - A) `ip route 0.0.0.0 255.255.255.255 10.0.0.1`
   - B) `ip route 0.0.0.0 0.0.0.0 10.0.0.1`
   - C) `ip default-gateway 10.0.0.1`
   - D) `ip route 10.0.0.0 0.0.0.0 10.0.0.1`
2. Which mask makes a host route?
   - A) /24
   - B) /30
   - C) /31
   - D) /32
3. R1 has a route to R2's LAN and pings fail from R1's LAN to R2's LAN. What is likely missing?
   - A) A route on R2 back to R1's LAN
   - B) A default route on R1
   - C) A loopback
   - D) DHCP
4. What is the default AD of a static route?
   - A) 0
   - B) 1
   - C) 5
   - D) 110
5. Which command shows only static routes?
   - A) `show ip route static`
   - B) `show static`
   - C) `show ip static`
   - D) `show running-config route`

<details>
<summary>Answers</summary>

1. **B.** Destination 0.0.0.0 with mask 0.0.0.0 matches everything.
2. **D.** 255.255.255.255 matches exactly one address.
3. **A.** Every ping needs a way back. Static routing must be done on both sides.
4. **B.** Static routes have AD 1.
5. **A.** `show ip route static` filters the table to static entries.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [23. A floating static route as a backup link](../../3-ip-routing/23-floating-static-route/)
