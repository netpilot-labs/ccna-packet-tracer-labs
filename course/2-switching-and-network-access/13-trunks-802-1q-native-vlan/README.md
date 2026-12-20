# Lesson 13: Trunks: 802.1Q, allowed VLANs and the native VLAN

[Free CCNA course](../../README.md) · Part 2. Switching and Network Access · CCNA 200-301 v2.0: 2.1.b

**Video:** coming

Carry several VLANs over one link between switches, limit which ones cross, and fix a native VLAN mismatch.

## What you learn

- Configure an 802.1Q trunk
- Limit the VLANs allowed on a trunk
- Find and fix a native VLAN mismatch

## Lab

- [Lab 11. Trunks: 802.1Q, allowed VLANs and the native VLAN](../../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 13 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. How big is the 802.1Q tag added to a frame?
   - A) 2 bytes
   - B) 4 bytes
   - C) 8 bytes
   - D) 12 bytes
2. Which frames cross an 802.1Q trunk untagged?
   - A) Frames in VLAN 1 always
   - B) Frames in the native VLAN
   - C) Voice frames
   - D) None
3. Which command shows trunk ports and the VLANs allowed on them?
   - A) `show vlan brief`
   - B) `show interfaces trunk`
   - C) `show spanning-tree`
   - D) `show cdp neighbors`
4. What tells you about a native VLAN mismatch on Cisco switches?
   - A) Syslog messages from CDP
   - B) The port goes err-disabled
   - C) The trunk stops forming
   - D) The port speed drops to 10 Mbps
5. `switchport trunk allowed vlan 10,20` is set, then you add VLAN 30 with `switchport trunk allowed vlan 30`. What is allowed now?
   - A) 10, 20 and 30
   - B) Only 30
   - C) All VLANs
   - D) 10 and 20

<details>
<summary>Answers</summary>

1. **B.** 802.1Q inserts a 4-byte tag that carries the 12-bit VLAN ID.
2. **B.** The native VLAN, VLAN 1 unless changed, is sent untagged.
3. **B.** `show interfaces trunk` lists mode, native VLAN and allowed and active VLANs.
4. **A.** CDP sees the mismatch and logs `%CDP-4-NATIVE_VLAN_MISMATCH`.
5. **B.** Without `add`, the command replaces the list. Use `switchport trunk allowed vlan add 30`.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [14. Inter-VLAN routing: router-on-a-stick and SVIs](../../2-switching-and-network-access/14-inter-vlan-routing/)
