# Server services lab: DHCP, DNS, web, FTP and email: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/servidores-dhcp-dns-web-ftp-correo/) · [Português](../pt/servidor-dhcp-dns-web-ftp-email/)

Three small networks joined by a 2911 router share one server for DHCP (through a relay), DNS, a web page, FTP with a user account and email with two mailboxes.

**Download:** [`server-dhcp-dns-web-ftp-email.pkt`](server-dhcp-dns-web-ftp-email.pkt) (11 devices, 10 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 4.3 (DHCP and DNS), 4.6 (DHCP client and relay), 4.9 (TFTP and FTP).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| SW-C | 2960-24TT | Switch |
| Server1 | Server-PT | Server |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |
| PC-C1 | PC-PT | PC |
| PC-C2 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Give each hostel network its subnet (192.168.10, 20 and 30.0/24) on its own router interface.
2. On the server at 192.168.100.10, add a DHCP pool per hostel and set `ip helper-address` on the router.
3. Add the DNS record and the web page for www.hostel.lab.
4. Add the FTP user student and the mail users alice and bob on the domain hostel.lab.
5. Set up email for alice on PC-A1 and for bob on PC-B1, and send a message between them.

## Check your work

1. A PC in each network gets an address by DHCP.
2. Desktop > Web Browser: `www.hostel.lab` shows the welcome text.
3. Command Prompt: `ftp 192.168.100.10`, log in as student.
4. Desktop > Email on PC-A1: send a message to bob. On PC-B1, Receive.

Step-by-step guide: [Server services lab: DHCP, DNS, web, FTP and email on the NetPilot blog](https://netpilot.io/blog/configure-email-web-server-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer lab of three small hostel networks (Hostel A, B, C) joined by a 2911 router, each with its own 2960 switch, two PCs and its own subnet 192.168.10/20/30.0/24. One server at 192.168.100.10 runs DHCP for all three hostels (the router relays), DNS, a web page at www.hostel.lab that says 'Welcome to the hostel network', FTP with user student / student123, and email on the domain hostel.lab with two mail users, alice and bob (passwords alice123 and bob123). Set up email for alice on PC-A1 and for bob on PC-B1. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20lab%20of%20three%20small%20hostel%20networks%20%28Hostel%20A%2C%20B%2C%20C%29%20joined%20by%20a%202911%20router%2C%20each%20with%20its%20own%202960%20switch%2C%20two%20PCs%20and%20its%20own%20subnet%20192.168.10%2F20%2F30.0%2F24.%20One%20server%20at%20192.168.100.10%20runs%20DHCP%20for%20all%20three%20hostels%20%28the%20router%20relays%29%2C%20DNS%2C%20a%20web%20page%20at%20www.hostel.lab%20that%20says%20%27Welcome%20to%20the%20hostel%20network%27%2C%20FTP%20with%20user%20student%20%2F%20student123%2C%20and%20email%20on%20the%20domain%20hostel.lab%20with%20two%20mail%20users%2C%20alice%20and%20bob%20%28passwords%20alice123%20and%20bob123%29.%20Set%20up%20email%20for%20alice%20on%20PC-A1%20and%20for%20bob%20on%20PC-B1.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
