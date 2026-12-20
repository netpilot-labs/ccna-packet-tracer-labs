# Lesson 34: Inside source NAT: static and with a pool

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.3

**Video:** coming

Translate a server's inside address to a fixed public one, then give a LAN a pool of public addresses.

## What you learn

- Mark inside and outside interfaces
- Configure static NAT and NAT with a pool
- Read the NAT translation table

## Lab

- [Lab 30. Inside source NAT: static and with a pool](../../../4-network-services-and-security/30-static-nat-and-nat-pool/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 34 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. In NAT terms, what is an inside local address?
   - A) The inside host's real private address
   - B) The public address the inside host appears as
   - C) The outside host's address
   - D) The router's WAN address
2. Which command maps 10.0.0.10 to 203.0.113.10 permanently?
   - A) `ip nat inside source static 10.0.0.10 203.0.113.10`
   - B) `ip nat outside source static 10.0.0.10 203.0.113.10`
   - C) `ip nat pool 10.0.0.10 203.0.113.10`
   - D) `ip static nat 10.0.0.10 203.0.113.10`
3. NAT works for nobody. Which is a common cause?
   - A) `ip nat inside` and `ip nat outside` are missing or swapped on the interfaces
   - B) No DNS
   - C) OSPF is off
   - D) The pool is too large
4. Which command shows active translations?
   - A) `show ip nat translations`
   - B) `show nat`
   - C) `show ip nat pool`
   - D) `debug nat`
5. In dynamic NAT with a pool, what decides which inside hosts are translated?
   - A) An access list
   - B) The routing table
   - C) DHCP
   - D) The pool name

<details>
<summary>Answers</summary>

1. **A.** Inside local is the real address of the inside host. Inside global is what the outside sees.
2. **A.** Static inside source NAT: inside local first, inside global second.
3. **A.** Each interface must be marked correctly or nothing is translated.
4. **A.** `show ip nat translations` lists inside and outside, local and global.
5. **A.** `ip nat inside source list <acl> pool <name>` translates the hosts the ACL permits.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [35. PAT (NAT overload) to the internet](../../4-network-services-and-security/35-pat-overload/)
