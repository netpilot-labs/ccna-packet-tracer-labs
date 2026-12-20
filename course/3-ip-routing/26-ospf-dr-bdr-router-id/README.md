# Lesson 26: OSPF on a shared LAN: DR and BDR election and the router ID

[Free CCNA course](../../README.md) · Part 3. IP Routing · CCNA 200-301 v2.0: 3.3

**Video:** coming

Put four routers on one LAN, predict the DR and BDR, then change the outcome with priority and router ID.

## What you learn

- Predict the DR and BDR election
- Set the OSPF priority and router ID
- Read 2-Way and Full on a shared LAN

## Lab

- [Lab 26. OSPF on a shared LAN: DR and BDR election and the router ID](../../../3-ip-routing/26-ospf-dr-bdr-election-router-id/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 26 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. How is the OSPF router ID chosen when none is set by hand?
   - A) Lowest interface IP
   - B) Highest loopback IP, then highest active interface IP
   - C) The MAC address
   - D) The process ID
2. Which router becomes DR?
   - A) Lowest priority
   - B) Highest priority, then highest router ID
   - C) The first one booted, always
   - D) Lowest router ID
3. What does an OSPF priority of 0 do?
   - A) Makes the router DR
   - B) Keeps the router from ever being DR or BDR
   - C) Turns OSPF off on that interface
   - D) Sets the default
4. Two DROTHER routers on the same LAN. Which neighbor state do they stay in with each other?
   - A) Full
   - B) 2-Way
   - C) Down
   - D) Loading
5. You change the router ID with `router-id`. What makes it take effect?
   - A) Nothing, it is immediate
   - B) `clear ip ospf process` or a reload
   - C) `no shutdown` on the loopback
   - D) `write memory`

<details>
<summary>Answers</summary>

1. **B.** Manual router-id first, then the highest loopback, then the highest active interface address.
2. **B.** Highest priority wins, and router ID breaks a tie. A DR already in place is not replaced by a better router.
3. **B.** Priority 0 means never DR or BDR. The default is 1.
4. **B.** DROTHERs reach Full only with the DR and BDR, and stay 2-Way with each other.
5. **B.** A running OSPF process keeps its router ID until it is reset.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [27. OSPF: a default route, passive interfaces and cost](../../3-ip-routing/27-ospf-default-route-passive-cost/)
