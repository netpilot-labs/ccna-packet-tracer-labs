# 55. DNS records: A, AAAA and CNAME, and the faults they cause: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/55-registros-dns-a-aaaa-cname/) · [Português](../../pt/55-registros-dns-a-aaaa-cname/)

![Packet Tracer workspace of the lab: SW1, SRV-DNS, SRV-WEB, PC1, PC2](images/topology.png)

One web server answers on IPv4, on IPv6 and under a second name, and three DNS records make that work.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 4.4 (DNS record issues).

**v1.1, last test day 2 February 2027:** 4.3 (DHCP and DNS).

## What you learn

- Add A, AAAA and CNAME records on a DNS server
- See which record a PC used from the address it pings
- Tell a wrong record from a server that is down

## Download

| File | What it is |
|---|---|
| [`dns-records-a-aaaa-cname-start.pkt`](dns-records-a-aaaa-cname-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`dns-records-a-aaaa-cname-solution.pkt`](dns-records-a-aaaa-cname-solution.pkt) | The finished lab |
| [`dns-records-a-aaaa-cname-broken.pkt`](dns-records-a-aaaa-cname-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20DNS%20records.%20One%202960%20switch%20SW1%2C%20two%20servers%20and%20two%20PCs%3A%20SRV-DNS%20on%20SW1%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%2C%20PC1%20on%20F0%2F3%20and%20PC2%20on%20F0%2F4%2C%20all%20in%20VLAN%201%20on%20the%20same%20LAN%2C%20with%20no%20router%20and%20no%20default%20gateway.%20SRV-DNS%20is%20192.168.1.2%2F24%20and%202001%3Adb8%3Aa%3A%3A2%2F64.%20SRV-WEB%20is%20192.168.1.3%2F24%20and%202001%3Adb8%3Aa%3A%3A3%2F64.%20PC1%20uses%20IPv4%20only%3A%20192.168.1.10%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%20no%20IPv6%20address%20or%20IPv6%20DNS%20server.%20PC2%20uses%20IPv4%20and%20IPv6%3A%20192.168.1.11%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%202001%3Adb8%3Aa%3A%3A11%2F64%20with%20the%20IPv6%20DNS%20server%202001%3Adb8%3Aa%3A%3A2.%20SRV-DNS%20runs%20DNS%20with%20exactly%20three%20records%3A%20an%20A%20record%20web.lab.local%20for%20192.168.1.3%2C%20an%20AAAA%20record%20web.lab.local%20for%202001%3Adb8%3Aa%3A%3A3%2C%20and%20a%20CNAME%20record%20www.lab.local%20that%20points%20to%20web.lab.local.%20SRV-WEB%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Welcome%20to%20web.lab.local.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=55-dns-records-a-aaaa-cname-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-16: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SRV-DNS | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Give SRV-DNS 192.168.1.2/24 and 2001:db8:a::2/64, and SRV-WEB 192.168.1.3/24 and 2001:db8:a::3/64. There is no router, so no device needs a gateway.
2. Give PC1 192.168.1.10/24 and the DNS server 192.168.1.2. Leave its IPv6 settings empty.
3. Give PC2 192.168.1.11/24 with the DNS server 192.168.1.2, and 2001:db8:a::11/64 with the IPv6 DNS server 2001:db8:a::2.
4. On SRV-DNS, Services > DNS, turn the service On and add an A record web.lab.local for 192.168.1.3 and an AAAA record web.lab.local for 2001:db8:a::3.
5. On the same page, add a CNAME record www.lab.local with the host name web.lab.local.
6. On SRV-WEB, Services > HTTP, edit index.html to say Welcome to web.lab.local.

## Check your work

1. On PC1, Command Prompt: `ping web.lab.local`. PC1 pings 192.168.1.3, the A record, and gets replies.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC2, Command Prompt: `ping web.lab.local`. The same name, but PC2 pings 2001:DB8:A::3, the AAAA record, and gets replies.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1, Command Prompt: `nslookup www.lab.local`. The answer is the name web.lab.local with the address 192.168.1.3: the alias led to the real name.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

4. On PC1, Desktop > Web Browser: `http://www.lab.local`. The page Welcome to web.lab.local.

   ![In Packet Tracer: Check your work 4](images/check-4.png)

## Common exam traps

- A maps a name to an IPv4 address and AAAA to an IPv6 address. One name can have both, and each can be wrong alone.
- A CNAME points to a name, never to an address.
- In Packet Tracer a PC with an IPv6 DNS server cannot ping an alias, so test www.lab.local from PC1. A real PC can ping it.

<details>
<summary>Hints</summary>

- Ping SRV-WEB by address first. If that works and the name fails, the record is wrong, not the server.
- Read the address in the first line of the ping: it is what the DNS record says.
- An alias works only if the name it points to has a record of its own.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 1
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 1
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 1
!
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 1
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** On PC1, `ping web.lab.local` goes to 192.168.1.30 and gets no reply, while `ping 192.168.1.3` works. **Fix:** On SRV-DNS, change the A record of web.lab.local to 192.168.1.3.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** On PC2, `ping web.lab.local` goes to 2001:DB8:A::30 and gets no reply, while `ping 2001:db8:a::3` works. **Fix:** On SRV-DNS, change the AAAA record of web.lab.local to 2001:db8:a::3.

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** On PC1, `ping www.lab.local` could not find the host, even after web.lab.local works. The CNAME record on SRV-DNS points to wed.lab.local, which has no record. **Fix:** On SRV-DNS, point the CNAME record www.lab.local to web.lab.local.

   ![Symptom 3](images/fault-3.png)

   ![Symptom 3](images/fault-3b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/35-dns-web-email-servers/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/41-standard-acl/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20DNS%20records.%20One%202960%20switch%20SW1%2C%20two%20servers%20and%20two%20PCs%3A%20SRV-DNS%20on%20SW1%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%2C%20PC1%20on%20F0%2F3%20and%20PC2%20on%20F0%2F4%2C%20all%20in%20VLAN%201%20on%20the%20same%20LAN%2C%20with%20no%20router%20and%20no%20default%20gateway.%20SRV-DNS%20is%20192.168.1.2%2F24%20and%202001%3Adb8%3Aa%3A%3A2%2F64.%20SRV-WEB%20is%20192.168.1.3%2F24%20and%202001%3Adb8%3Aa%3A%3A3%2F64.%20PC1%20uses%20IPv4%20only%3A%20192.168.1.10%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%20no%20IPv6%20address%20or%20IPv6%20DNS%20server.%20PC2%20uses%20IPv4%20and%20IPv6%3A%20192.168.1.11%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%202001%3Adb8%3Aa%3A%3A11%2F64%20with%20the%20IPv6%20DNS%20server%202001%3Adb8%3Aa%3A%3A2.%20SRV-DNS%20runs%20DNS%20with%20exactly%20three%20records%3A%20an%20A%20record%20web.lab.local%20for%20192.168.1.3%2C%20an%20AAAA%20record%20web.lab.local%20for%202001%3Adb8%3Aa%3A%3A3%2C%20and%20a%20CNAME%20record%20www.lab.local%20that%20points%20to%20web.lab.local.%20SRV-WEB%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Welcome%20to%20web.lab.local.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=55-dns-records-a-aaaa-cname-bottom).
