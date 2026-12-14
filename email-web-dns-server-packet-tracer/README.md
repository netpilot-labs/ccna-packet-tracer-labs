# Email, web and DNS servers: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/servidor-de-correo-web-y-dns/) · [Português](../pt/servidor-de-email-web-dns/)

A DNS server, a web server and a mail server with two users on one LAN, with email set up on two PCs.

**Download:** [`email-web-dns-server-packet-tracer.pkt`](email-web-dns-server-packet-tracer.pkt) (8 devices, 7 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 1.1 (Network components), 4.3 (DHCP and DNS).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| DNS1 | Server-PT | Server |
| WEB1 | Server-PT | Server |
| MAIL1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Give the DNS, web and mail servers 192.168.1.2, .3 and .4.
2. Add the DNS record for www.netlab.com and the web page on the web server.
3. Add the domain netlab.com and the users user1 and user2 on the mail server.
4. Set up email for user1 on PC1 and user2 on PC2.
5. Send mail from user1 to user2 and open www.netlab.com by name on every PC.

## Check your work

1. Desktop > Web Browser: `www.netlab.com` opens on every PC.
2. On PC1, Desktop > Email: send a message to user2. On PC2, Receive.

Step-by-step guide: [Email, web and DNS servers on the NetPilot blog](https://netpilot.io/blog/configure-email-web-server-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer lab with email, web and DNS servers: a 2911 router, a 2960 switch, a DNS server (192.168.1.2), a web server (192.168.1.3) with a page at www.netlab.com, and a mail server (192.168.1.4) with domain netlab.com and users user1 / pass1 and user2 / pass2. Three PCs with static addresses. PC1 and PC2 have email set up for user1 and user2. user1 can send mail to user2, and every PC opens www.netlab.com by name. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20lab%20with%20email%2C%20web%20and%20DNS%20servers%3A%20a%202911%20router%2C%20a%202960%20switch%2C%20a%20DNS%20server%20%28192.168.1.2%29%2C%20a%20web%20server%20%28192.168.1.3%29%20with%20a%20page%20at%20www.netlab.com%2C%20and%20a%20mail%20server%20%28192.168.1.4%29%20with%20domain%20netlab.com%20and%20users%20user1%20%2F%20pass1%20and%20user2%20%2F%20pass2.%20Three%20PCs%20with%20static%20addresses.%20PC1%20and%20PC2%20have%20email%20set%20up%20for%20user1%20and%20user2.%20user1%20can%20send%20mail%20to%20user2%2C%20and%20every%20PC%20opens%20www.netlab.com%20by%20name.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
