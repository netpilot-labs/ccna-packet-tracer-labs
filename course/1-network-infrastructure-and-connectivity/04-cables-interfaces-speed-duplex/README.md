# Lesson 04: Cables and interfaces: speed, duplex and interface errors

[Free CCNA course](../../README.md) · Part 1. Network Infrastructure and Connectivity · CCNA 200-301 v2.0: 1.1

**Video:** coming

Pick the right cable for each link, set speed and duplex by hand, and learn to read the interface counters that point to a bad link.

## What you learn

- Pick straight-through or crossover for each link
- Set and check speed and duplex
- Spot a duplex mismatch and a shut port from `show interfaces`

## Lab

- [Lab 2. Cables and interfaces: speed, duplex and interface errors](../../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 04 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Without auto-MDIX, which cable joins two switches?
   - A) Straight-through
   - B) Crossover
   - C) Rollover
   - D) Serial DCE
2. One side of a link is full duplex and the other half duplex. What does the half-duplex side usually report?
   - A) Late collisions
   - B) Giants
   - C) Input errors only on the full-duplex side
   - D) Nothing
3. Which command shows speed, duplex and status of every switch port in one table?
   - A) `show ip interface brief`
   - B) `show interfaces status`
   - C) `show vlan brief`
   - D) `show running-config`
4. `show interfaces g0/1` reports `GigabitEthernet0/1 is down, line protocol is down` and the port is not shut. What is the likely cause?
   - A) A wrong IP address
   - B) A physical problem: cable, far end or speed
   - C) An ACL
   - D) A missing route
5. What is the maximum length of a copper Ethernet run on Cat5e or Cat6 for 1000BASE-T?
   - A) 55 m
   - B) 100 m
   - C) 185 m
   - D) 550 m

<details>
<summary>Answers</summary>

1. **B.** Like devices (switch to switch) need a crossover cable when auto-MDIX is off.
2. **A.** The half-duplex side sees late collisions. The full-duplex side tends to show CRC errors and runts.
3. **B.** `show interfaces status` lists each port with its status, VLAN, duplex and speed.
4. **B.** Down/down with no `shutdown` points to layer 1: cable, far end or a speed mismatch.
5. **B.** Twisted-pair Ethernet runs are limited to 100 meters.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [05. IPv4 addressing, private ranges and a client's IP settings](../../1-network-infrastructure-and-connectivity/05-ipv4-addressing-private-ranges/)
