# Lesson 16: CDP and LLDP: check the network against its documentation

[Free CCNA course](../../README.md) · Part 2. Switching and Network Access · CCNA 200-301 v2.0: 2.3

**Video:** coming

Use CDP and LLDP to map a network you cannot see, and catch where the diagram is wrong.

## What you learn

- Read `show cdp neighbors` and its detail
- Turn LLDP on and read its neighbors
- Compare discovered links with a diagram

## Lab

- [Lab 14. CDP and LLDP: map a network you cannot see](../../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 16 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which is the open standard neighbor discovery protocol?
   - A) CDP
   - B) LLDP
   - C) DTP
   - D) VTP
2. On Cisco IOS, which is on by default?
   - A) CDP
   - B) LLDP
   - C) Both
   - D) Neither
3. Which command shows a neighbor's IP address and software version?
   - A) `show cdp neighbors`
   - B) `show cdp neighbors detail`
   - C) `show cdp interface`
   - D) `show cdp traffic`
4. What is CDP's default update timer?
   - A) 30 seconds
   - B) 60 seconds
   - C) 90 seconds
   - D) 180 seconds
5. In `show cdp neighbors`, what does the Local Intrfce column tell you?
   - A) The neighbor's port
   - B) Your own port that sees the neighbor
   - C) The neighbor's VLAN
   - D) The neighbor's IP

<details>
<summary>Answers</summary>

1. **B.** LLDP is IEEE 802.1AB. CDP is Cisco proprietary.
2. **A.** CDP runs by default. LLDP needs `lldp run`.
3. **B.** The detail view adds the management address and the IOS version.
4. **B.** CDP sends every 60 seconds with a 180-second holdtime. LLDP defaults are 30 and 120.
5. **B.** Local Interface is your port. Port ID is the neighbor's port.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [17. Rapid PVST+: root bridge, port roles, PortFast and the guards](../../2-switching-and-network-access/17-rapid-pvst/)
