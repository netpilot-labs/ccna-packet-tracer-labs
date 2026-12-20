# Lesson 38: Extended ACLs

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.6

**Video:** coming

Filter by protocol, source, destination and port, and read why traffic you meant to allow is dropped.

## What you learn

- Write extended ACLs for TCP, UDP and ICMP
- Place them near the source
- Read ACL hit counters

## Lab

- [Lab 42. Extended ACLs](../../../4-network-services-and-security/42-extended-acl/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 38 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Where should an extended ACL go?
   - A) Near the source
   - B) Near the destination
   - C) On the switch
   - D) Only outbound
2. Which line allows web traffic from 10.1.1.0/24 to server 10.2.2.10?
   - A) `permit tcp 10.1.1.0 0.0.0.255 host 10.2.2.10 eq 80`
   - B) `permit tcp host 10.2.2.10 10.1.1.0 0.0.0.255 eq 80`
   - C) `permit ip 10.1.1.0 0.0.0.255 eq 80`
   - D) `permit udp 10.1.1.0 0.0.0.255 host 10.2.2.10 eq 80`
3. How many ACLs can an interface have per direction for IPv4?
   - A) One
   - B) Two
   - C) Four
   - D) No limit
4. An ACL's first line is `deny ip any any` and the second is `permit tcp any any eq 22`. Does SSH pass?
   - A) Yes
   - B) No
   - C) Only from inside
   - D) Only with `log`
5. Which command shows each ACL line with its match count?
   - A) `show access-lists`
   - B) `show ip interface`
   - C) `show running-config`
   - D) `show acl hits`

<details>
<summary>Answers</summary>

1. **A.** It is precise enough to drop unwanted traffic before it crosses the network.
2. **A.** Protocol, source, destination, then the destination port.
3. **A.** One ACL per protocol, per interface, per direction.
4. **B.** ACLs stop at the first match, so line 1 drops everything.
5. **A.** `show access-lists` shows `(n matches)` per line.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [39. Port security](../../4-network-services-and-security/39-port-security/)
