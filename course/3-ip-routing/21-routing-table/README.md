# Lesson 21: Reading the routing table: codes, AD, metric and longest prefix match

[Free CCNA course](../../README.md) · Part 3. IP Routing · CCNA 200-301 v2.0: 3.1

**Video:** coming

Read a full routing table and pick the next hop for any packet, the way the router does.

## What you learn

- Read route codes, administrative distance and metric
- Apply longest prefix match
- Find the default route

## Lab

- [Lab 21. Reading the routing table: codes, AD, metric and longest prefix match](../../../3-ip-routing/21-routing-table-longest-prefix-match/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 21 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. A packet to 10.1.1.5 matches 10.0.0.0/8, 10.1.0.0/16 and 10.1.1.0/24. Which route is used?
   - A) 10.0.0.0/8
   - B) 10.1.0.0/16
   - C) 10.1.1.0/24
   - D) The default route
2. What is the default administrative distance of OSPF?
   - A) 90
   - B) 100
   - C) 110
   - D) 120
3. In `[110/20]`, what is 20?
   - A) The AD
   - B) The metric
   - C) The hop count limit
   - D) The age
4. Which code marks a static default route that is the gateway of last resort?
   - A) C
   - B) L
   - C) S*
   - D) O
5. Two routes to the same prefix: static (AD 1) and OSPF (AD 110). Which goes in the table?
   - A) OSPF
   - B) Static
   - C) Both, load balanced
   - D) Neither

<details>
<summary>Answers</summary>

1. **C.** The longest prefix, /24, always wins.
2. **C.** OSPF is 110, EIGRP 90, RIP 120, static 1, connected 0.
3. **B.** The first number is AD, the second is the metric.
4. **C.** `S*` is a static route chosen as the candidate default.
5. **B.** For the same prefix, the lower AD wins.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [22. IPv4 static routes: network, host and default routes](../../3-ip-routing/22-ipv4-static-routes/)
