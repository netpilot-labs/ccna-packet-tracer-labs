# 35. DNS, web and email servers: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/35-servidores-dns-web-y-correo/) · [Português](../../pt/35-servidores-dns-web-e-email/)

![Packet Tracer workspace of the lab: R1, SW1, SW2, SRV-DNS, SRV-MAIL, SRV-WEB, PC1, PC2, PC3](images/topology.png)

Three servers on their own LAN give three PCs name lookup, a web page and email, through one router.

**Section:** 4. Network Services and Security · **Level:** ⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 4.4 (DNS record issues).

**v1.1, last test day 2 February 2027:** 4.3 (DHCP and DNS).

## What you learn

- Add DNS records and follow a lookup with `nslookup`
- Serve a web page and reach it by name
- Set up a mail server, two mailboxes and two mail clients

## Download

| File | What it is |
|---|---|
| [`dns-web-email-servers-start.pkt`](dns-web-email-servers-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`dns-web-email-servers-solution.pkt`](dns-web-email-servers-solution.pkt) | The finished lab |
| [`dns-web-email-servers-broken.pkt`](dns-web-email-servers-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DNS%2C%20web%20and%20email%20servers.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20and%20three%20servers.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20F0%2F2%20and%20PC3%20on%20F0%2F3.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20SRV-DNS%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%20and%20SRV-MAIL%20on%20F0%2F3.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20PC1%2C%20PC2%20and%20PC3%20are%20192.168.1.11%2C%20192.168.1.12%20and%20192.168.1.13%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.2.%20R1%20G0%2F1%20is%20192.168.2.1%2F24%20and%20SRV-DNS%20is%20192.168.2.2%2C%20SRV-WEB%20192.168.2.3%20and%20SRV-MAIL%20192.168.2.4%2C%20each%20with%20the%20gateway%20192.168.2.1.%20SRV-DNS%20has%20the%20A%20records%20www.netlab.com%20for%20192.168.2.3%20and%20mail.netlab.com%20for%20192.168.2.4.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20netlab.com.%20SRV-MAIL%20has%20the%20mail%20domain%20netlab.com%20with%20the%20users%20user1%20%28password%20pass1%29%20and%20user2%20%28password%20pass2%29.%20Email%20is%20set%20up%20for%20user1%20on%20PC1%20and%20for%20user2%20on%20PC2%2C%20both%20on%20the%20mail%20server%20192.168.2.4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=35-dns-web-email-servers-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV-DNS | Server-PT | Server |
| SRV-MAIL | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tasks

Open the start file and:

1. On R1, G0/0 192.168.1.1/24 and G0/1 192.168.2.1/24, both up.
2. Give PC1, PC2 and PC3 192.168.1.11, .12 and .13, gateway 192.168.1.1, DNS server 192.168.2.2. Give SRV-DNS 192.168.2.2, SRV-WEB 192.168.2.3 and SRV-MAIL 192.168.2.4, gateway 192.168.2.1.
3. On SRV-DNS, Services > DNS, turn the service On and add the A records www.netlab.com for 192.168.2.3 and mail.netlab.com for 192.168.2.4.
4. On SRV-WEB, Services > HTTP, edit index.html to say Welcome to netlab.com.
5. On SRV-MAIL, Services > EMAIL, set the domain netlab.com and add user1 (password pass1) and user2 (password pass2).
6. On PC1, Desktop > Email, set up user1 with 192.168.2.4 as the incoming and outgoing server. Do the same for user2 on PC2.

## Check your work

1. On PC3, Desktop > Web Browser: `www.netlab.com`. The page Welcome to netlab.com.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC3, Command Prompt: `nslookup www.netlab.com`. The server 192.168.2.2 answers with 192.168.2.3.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1, Desktop > Email, Compose: send a message to user2 in the domain netlab.com. On PC2, Desktop > Email, Receive. PC1 reports that the send succeeded, and the message from user1 is in PC2's inbox.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- DNS only turns the name into an address. The web page still comes from SRV-WEB.
- SMTP sends mail and POP3 collects it. Packet Tracer shows them as the outgoing and incoming server.

<details>
<summary>Hints</summary>

- Try the server's IP address when a name fails: if that works, look at DNS.
- A mail address is the user name plus the domain set on the mail server.
- Servers need a default gateway too, or their answers never leave the LAN.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW2**

```
hostname SW2
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** On PC1, `www.netlab.com` does not open, but `http://192.168.2.3` does. `nslookup www.netlab.com` answers 192.168.2.30. **Fix:** On SRV-DNS, change the A record of www.netlab.com to 192.168.2.3.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

   ![Symptom 1](images/fault-1c.png)

2. **Symptom:** On PC3, `nslookup www.netlab.com` ends with DNS request timed out, while PC1 gets an answer. The same output names the server it asked, 192.168.2.3. **Fix:** On PC3, set the DNS server to 192.168.2.2.

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** PC1 cannot send mail (Connection timeout) and cannot ping 192.168.2.4, while R1 can ping it. SRV-MAIL's `ipconfig` shows the gateway 192.168.2.254. **Fix:** On SRV-MAIL, set the default gateway to 192.168.2.1.

   ![Symptom 3](images/fault-3.png)

   ![Symptom 3](images/fault-3b.png)

   ![Symptom 3](images/fault-3c.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/31-pat-overload-static-routing/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DNS%2C%20web%20and%20email%20servers.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20and%20three%20servers.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20F0%2F2%20and%20PC3%20on%20F0%2F3.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20SRV-DNS%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%20and%20SRV-MAIL%20on%20F0%2F3.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20PC1%2C%20PC2%20and%20PC3%20are%20192.168.1.11%2C%20192.168.1.12%20and%20192.168.1.13%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.2.%20R1%20G0%2F1%20is%20192.168.2.1%2F24%20and%20SRV-DNS%20is%20192.168.2.2%2C%20SRV-WEB%20192.168.2.3%20and%20SRV-MAIL%20192.168.2.4%2C%20each%20with%20the%20gateway%20192.168.2.1.%20SRV-DNS%20has%20the%20A%20records%20www.netlab.com%20for%20192.168.2.3%20and%20mail.netlab.com%20for%20192.168.2.4.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20netlab.com.%20SRV-MAIL%20has%20the%20mail%20domain%20netlab.com%20with%20the%20users%20user1%20%28password%20pass1%29%20and%20user2%20%28password%20pass2%29.%20Email%20is%20set%20up%20for%20user1%20on%20PC1%20and%20for%20user2%20on%20PC2%2C%20both%20on%20the%20mail%20server%20192.168.2.4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=35-dns-web-email-servers-bottom).
