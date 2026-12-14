# Campus network with VLANs, HSRP, EtherChannel and DHCP: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/red-de-campus-vlan-hsrp-etherchannel-dhcp/) · [Português](../pt/rede-de-campus-vlans-hsrp-etherchannel-dhcp/)

Two 3650 core switches share each VLAN's gateway with HSRP and reach four access switches over LACP EtherChannel, with DHCP for every VLAN and a DNS and web server.

**Download:** [`campus-vlans-hsrp-etherchannel-dhcp.pkt`](campus-vlans-hsrp-etherchannel-dhcp.pkt) (11 devices, 23 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 2.1 (VLANs), 2.2 (Trunks and 802.1Q), 2.4 (EtherChannel (LACP)), 3.5 (First hop redundancy), 4.3 (DHCP and DNS).

## What is in the file

| Device | Model | Type |
|---|---|---|
| CORE1 | 3650-24PS | Layer 3 switch |
| CORE2 | 3650-24PS | Layer 3 switch |
| ACC1 | 2960-24TT | Switch |
| ACC2 | 2960-24TT | Switch |
| ACC3 | 2960-24TT | Switch |
| ACC4 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Create VLANs 10 ADMIN, 20 STAFF, 30 STUDENTS, 40 VOICE and 50 SERVERS on every switch.
2. Join each core switch to each access switch with an LACP EtherChannel trunk, and the two cores with a two-link LACP EtherChannel.
3. Give both cores an address in every VLAN and an HSRP group with the virtual gateway .1, CORE1 active.
4. Make CORE1 the DHCP server for VLANs 10 to 40.
5. Put the server in VLAN 50 at 10.10.50.10 with DNS and the web page for www.campus.lab.
6. Set every PC to DHCP and open www.campus.lab from one.

## Check your work

1. A PC on any access switch: Desktop > IP Configuration > DHCP gets a 10.10.x.x address.
2. Desktop > Web Browser: `www.campus.lab` opens.
3. On CORE1: `show standby brief` and `show etherchannel summary`.

Step-by-step guide: [Campus network with VLANs, HSRP, EtherChannel and DHCP on the NetPilot blog](https://netpilot.io/blog/how-to-design-campus-university-network-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer campus lab: two 3650 core switches CORE1 and CORE2 with HSRP for every VLAN (CORE1 active), each core joined to four 2960 access switches ACC1 to ACC4 with LACP EtherChannel, and a two-link LACP EtherChannel between the cores. Five named VLANs: 10 ADMIN, 20 STAFF, 30 STUDENTS, 40 VOICE, 50 SERVERS, subnets 10.10.<vlan>.0/24, HSRP virtual gateway .1. CORE1 is the DHCP server for VLANs 10 to 40. A server in VLAN 50 (10.10.50.10) runs DNS and a web page for www.campus.lab. One PC per access switch on DHCP. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20campus%20lab%3A%20two%203650%20core%20switches%20CORE1%20and%20CORE2%20with%20HSRP%20for%20every%20VLAN%20%28CORE1%20active%29%2C%20each%20core%20joined%20to%20four%202960%20access%20switches%20ACC1%20to%20ACC4%20with%20LACP%20EtherChannel%2C%20and%20a%20two-link%20LACP%20EtherChannel%20between%20the%20cores.%20Five%20named%20VLANs%3A%2010%20ADMIN%2C%2020%20STAFF%2C%2030%20STUDENTS%2C%2040%20VOICE%2C%2050%20SERVERS%2C%20subnets%2010.10.%3Cvlan%3E.0%2F24%2C%20HSRP%20virtual%20gateway%20.1.%20CORE1%20is%20the%20DHCP%20server%20for%20VLANs%2010%20to%2040.%20A%20server%20in%20VLAN%2050%20%2810.10.50.10%29%20runs%20DNS%20and%20a%20web%20page%20for%20www.campus.lab.%20One%20PC%20per%20access%20switch%20on%20DHCP.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
