# IP phones and a voice VLAN on exact models: 2811, 3650, 3560, hub and AP: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/telefonia-ip-vlan-de-voz-cme/) · [Português](../pt/telefonia-ip-vlan-de-voz-cme/)

A lab built to an exact device list and ports: a 2811 running the phone service, a 3650-24PS core, a 3560-24PS floor switch, a hub, an access point and two 7960 IP phones, with a note per subnet on the canvas.

**Download:** [`ip-phones-voice-vlan-cme-exact-models.pkt`](ip-phones-voice-vlan-cme-exact-models.pkt) (10 devices, 8 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 1.1 (Network components), 2.1 (VLANs), 2.2 (Trunks and 802.1Q).

## What is in the file

| Device | Model | Type |
|---|---|---|
| EDGE | 2811 | Router |
| CORE | 3650-24PS | Layer 3 switch |
| FLOOR1 | 3560-24PS | Layer 3 switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Access point |
| LAP1 | Laptop-PT | Laptop |
| HUB1 | Hub-PT | Hub |
| PHONE1 | 7960 | IP phone |
| PHONE2 | 7960 | IP phone |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Place every device with the exact model and name from the prompt, and cable each port as listed.
2. Create data VLAN 10 and voice VLAN 20 and route both on CORE.
3. On FLOOR1, set the phone ports with the data VLAN and `switchport voice vlan 20`.
4. On EDGE, set up the phone service with extensions 1001 and 1002.
5. Call one phone from the other, and ping PC2 and LAP1 from PC1.

## Check your work

1. Every device has the name and model from the prompt and sits on the port named.
2. PHONE1 and PHONE2 each show one of the extensions 1001 and 1002 (which phone gets which depends on the order they register). Dial the other phone's extension: it rings.
3. PC1 pings PC2 and LAP1.

Step-by-step guide: [IP phones and a voice VLAN on exact models: 2811, 3650, 3560, hub and AP on the NetPilot blog](https://netpilot.io/blog/configure-voip-cisco-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer file with exactly these devices and models: router EDGE (2811) running the IP phone service, switch CORE (3650-24PS), switch FLOOR1 (3560-24PS), a hub HUB1, an AccessPoint-PT AP1, two IP phones (7960) PHONE1 and PHONE2, PC1 and PC2 and a Laptop LAP1 on AP1. EDGE Fa0/0 to CORE G1/0/1. CORE G1/0/2 to FLOOR1 G0/1. FLOOR1 Fa0/1 to HUB1. PC1 on HUB1, PC2 on FLOOR1 Fa0/2, phones on FLOOR1 Fa0/3 and Fa0/4, AP1 on CORE G1/0/3. Data VLAN 10 (10.1.10.0/24) and voice VLAN 20 (10.1.20.0/24), CORE routes both, phones get extensions 1001 and 1002. Put a note on the canvas next to each network with its subnet. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20file%20with%20exactly%20these%20devices%20and%20models%3A%20router%20EDGE%20%282811%29%20running%20the%20IP%20phone%20service%2C%20switch%20CORE%20%283650-24PS%29%2C%20switch%20FLOOR1%20%283560-24PS%29%2C%20a%20hub%20HUB1%2C%20an%20AccessPoint-PT%20AP1%2C%20two%20IP%20phones%20%287960%29%20PHONE1%20and%20PHONE2%2C%20PC1%20and%20PC2%20and%20a%20Laptop%20LAP1%20on%20AP1.%20EDGE%20Fa0%2F0%20to%20CORE%20G1%2F0%2F1.%20CORE%20G1%2F0%2F2%20to%20FLOOR1%20G0%2F1.%20FLOOR1%20Fa0%2F1%20to%20HUB1.%20PC1%20on%20HUB1%2C%20PC2%20on%20FLOOR1%20Fa0%2F2%2C%20phones%20on%20FLOOR1%20Fa0%2F3%20and%20Fa0%2F4%2C%20AP1%20on%20CORE%20G1%2F0%2F3.%20Data%20VLAN%2010%20%2810.1.10.0%2F24%29%20and%20voice%20VLAN%2020%20%2810.1.20.0%2F24%29%2C%20CORE%20routes%20both%2C%20phones%20get%20extensions%201001%20and%201002.%20Put%20a%20note%20on%20the%20canvas%20next%20to%20each%20network%20with%20its%20subnet.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
