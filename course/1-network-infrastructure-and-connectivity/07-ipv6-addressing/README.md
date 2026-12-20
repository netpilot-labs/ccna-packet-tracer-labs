# Lesson 07: IPv6 addressing: global, link-local, unique local and EUI-64

[Free CCNA course](../../README.md) · Part 1. Network Infrastructure and Connectivity · CCNA 200-301 v2.0: 1.4

**Video:** coming

Give routers and hosts IPv6 addresses of every kind the exam names, and work out an EUI-64 address by hand.

## What you learn

- Tell global unicast, link-local and unique local addresses apart
- Build a modified EUI-64 interface ID from a MAC
- Shorten and expand IPv6 addresses

## Lab

- [Lab 7. IPv6 addressing: global, link-local, unique local and EUI-64](../../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 07 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which prefix is IPv6 link-local?
   - A) 2000::/3
   - B) FC00::/7
   - C) FE80::/10
   - D) FF00::/8
2. In modified EUI-64, what is inserted into the middle of the 48-bit MAC?
   - A) 0000
   - B) FFFE
   - C) FEFF
   - D) FF00
3. What is the shortest correct form of 2001:0DB8:0000:0000:0000:0000:0000:0001?
   - A) 2001:DB8::1
   - B) 2001:DB8:0:1
   - C) 2001:DB8::0:1::
   - D) 2001:0DB8::0001
4. Which prefix length do IPv6 LAN subnets normally use?
   - A) /48
   - B) /56
   - C) /64
   - D) /128
5. Which command makes a Cisco router route IPv6 between interfaces?
   - A) `ipv6 enable`
   - B) `ipv6 unicast-routing`
   - C) `ip routing`
   - D) `ipv6 address autoconfig`

<details>
<summary>Answers</summary>

1. **C.** Link-local is FE80::/10. FF00::/8 is multicast and FC00::/7 is unique local.
2. **B.** FFFE goes between the two halves, and the seventh bit of the first byte is flipped.
3. **A.** Drop leading zeros in each group and replace one run of zero groups with `::`.
4. **C.** /64 leaves 64 bits for the interface ID, which SLAAC and EUI-64 need.
5. **B.** Without `ipv6 unicast-routing` the router has IPv6 addresses but does not forward IPv6 packets.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [08. Wireless principles: bands, channels, security and interference](../../1-network-infrastructure-and-connectivity/08-wireless-principles/)
