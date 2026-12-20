# Lesson 15: EtherChannel with LACP, layer 2 and layer 3

[Free CCNA course](../../README.md) · Part 2. Switching and Network Access · CCNA 200-301 v2.0: 2.1.c

**Video:** coming

Bundle several links between switches into one logical link with LACP, and find why a bundle will not form.

## What you learn

- Configure a layer 2 and a layer 3 EtherChannel
- Pick LACP modes that form a bundle
- Read `show etherchannel summary`

## Lab

- [Lab 16. EtherChannel with LACP, layer 2 and layer 3](../../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 15 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which pair of LACP modes forms a bundle?
   - A) passive and passive
   - B) active and passive
   - C) auto and auto
   - D) desirable and passive
2. Which protocol is the open standard for EtherChannel negotiation?
   - A) PAgP
   - B) LACP
   - C) DTP
   - D) VTP
3. Which command shows each bundle and the flag of each member port?
   - A) `show interfaces trunk`
   - B) `show etherchannel summary`
   - C) `show spanning-tree`
   - D) `show lacp counters`
4. A member port has a different speed from the others. What happens?
   - A) It joins anyway
   - B) It is suspended from the bundle
   - C) The whole bundle goes down
   - D) Speed is renegotiated
5. How do you make a layer 3 EtherChannel?
   - A) `no switchport` on the port-channel and its members, then an IP on the port-channel
   - B) An IP on each member port
   - C) `channel-group 1 mode on` only
   - D) A trunk on the port-channel

<details>
<summary>Answers</summary>

1. **B.** At least one side must be active. Two passive sides wait forever.
2. **B.** LACP is IEEE 802.3ad (now 802.1AX). PAgP is Cisco only.
3. **B.** `show etherchannel summary` shows the port-channel and flags such as P (bundled) and s (suspended).
4. **B.** Members must match speed, duplex and VLAN settings, or the odd one is suspended.
5. **A.** A routed port-channel holds the IP address. Its members are routed ports too.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [16. CDP and LLDP: check the network against its documentation](../../2-switching-and-network-access/16-cdp-lldp/)
