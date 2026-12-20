# Lesson 05: IPv4 addressing, private ranges and a client's IP settings

[Free CCNA course](../../README.md) · Part 1. Network Infrastructure and Connectivity · CCNA 200-301 v2.0: 1.3

**Video:** coming

Address a small network, keep inside the private ranges, and check what a client was actually given.

## What you learn

- Name the three private IPv4 ranges
- Find the network, broadcast and usable range of a subnet
- Check a client's address, mask and gateway

## Lab

- [Lab 4. IPv4 addressing, private ranges and checking a client's IP settings](../../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 05 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which of these is a private IPv4 address?
   - A) 172.32.1.1
   - B) 192.169.1.1
   - C) 10.200.1.1
   - D) 100.64.0.1
2. How many usable host addresses does a /26 give?
   - A) 30
   - B) 62
   - C) 64
   - D) 126
3. What is the broadcast address of 192.168.10.64/27?
   - A) 192.168.10.95
   - B) 192.168.10.96
   - C) 192.168.10.127
   - D) 192.168.10.63
4. A PC has 192.168.1.20/24 and gateway 192.168.2.1. What happens?
   - A) It reaches everything
   - B) It reaches its own LAN but nothing beyond it
   - C) It reaches nothing at all
   - D) It gets a new address by DHCP
5. Which mask is the same as /20?
   - A) 255.255.224.0
   - B) 255.255.240.0
   - C) 255.255.248.0
   - D) 255.255.255.0

<details>
<summary>Answers</summary>

1. **C.** The RFC 1918 ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. 172.32 is outside 172.16 to 172.31.
2. **B.** A /26 has 64 addresses. Minus the network and broadcast leaves 62.
3. **A.** A /27 block is 32 addresses: 64 to 95, so 95 is the broadcast.
4. **B.** The gateway must be in the PC's own subnet. Local traffic still works, remote traffic has no valid next hop.
5. **B.** 20 bits: 255.255 is 16, and 240 adds 4 more.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [06. Subnetting with VLSM: one block split across three LANs](../../1-network-infrastructure-and-connectivity/06-subnetting-vlsm/)
