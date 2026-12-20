# Lesson 20: Troubleshoot layer 2 and layer 3 with show, ping and traceroute

[Free CCNA course](../../README.md) · Part 2. Switching and Network Access · CCNA 200-301 v2.0: 2.4

**Video:** coming

A lesson built on the broken files: find faults across cabling, trunks and SVIs using only show commands, ping and traceroute.

## What you learn

- Work up the layers from the interface to the route
- Use extended ping with a source interface
- Read where a traceroute stops

## Lab

- [Lab 1. Your first network: cabling, CLI basics and ping](../../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/)
- [Lab 11. Trunks: 802.1Q, allowed VLANs and the native VLAN](../../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/)
- [Lab 13. Inter-VLAN routing on a layer 3 switch with SVIs](../../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 20 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. `show ip interface brief` shows `up` and `down`. What does that usually mean?
   - A) Shut down
   - B) Layer 1 is up but the line protocol is down
   - C) Everything works
   - D) No IP address
2. Why use an extended ping with a source interface?
   - A) To ping faster
   - B) To test whether the far side has a route back to that subnet
   - C) To bypass ACLs
   - D) To use IPv6
3. A traceroute shows replies from the first two hops, then only `* * *`. What does that tell you?
   - A) The destination is down
   - B) Something after hop 2 does not forward or does not answer
   - C) DNS failed
   - D) The first hop is broken
4. Which Windows command is the same as `traceroute`?
   - A) `tracert`
   - B) `pathping -t`
   - C) `route`
   - D) `netstat -r`
5. Which command shows the recent log messages on a switch?
   - A) `show logging`
   - B) `show history`
   - C) `show tech`
   - D) `show debug`

<details>
<summary>Answers</summary>

1. **B.** Status up and protocol down points to keepalives, encapsulation or the far end.
2. **B.** Sourcing from a LAN interface checks the return path to that LAN, not just to the link.
3. **B.** The path breaks, or replies are filtered, after the last hop that answered.
4. **A.** Windows uses `tracert`.
5. **A.** `show logging` lists the buffered syslog messages, such as ports going up and down.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [21. Reading the routing table: codes, AD, metric and longest prefix match](../../3-ip-routing/21-routing-table/)
