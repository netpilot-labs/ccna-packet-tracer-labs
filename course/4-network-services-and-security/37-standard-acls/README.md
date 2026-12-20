# Lesson 37: Standard ACLs

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.6

**Video:** coming

Filter by source address with standard ACLs, numbered and named, and place them where they do no harm.

## What you learn

- Write numbered and named standard ACLs
- Use wildcard masks
- Place and apply a standard ACL

## Lab

- [Lab 41. Standard ACLs](../../../4-network-services-and-security/41-standard-acl/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 37 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What does a standard ACL match on?
   - A) Source address only
   - B) Source and destination
   - C) Ports
   - D) Protocol
2. Where should a standard ACL go?
   - A) As close to the source as possible
   - B) As close to the destination as possible
   - C) On every interface
   - D) Only on the WAN
3. What is at the end of every ACL?
   - A) An implicit permit any
   - B) An implicit deny any
   - C) A log line
   - D) Nothing
4. Which wildcard mask matches 192.168.1.0/24?
   - A) 255.255.255.0
   - B) 0.0.0.255
   - C) 0.0.0.0
   - D) 255.0.0.0
5. Which number ranges are standard IPv4 ACLs?
   - A) 1 to 99 and 1300 to 1999
   - B) 100 to 199 and 2000 to 2699
   - C) 1 to 199
   - D) 200 to 299

<details>
<summary>Answers</summary>

1. **A.** Standard ACLs check only the source IPv4 address.
2. **B.** Close to the destination, so it blocks only the traffic you mean to block.
3. **B.** Anything not permitted is dropped.
4. **B.** A wildcard is the inverse of the subnet mask.
5. **A.** Standard ACLs are 1 to 99 and 1300 to 1999. Extended ACLs are 100 to 199 and 2000 to 2699.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [38. Extended ACLs](../../4-network-services-and-security/38-extended-acls/)
