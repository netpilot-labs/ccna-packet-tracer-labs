# Lesson 12: VLANs: access ports for data and voice

[Free CCNA course](../../README.md) · Part 2. Switching and Network Access · CCNA 200-301 v2.0: 2.2.a, 2.2.c

**Video:** coming

Split one switch into separate networks with VLANs and put PCs and phones on the right ones.

## What you learn

- Create and name VLANs
- Make a port an access port in a VLAN
- Add a voice VLAN to a port

## Lab

- [Lab 10. VLANs: access ports for data and voice](../../../2-switching-and-network-access/10-vlans-access-ports-data-voice/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 12 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which command puts a port in VLAN 10?
   - A) `switchport trunk native vlan 10`
   - B) `switchport access vlan 10`
   - C) `vlan 10`
   - D) `encapsulation dot1q 10`
2. Which VLAN are switch ports in by default?
   - A) VLAN 0
   - B) VLAN 1
   - C) VLAN 99
   - D) None
3. Which command lists VLANs and the ports in each?
   - A) `show vlan brief`
   - B) `show interfaces trunk`
   - C) `show mac address-table`
   - D) `show ip route`
4. A port has `switchport access vlan 10` and `switchport voice vlan 20`. How does the phone's traffic arrive?
   - A) Untagged in VLAN 10
   - B) Tagged with VLAN 20
   - C) Untagged in VLAN 20
   - D) Tagged with VLAN 10
5. Two PCs in different VLANs on the same switch try to ping each other. What happens without a router?
   - A) It works
   - B) It fails: each VLAN is its own broadcast domain and subnet
   - C) It works only with a trunk
   - D) It works if both use the same gateway

<details>
<summary>Answers</summary>

1. **B.** `switchport access vlan 10` on the interface, with `switchport mode access`.
2. **B.** Every port starts in VLAN 1.
3. **A.** `show vlan brief` shows each VLAN, its name and its access ports.
4. **B.** The phone tags voice frames with VLAN 20. The PC behind it sends untagged frames in VLAN 10.
5. **B.** Traffic between VLANs needs layer 3 routing.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [13. Trunks: 802.1Q, allowed VLANs and the native VLAN](../../2-switching-and-network-access/13-trunks-802-1q-native-vlan/)
