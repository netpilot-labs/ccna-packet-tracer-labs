# Lesson 35: PAT (NAT overload) to the internet

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.3

**Video:** coming

Share one public address among a whole LAN with PAT, the way almost every office and home does.

## What you learn

- Configure PAT on the outside interface
- Read port numbers in the translation table
- Add a default route to the internet

## Lab

- [Lab 31. PAT (NAT overload) to the internet](../../../4-network-services-and-security/31-pat-overload-static-routing/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 35 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What keyword turns dynamic NAT into PAT?
   - A) `overload`
   - B) `extendable`
   - C) `pat`
   - D) `many`
2. How does PAT tell sessions apart?
   - A) By MAC address
   - B) By source port number
   - C) By VLAN
   - D) By TTL
3. Which command uses the outside interface's own address for PAT?
   - A) `ip nat inside source list 1 interface g0/1 overload`
   - B) `ip nat outside source list 1 interface g0/1`
   - C) `ip nat pool PAT g0/1 overload`
   - D) `ip pat g0/1`
4. A host's PAT session fails. The ACL used for NAT does not include the host's subnet. What happens?
   - A) It is translated anyway
   - B) It is sent untranslated and the reply never comes back
   - C) The router drops it with a log
   - D) It uses the default route
5. PAT is also called...
   - A) NAT overload
   - B) Static NAT
   - C) Twice NAT
   - D) NAT64

<details>
<summary>Answers</summary>

1. **A.** `overload` lets many inside hosts share one address by port.
2. **B.** Each session gets its own port on the shared address.
3. **A.** Naming the interface uses whatever address it has.
4. **B.** Hosts not matched by the ACL leave with their private address.
5. **A.** Port Address Translation is NAT overload.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [36. DNS: servers and the record faults that break names](../../4-network-services-and-security/36-dns-records/)
