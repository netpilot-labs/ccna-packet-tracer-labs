# Lesson 09: DHCPv4: a server on a router, and relay with ip helper-address

[Free CCNA course](../../README.md) · Part 1. Network Infrastructure and Connectivity · CCNA 200-301 v2.0: 1.7

**Video:** coming

Make a router hand out addresses, then move the server to another subnet and relay requests to it.

## What you learn

- Configure a DHCP pool with excluded addresses
- Follow Discover, Offer, Request, Acknowledge
- Relay DHCP across subnets with `ip helper-address`

## Lab

- [Lab 33. A DHCP server on a router](../../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/)
- [Lab 34. DHCP relay with ip helper-address](../../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 09 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What is the order of a DHCPv4 lease?
   - A) Request, Offer, Discover, Ack
   - B) Discover, Offer, Request, Ack
   - C) Offer, Discover, Ack, Request
   - D) Discover, Request, Offer, Ack
2. Where do you configure `ip helper-address`?
   - A) On the DHCP server
   - B) On the router interface facing the clients
   - C) On the switch access port
   - D) In global configuration
3. Which command keeps the gateway address out of a router's DHCP pool?
   - A) `ip dhcp pool`
   - B) `ip dhcp excluded-address`
   - C) `no ip dhcp`
   - D) `ip dhcp exclude-gateway`
4. A Windows PC shows 169.254.10.5. What does that mean?
   - A) It got a lease
   - B) It found no DHCP server and assigned itself an APIPA address
   - C) It has a static address
   - D) It is on IPv6
5. Which UDP ports does DHCPv4 use?
   - A) 53 and 54
   - B) 67 (server) and 68 (client)
   - C) 161 and 162
   - D) 69 and 70

<details>
<summary>Answers</summary>

1. **B.** DORA: Discover, Offer, Request, Acknowledge.
2. **B.** The interface that receives the clients' broadcasts relays them to the server.
3. **B.** `ip dhcp excluded-address` reserves addresses the pool must never lease.
4. **B.** 169.254.0.0/16 is APIPA, used when no DHCP answer arrives.
5. **B.** The server listens on UDP 67 and the client on UDP 68.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [10. Client troubleshooting: IP settings, gateway, DNS and Wi-Fi](../../1-network-infrastructure-and-connectivity/10-client-connectivity-troubleshooting/)
