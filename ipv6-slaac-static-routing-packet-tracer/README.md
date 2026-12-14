# IPv6 basics: SLAAC and IPv6 static routes: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/ipv6-slaac-rutas-estaticas/) · [Português](../pt/ipv6-basico-slaac-rota-estatica/)

Two 1941 routers with IPv6 unicast routing, SLAAC on both LANs and IPv6 static routes between them.

**Download:** [`ipv6-slaac-static-routing-packet-tracer.pkt`](ipv6-slaac-static-routing-packet-tracer.pkt) (8 devices, 7 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 1.8 (IPv6 addressing and prefix), 1.9 (IPv6 address types), 3.3 (IPv4 and IPv6 static routing).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 1941 | Router |
| R2 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Turn on `ipv6 unicast-routing` on both routers.
2. Address the router link 2001:db8:12::/64 and set the link-local addresses FE80::1 and FE80::2.
3. Give each LAN its /64 and let the PCs take addresses by SLAAC.
4. Add an IPv6 static route on each router to the other LAN.
5. Ping every PC from every other PC over IPv6.

## Check your work

1. Each PC: Desktop > IP Configuration > IPv6 Automatic gets a 2001:db8:1:: or 2001:db8:2:: address.
2. Ping across the routers over IPv6. Then `show ipv6 route` shows the static routes.

Step-by-step guide: [IPv6 basics: SLAAC and IPv6 static routes on the NetPilot blog](https://netpilot.io/blog/configure-ipv6-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer IPv6 basics lab: two 1941 routers R1 and R2 joined on 2001:db8:12::/64, each with a 2960 switch and two PCs. R1's LAN 2001:db8:1::/64 and R2's LAN 2001:db8:2::/64 give PCs addresses by SLAAC, ipv6 unicast-routing on, IPv6 static routes between the routers, link-local addresses FE80::1 and FE80::2. Every PC pings every other PC over IPv6. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IPv6%20basics%20lab%3A%20two%201941%20routers%20R1%20and%20R2%20joined%20on%202001%3Adb8%3A12%3A%3A%2F64%2C%20each%20with%20a%202960%20switch%20and%20two%20PCs.%20R1%27s%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20and%20R2%27s%20LAN%202001%3Adb8%3A2%3A%3A%2F64%20give%20PCs%20addresses%20by%20SLAAC%2C%20ipv6%20unicast-routing%20on%2C%20IPv6%20static%20routes%20between%20the%20routers%2C%20link-local%20addresses%20FE80%3A%3A1%20and%20FE80%3A%3A2.%20Every%20PC%20pings%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
