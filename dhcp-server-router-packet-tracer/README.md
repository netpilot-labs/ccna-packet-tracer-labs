# DHCP on a router for VLANs and a remote LAN with ip helper-address: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/servidor-dhcp-en-router-ip-helper-address/) · [Português](../pt/servidor-dhcp-no-roteador-ip-helper-address/)

A 1941 router serves DHCP to two VLANs through router-on-a-stick and to a second router's LAN through a DHCP relay.

**Download:** [`dhcp-server-router-packet-tracer.pkt`](dhcp-server-router-packet-tracer.pkt) (10 devices, 9 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 2.1 (VLANs), 4.3 (DHCP and DNS), 4.6 (DHCP client and relay).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 1941 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| PC5 | PC-PT | PC |
| PC6 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Set up router-on-a-stick on R1 for VLAN 10 and VLAN 20, gateway .1.
2. On R1, exclude the first ten addresses of each network and add a DHCP pool per network with DNS 8.8.8.8.
3. Add a pool for R2's LAN 192.168.30.0/24 and set `ip helper-address` on R2's LAN interface.
4. Set every PC to DHCP and check which pool each address came from.

## Check your work

1. Each PC: Desktop > IP Configuration > DHCP gets an address from its own pool.
2. On R1: `show ip dhcp binding` lists every PC.

Step-by-step guide: [DHCP on a router for VLANs and a remote LAN with ip helper-address on the NetPilot blog](https://netpilot.io/blog/configure-dhcp-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer DHCP lab: a 1941 router R1 is the DHCP server for two VLANs on a 2960 switch through router-on-a-stick, VLAN 10 192.168.10.0/24 and VLAN 20 192.168.20.0/24, gateway .1, the first ten addresses excluded, DNS 8.8.8.8. A second router R2 has a LAN 192.168.30.0/24 whose PCs get addresses from R1 through ip helper-address. Two PCs per network, all on DHCP. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20DHCP%20lab%3A%20a%201941%20router%20R1%20is%20the%20DHCP%20server%20for%20two%20VLANs%20on%20a%202960%20switch%20through%20router-on-a-stick%2C%20VLAN%2010%20192.168.10.0%2F24%20and%20VLAN%2020%20192.168.20.0%2F24%2C%20gateway%20.1%2C%20the%20first%20ten%20addresses%20excluded%2C%20DNS%208.8.8.8.%20A%20second%20router%20R2%20has%20a%20LAN%20192.168.30.0%2F24%20whose%20PCs%20get%20addresses%20from%20R1%20through%20ip%20helper-address.%20Two%20PCs%20per%20network%2C%20all%20on%20DHCP.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
