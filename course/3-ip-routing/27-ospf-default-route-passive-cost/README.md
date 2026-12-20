# Lesson 27: OSPF: a default route, passive interfaces and cost

[Free CCNA course](../../README.md) · Part 3. IP Routing · CCNA 200-301 v2.0: 3.1, 3.3

**Video:** coming

Share a default route through OSPF, stop hellos on LANs, and steer traffic with cost.

## What you learn

- Advertise a default route with `default-information originate`
- Make LAN interfaces passive
- Change OSPF cost and see the path move

## Lab

- [Lab 27. OSPF: a default route, passive interfaces and cost](../../../3-ip-routing/27-ospf-default-route-passive-interfaces/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 27 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which command makes an OSPF router advertise its default route?
   - A) `default-information originate`
   - B) `redistribute static`
   - C) `ip default-network`
   - D) `network 0.0.0.0`
2. What does `passive-interface g0/1` do?
   - A) Shuts the interface
   - B) Stops OSPF hellos there but still advertises the subnet
   - C) Removes the subnet from OSPF
   - D) Sets cost to 0
3. With the default reference bandwidth of 100 Mbps, what is the cost of a GigabitEthernet link?
   - A) 1
   - B) 10
   - C) 100
   - D) 1000
4. Which interface command sets OSPF cost directly?
   - A) `ip ospf cost 50`
   - B) `bandwidth 50`
   - C) `ospf metric 50`
   - D) `ip ospf priority 50`
5. Which code does a default route learned by OSPF show in the routing table?
   - A) O*E2
   - B) S*
   - C) D*EX
   - D) C

<details>
<summary>Answers</summary>

1. **A.** `default-information originate` advertises the router's default route to its neighbors.
2. **B.** No neighbors form on a passive interface, but its network stays in OSPF.
3. **A.** 100 divided by 1000 rounds up to 1, the same as FastEthernet. Raise the reference bandwidth to tell them apart.
4. **A.** `ip ospf cost` overrides the computed cost.
5. **A.** An OSPF-advertised default shows as an external route, `O*E2` by default.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [28. OSPFv3 for IPv6: single area, beside OSPFv2](../../3-ip-routing/28-ospfv3-ipv6/)
