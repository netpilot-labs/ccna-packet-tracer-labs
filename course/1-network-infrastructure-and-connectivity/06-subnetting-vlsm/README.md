# Lesson 06: Subnetting with VLSM: one block split across three LANs

[Free CCNA course](../../README.md) · Part 1. Network Infrastructure and Connectivity · CCNA 200-301 v2.0: 1.3

**Video:** coming

Split one address block into subnets of different sizes so every LAN gets just enough addresses.

## What you learn

- Size subnets from the largest LAN down
- Pick a mask for a given host count
- Avoid overlapping subnets

## Lab

- [Lab 5. Subnetting with VLSM: one block split across three LANs](../../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 06 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. A LAN needs 50 hosts. Which is the smallest mask that fits?
   - A) /27
   - B) /26
   - C) /25
   - D) /24
2. With VLSM, which subnet should you place first?
   - A) The smallest
   - B) The largest
   - C) The point-to-point links
   - D) Any order
3. Which mask is the usual choice for a point-to-point link between two routers?
   - A) /24
   - B) /28
   - C) /30
   - D) /32
4. You have 192.168.5.0/24. The first subnet is 192.168.5.0/25. Which is the next free subnet start?
   - A) 192.168.5.64
   - B) 192.168.5.126
   - C) 192.168.5.128
   - D) 192.168.5.129
5. Do 10.1.1.0/25 and 10.1.1.96/27 overlap?
   - A) Yes
   - B) No
   - C) Only if both are on one router
   - D) Only with VLSM off

<details>
<summary>Answers</summary>

1. **B.** A /26 gives 62 hosts. A /27 gives only 30.
2. **B.** Placing the largest first keeps every block on its boundary and avoids overlaps.
3. **C.** A /30 gives exactly two usable addresses. A /31 also works on many platforms.
4. **C.** A /25 covers 0 to 127, so the next block starts at 128.
5. **A.** 10.1.1.0/25 covers 0 to 127, which includes 96 to 127.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [07. IPv6 addressing: global, link-local, unique local and EUI-64](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing/)
