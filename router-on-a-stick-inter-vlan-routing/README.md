# Router-on-a-stick inter-VLAN routing: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/enrutamiento-inter-vlan-router-on-a-stick/) · [Português](../pt/roteamento-entre-vlans-router-on-a-stick/)

One 2911 router routes between three VLANs on a 2960 switch over a single 802.1Q trunk, with two PCs in each VLAN.

**Download:** [`router-on-a-stick-inter-vlan-routing.pkt`](router-on-a-stick-inter-vlan-routing.pkt) (8 devices, 7 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 1.6 (IPv4 addressing and subnetting), 2.1 (VLANs), 2.2 (Trunks and 802.1Q).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC-S1 | PC-PT | PC |
| PC-S2 | PC-PT | PC |
| PC-H1 | PC-PT | PC |
| PC-H2 | PC-PT | PC |
| PC-I1 | PC-PT | PC |
| PC-I2 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. On SW1, create VLAN 10 Sales, VLAN 20 HR and VLAN 30 IT, and put two PC ports in each.
2. Make SW1 G0/1 an 802.1Q trunk.
3. On R1, bring up G0/0 and add sub-interfaces G0/0.10, G0/0.20 and G0/0.30 with `encapsulation dot1Q` and the .1 gateway of each VLAN.
4. Give each PC its static address (.10 or .11) and its VLAN's gateway.
5. Ping from every VLAN to the other two.

## Check your work

1. On PC-S1, Desktop > Command Prompt: `ping 192.168.20.10` and `ping 192.168.30.11`. The first ping can time out while ARP resolves.
2. On R1: `show ip interface brief` lists G0/0.10, G0/0.20 and G0/0.30 up.

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build me a Cisco Packet Tracer file for router-on-a-stick inter-VLAN routing. One 2911 router R1, one 2960 switch SW1, and six PCs: two in each of VLAN 10 (Sales, 192.168.10.0/24), VLAN 20 (HR, 192.168.20.0/24) and VLAN 30 (IT, 192.168.30.0/24). R1 G0/0 is an 802.1Q trunk to SW1 G0/1 with sub-interfaces G0/0.10, G0/0.20, G0/0.30 using .1 as each gateway. PCs use static addresses .10 and .11. Every PC must ping every other PC. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20router-on-a-stick%20inter-VLAN%20routing.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20and%20six%20PCs%3A%20two%20in%20each%20of%20VLAN%2010%20%28Sales%2C%20192.168.10.0%2F24%29%2C%20VLAN%2020%20%28HR%2C%20192.168.20.0%2F24%29%20and%20VLAN%2030%20%28IT%2C%20192.168.30.0%2F24%29.%20R1%20G0%2F0%20is%20an%20802.1Q%20trunk%20to%20SW1%20G0%2F1%20with%20sub-interfaces%20G0%2F0.10%2C%20G0%2F0.20%2C%20G0%2F0.30%20using%20.1%20as%20each%20gateway.%20PCs%20use%20static%20addresses%20.10%20and%20.11.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
