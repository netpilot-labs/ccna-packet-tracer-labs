# Beginner labs: static NAT, PAT with an ACL and static routing: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/nat-estatico-pat-rutas-estaticas-principiantes/) · [Português](../pt/nat-estatico-pat-rota-estatica-iniciante/)

Three small labs in one file, each with every command kept in the running config so `show running-config` shows how it is done.

**Download:** [`static-nat-pat-static-routing-beginner.pkt`](static-nat-pat-static-routing-beginner.pkt) (12 devices, 9 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 3.3 (IPv4 and IPv6 static routing), 4.1 (NAT), 5.6 (Access control lists).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 1941 | Router |
| R2 | 1941 | Router |
| R3 | 1941 | Router |
| R4 | 1941 | Router |
| SW2 | 2960-24TT | Switch |
| WebSrv | Server-PT | Server |
| OutSrv2 | Server-PT | Server |
| OutPC1 | PC-PT | PC |
| PC2A | PC-PT | PC |
| PC2B | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Static NAT: map the web server 192.168.1.10 to 203.0.113.10 and mark the inside and outside interfaces.
2. PAT: write an extended ACL for 192.168.2.0/24 and use it with `overload` on the outside interface.
3. Static routing: add a route on each router to the other router's LAN.
4. Find each part in `show running-config` and run its check below.

## Check your work

1. Static NAT: `show ip nat translations` on its router lists 192.168.1.10 to 203.0.113.10.
2. PAT: ping out from a 192.168.2.x PC, then `show ip nat translations`.
3. Static routing: the two PCs ping each other. Then `show ip route` shows the `S` routes.

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> I am a beginner. Build one Cisco Packet Tracer file with three small labs side by side: (1) static NAT: a 1941 router maps a web server 192.168.1.10 to 203.0.113.10. (2) PAT: a 1941 router with an extended ACL lets 192.168.2.0/24 out on its outside address. (3) static routing between two 1941 routers, each with one PC. Keep every command in the running config so I can see them with show running-config, and tell me how to check each one. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=I%20am%20a%20beginner.%20Build%20one%20Cisco%20Packet%20Tracer%20file%20with%20three%20small%20labs%20side%20by%20side%3A%20%281%29%20static%20NAT%3A%20a%201941%20router%20maps%20a%20web%20server%20192.168.1.10%20to%20203.0.113.10.%20%282%29%20PAT%3A%20a%201941%20router%20with%20an%20extended%20ACL%20lets%20192.168.2.0%2F24%20out%20on%20its%20outside%20address.%20%283%29%20static%20routing%20between%20two%201941%20routers%2C%20each%20with%20one%20PC.%20Keep%20every%20command%20in%20the%20running%20config%20so%20I%20can%20see%20them%20with%20show%20running-config%2C%20and%20tell%20me%20how%20to%20check%20each%20one.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
