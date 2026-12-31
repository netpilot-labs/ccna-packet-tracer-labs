# Lesson 14: Inter-VLAN routing: router-on-a-stick and SVIs

[Free CCNA course](../../README.md) · Part 2. Switching and Network Access · CCNA 200-301 v2.0: 2.1.a, 2.1.d

**Ready now:** the lab and the quiz below. **Video:** the lesson video is coming. Watch the [broken file of lab 12 fixed](https://www.youtube.com/watch?v=TZIhPIQ1cTM) after you try it.

Route between VLANs two ways: subinterfaces on one router link, then SVIs on a layer 3 switch.

## What you learn

- Configure router subinterfaces with 802.1Q
- Configure SVIs and turn on routing on a layer 3 switch
- Know what keeps an SVI up

## Lab

- [Lab 12. Router-on-a-stick inter-VLAN routing](../../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/)
- [Lab 13. Inter-VLAN routing on a layer 3 switch with SVIs](../../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/)

## Do this lesson

1. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
2. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
3. Take the quiz below without looking at the answers.
4. Tick lesson 14 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which command on a router subinterface ties it to VLAN 10?
   - A) `switchport access vlan 10`
   - B) `encapsulation dot1Q 10`
   - C) `vlan 10`
   - D) `ip vlan 10`
2. The switch port facing a router-on-a-stick must be...
   - A) An access port in VLAN 1
   - B) A trunk
   - C) Shut down
   - D) A routed port
3. Which command lets a layer 3 switch route between its SVIs?
   - A) `ip routing`
   - B) `ipv6 unicast-routing`
   - C) `router ospf 1`
   - D) `no switchport`
4. `interface vlan 20` stays down/down. What is a common cause?
   - A) No IP address
   - B) VLAN 20 does not exist or has no up port in it
   - C) `ip routing` is missing
   - D) The SVI number is too high
5. What is a PC's default gateway in a network with SVIs?
   - A) The switch's management IP
   - B) The SVI address of the PC's VLAN
   - C) The router's WAN address
   - D) Any SVI

<details>
<summary>Answers</summary>

1. **B.** `encapsulation dot1Q 10` on G0/0.10 tags the subinterface with VLAN 10.
2. **B.** The single link carries every VLAN, so it is a trunk.
3. **A.** Without `ip routing` a multilayer switch does not route between VLANs.
4. **B.** An SVI comes up only when its VLAN exists and at least one port in that VLAN is up.
5. **B.** Each VLAN's hosts use their own VLAN's SVI address.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [15. EtherChannel with LACP, layer 2 and layer 3](../../2-switching-and-network-access/15-etherchannel-lacp/)
