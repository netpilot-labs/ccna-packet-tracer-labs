# Lesson 25: Single-area OSPF: neighbors on point-to-point links

[Free CCNA course](../../README.md) · Part 3. IP Routing · CCNA 200-301 v2.0: 3.3

**Video:** coming

Bring up OSPF on three routers joined by point-to-point links and get every neighbor to Full.

## What you learn

- Turn on OSPF with network statements or interface commands
- Check neighbors and their state
- List what must match for neighbors to form

## Lab

- [Lab 25. Single-area OSPF: neighbors on point-to-point links](../../../3-ip-routing/25-ospf-single-area-point-to-point/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 25 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which must match for two OSPF routers to become neighbors?
   - A) Router ID
   - B) Process ID
   - C) Area, subnet, hello and dead timers
   - D) Hostname
2. What are the default OSPF hello and dead timers on point-to-point and broadcast links?
   - A) 5 and 20
   - B) 10 and 40
   - C) 30 and 120
   - D) 60 and 180
3. Which state should neighbors on a point-to-point link reach?
   - A) 2-Way
   - B) ExStart
   - C) Full
   - D) Init
4. Which command shows OSPF neighbors and their state?
   - A) `show ip ospf neighbor`
   - B) `show ip ospf database`
   - C) `show ip protocols`
   - D) `show ip route ospf`
5. Which interface command adds G0/0 to OSPF process 1 in area 0?
   - A) `ip ospf 1 area 0`
   - B) `router ospf 1 area 0`
   - C) `ospf area 0`
   - D) `network area 0`

<details>
<summary>Answers</summary>

1. **C.** Area, subnet and mask, timers, authentication and the stub flag must match. The process ID is local.
2. **B.** Hello every 10 seconds, dead after 40.
3. **C.** Point-to-point neighbors have no DR and go to Full.
4. **A.** `show ip ospf neighbor` lists neighbor ID, state and interface.
5. **A.** `ip ospf 1 area 0` on the interface is the same as a matching network statement.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [26. OSPF on a shared LAN: DR and BDR election and the router ID](../../3-ip-routing/26-ospf-dr-bdr-router-id/)
