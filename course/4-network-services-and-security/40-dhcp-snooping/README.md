# Lesson 40: DHCP snooping against a rogue DHCP server

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.7.a

**Video:** coming

A rogue DHCP server hands out bad addresses. Stop it with DHCP snooping and trusted ports.

## What you learn

- Turn on DHCP snooping per VLAN
- Trust only the port towards the real server
- Read the binding table

## Lab

- [Lab 44. DHCP snooping against a rogue DHCP server](../../../4-network-services-and-security/44-dhcp-snooping/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 40 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which ports should be trusted for DHCP snooping?
   - A) Every access port
   - B) The ports towards the real DHCP server
   - C) None
   - D) Ports with phones
2. What does an untrusted port drop?
   - A) DHCP Discover
   - B) DHCP server messages such as Offer and Ack
   - C) All traffic
   - D) ARP
3. Which feature uses the DHCP snooping binding table to check ARP?
   - A) Port security
   - B) Dynamic ARP inspection
   - C) Storm control
   - D) BPDU guard
4. Which two commands are needed to start DHCP snooping for VLAN 10?
   - A) `ip dhcp snooping` and `ip dhcp snooping vlan 10`
   - B) `dhcp snooping enable` and `vlan 10 snooping`
   - C) `ip dhcp guard` and `vlan 10`
   - D) `ip dhcp snooping trust` only
5. Which command shows the leases snooping has recorded?
   - A) `show ip dhcp snooping binding`
   - B) `show ip dhcp binding`
   - C) `show dhcp lease`
   - D) `show arp`

<details>
<summary>Answers</summary>

1. **B.** Only the path to the legitimate server, usually the uplink.
2. **B.** Clients may ask, but only trusted ports may answer.
3. **B.** DAI checks ARP packets on untrusted ports against the snooping bindings and drops any that do not match.
4. **A.** The global switch plus the VLAN list.
5. **A.** It lists the MAC, IP, lease, VLAN and port snooping recorded. `show ip dhcp binding` is the DHCP server's own lease table.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [41. IPsec VPNs: site-to-site and remote access](../../4-network-services-and-security/41-ipsec-vpns/)
