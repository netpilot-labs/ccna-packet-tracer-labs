# Lesson 23: A floating static route as a backup link

[Free CCNA course](../../README.md) · Part 3. IP Routing · CCNA 200-301 v2.0: 3.2.d

**Video:** coming

Add a backup path that sits unused until the main link fails, then pull the cable and watch it take over.

## What you learn

- Set an administrative distance on a static route
- Prove the backup route takes over
- Read why it does not show in the table normally

## Lab

- [Lab 23. A floating static route as a backup link](../../../3-ip-routing/23-floating-static-route-backup-link/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 23 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What makes a static route floating?
   - A) A higher administrative distance than the main route
   - B) A /32 mask
   - C) An exit interface
   - D) The `permanent` keyword
2. The main route is OSPF (AD 110). Which floating static works as its backup?
   - A) `ip route ... 1`
   - B) `ip route ... 100`
   - C) `ip route ... 120`
   - D) `ip route ... 0`
3. Where is a floating static route while the main route is up?
   - A) In the routing table, unused
   - B) In the running config only, not in the routing table
   - C) Nowhere
   - D) In the ARP table
4. What triggers the switch to the floating route?
   - A) The main route leaves the routing table
   - B) Packet loss over 10%
   - C) A manual command
   - D) High CPU
5. Which command adds a floating default route via 203.0.113.1 with AD 200?
   - A) `ip route 0.0.0.0 0.0.0.0 203.0.113.1 200`
   - B) `ip route 0.0.0.0 0.0.0.0 200 203.0.113.1`
   - C) `ip route 200 0.0.0.0 0.0.0.0 203.0.113.1`
   - D) `ip default-network 203.0.113.1 200`

<details>
<summary>Answers</summary>

1. **A.** With a higher AD it stays out of the table while the better route exists.
2. **C.** The backup needs an AD above 110.
3. **B.** It is configured but not installed until the main route disappears.
4. **A.** When the better route is removed, the floating route is installed.
5. **A.** The AD goes after the next hop.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [24. IPv6 static routing and SLAAC](../../3-ip-routing/24-ipv6-static-routing-slaac/)
