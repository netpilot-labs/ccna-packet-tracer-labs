# Lesson 02: How a switch learns: the MAC address table, flooding and aging

[Free CCNA course](../../README.md) · Part 0. Start here · CCNA 200-301 v2.0: groundwork

**Video:** [Cisco Packet Tracer: How a Switch Learns MAC Addresses (CCNA v2.0 Lesson 2)](https://www.youtube.com/watch?v=xtElorRigVA)

Watch a switch fill its MAC address table frame by frame in simulation mode, and see what it does with a frame it cannot place yet.

## What you learn

- Learn which field of a frame the switch records, and against which port
- Tell flooding from forwarding
- Read `show mac address-table` and its aging

## Lab

- [Lab 3. How a switch learns: the MAC address table, flooding and aging](../../../foundations/03-switching-mac-address-table/)

## Do this lesson

1. Watch the lesson video (the link above).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 02 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which address does a switch learn from an incoming frame?
   - A) The destination MAC
   - B) The source MAC
   - C) The source IP
   - D) The destination IP
2. A frame arrives for a MAC address the switch does not know. What does the switch do?
   - A) Drops it
   - B) Sends it back out the port it came from
   - C) Floods it out every port in the VLAN except the one it came in on
   - D) Sends an ARP request
3. What is the default MAC address table aging time on a Cisco switch?
   - A) 30 seconds
   - B) 60 seconds
   - C) 300 seconds
   - D) 3600 seconds
4. A PC sends a broadcast frame. Where does the switch send it?
   - A) Only to the default gateway
   - B) Out every port in the same VLAN except the ingress port
   - C) Out every port in every VLAN
   - D) Nowhere
5. Which command shows what the switch has learned?
   - A) `show arp`
   - B) `show mac address-table`
   - C) `show ip route`
   - D) `show cdp neighbors`

<details>
<summary>Answers</summary>

1. **B.** A switch records the source MAC against the port the frame came in on.
2. **C.** Unknown unicast is flooded within the VLAN, never back out the ingress port.
3. **C.** Dynamic entries age out after 300 seconds without traffic from that MAC.
4. **B.** Broadcasts stay inside the VLAN, the broadcast domain.
5. **B.** `show mac address-table` lists each MAC with its VLAN, type and port.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [03. TCP and UDP: a web page and a DNS lookup in simulation mode](../../0-start-here/03-tcp-and-udp/)
