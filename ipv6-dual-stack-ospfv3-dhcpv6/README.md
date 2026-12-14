# IPv6 dual stack with OSPFv3, SLAAC and stateless DHCPv6: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/ipv6-doble-pila-ospfv3-slaac-dhcpv6/) · [Português](../pt/ipv6-dual-stack-ospfv3-slaac-dhcpv6/)

Three 2911 routers run OSPFv2 and OSPFv3 side by side. One site uses static IPv6 on its PCs, the other SLAAC with stateless DHCPv6 for DNS.

**Download:** [`ipv6-dual-stack-ospfv3-dhcpv6.pkt`](ipv6-dual-stack-ospfv3-dhcpv6.pkt) (9 devices, 8 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 1.8 (IPv6 addressing and prefix), 1.9 (IPv6 address types), 3.4 (Single area OSPFv2).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Address the three router links with IPv4 10.0.x.0/30 and IPv6 2001:db8:0:x::/64.
2. Turn on `ipv6 unicast-routing` and run OSPFv2 and OSPFv3 in area 0 on every router.
3. Give R1's LAN PCs static IPv6 addresses in 2001:db8:1::/64.
4. On R3's LAN, give PCs addresses by SLAAC and the DNS server 2001:db8:1::100 by stateless DHCPv6.
5. Ping every PC from every other PC over IPv6, and find the link-local address of each router interface.

## Check your work

1. On an R3 LAN PC, Desktop > IP Configuration > IPv6 Automatic shows a 2001:db8:3:: address.
2. From that PC, ping an R1 LAN PC's IPv6 address.
3. On R2: `show ipv6 ospf neighbor`.

Step-by-step guide: [IPv6 dual stack with OSPFv3, SLAAC and stateless DHCPv6 on the NetPilot blog](https://netpilot.io/blog/configure-ipv6-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer IPv6 lab: three 2911 routers R1, R2, R3 in a line, dual stack (IPv4 10.0.x.0/30 between them and IPv6 2001:db8:0:x::/64), OSPFv2 and OSPFv3 area 0. R1's LAN 2001:db8:1::/64 has two PCs with static IPv6 addresses. R3's LAN 2001:db8:3::/64 gives its two PCs addresses by SLAAC with stateless DHCPv6 for the DNS server 2001:db8:1::100. Every PC pings every other PC over IPv6. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IPv6%20lab%3A%20three%202911%20routers%20R1%2C%20R2%2C%20R3%20in%20a%20line%2C%20dual%20stack%20%28IPv4%2010.0.x.0%2F30%20between%20them%20and%20IPv6%202001%3Adb8%3A0%3Ax%3A%3A%2F64%29%2C%20OSPFv2%20and%20OSPFv3%20area%200.%20R1%27s%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20has%20two%20PCs%20with%20static%20IPv6%20addresses.%20R3%27s%20LAN%202001%3Adb8%3A3%3A%3A%2F64%20gives%20its%20two%20PCs%20addresses%20by%20SLAAC%20with%20stateless%20DHCPv6%20for%20the%20DNS%20server%202001%3Adb8%3A1%3A%3A100.%20Every%20PC%20pings%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
