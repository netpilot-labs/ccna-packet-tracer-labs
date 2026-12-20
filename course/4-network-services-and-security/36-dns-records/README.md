# Lesson 36: DNS: servers and the record faults that break names

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.4

**Video:** coming

Run DNS, web and mail servers, then fix the A, AAAA and CNAME records that send clients to the wrong place.

## What you learn

- Create A, AAAA and CNAME records
- Test with `nslookup`
- Know what MX, NS and PTR records do

## Lab

- [Lab 35. DNS, web and email servers](../../../4-network-services-and-security/35-dns-web-email-servers/)
- [Lab 55. DNS records: A, AAAA and CNAME, and the faults they cause](../../../4-network-services-and-security/55-dns-records-a-aaaa-cname/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 36 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which record maps a name to an IPv6 address?
   - A) A
   - B) AAAA
   - C) CNAME
   - D) PTR
2. Which record makes one name an alias of another?
   - A) MX
   - B) NS
   - C) CNAME
   - D) SOA
3. Which record tells senders where to deliver mail for a domain?
   - A) MX
   - B) A
   - C) PTR
   - D) TXT
4. Which record is used for a reverse lookup, address to name?
   - A) PTR
   - B) CNAME
   - C) NS
   - D) AAAA
5. A user reaches the web server by IP but its name opens the wrong server. What do you check first?
   - A) The A record for that name
   - B) The default gateway
   - C) The switch port
   - D) The NAT table

<details>
<summary>Answers</summary>

1. **B.** A is IPv4, AAAA is IPv6.
2. **C.** CNAME points a name at a canonical name.
3. **A.** MX names the mail server for the domain.
4. **A.** PTR records live in the reverse zone.
5. **A.** The name resolves, just to the wrong address, so the record is wrong.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [37. Standard ACLs](../../4-network-services-and-security/37-standard-acls/)
