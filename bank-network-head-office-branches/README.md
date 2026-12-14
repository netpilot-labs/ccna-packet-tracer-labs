# Bank network: head office and three branches: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/red-bancaria-oficina-central-y-sucursales/) · [Português](../pt/rede-de-banco-matriz-e-agencias/)

A head office with dual ISP edge routers, an HSRP core, department and voice VLANs, a server farm and staff wireless, plus three branches, all in OSPF area 0.

**Download:** [`bank-network-head-office-branches.pkt`](bank-network-head-office-branches.pkt) (30 devices, 29 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 1.2 (Network topology architectures), 2.1 (VLANs), 3.4 (Single area OSPFv2), 3.5 (First hop redundancy), 4.3 (DHCP and DNS).

## What is in the file

| Device | Model | Type |
|---|---|---|
| ISP1 | 2911 | Router |
| ISP2 | 2911 | Router |
| Edge1 | ISR4331 | Router |
| Edge2 | ISR4331 | Router |
| Branch1 | 2911 | Router |
| Branch2 | 2911 | Router |
| Branch3 | 2911 | Router |
| HQ-Acc | 3560-24PS | Layer 3 switch |
| B1-SW | 3560-24PS | Layer 3 switch |
| B2-SW | 3560-24PS | Layer 3 switch |
| B3-SW | 3560-24PS | Layer 3 switch |
| Core1 | 3650-24PS | Layer 3 switch |
| Core2 | 3650-24PS | Layer 3 switch |
| DHCP-SRV | Server-PT | Server |
| DNS-SRV | Server-PT | Server |
| WEB-SRV | Server-PT | Server |
| HQ-Teller-PC | PC-PT | PC |
| HQ-Loan-PC | PC-PT | PC |
| B1-PC1 | PC-PT | PC |
| B1-PC2 | PC-PT | PC |
| B2-PC1 | PC-PT | PC |
| B2-PC2 | PC-PT | PC |
| B3-PC1 | PC-PT | PC |
| B3-PC2 | PC-PT | PC |
| HQ-AP | AccessPoint-PT | Access point |
| HQ-Laptop | Laptop-PT | Laptop |
| HQ-Phone | 7960 | IP phone |
| B1-Phone | 7960 | IP phone |
| B2-Phone | 7960 | IP phone |
| B3-Phone | 7960 | IP phone |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. At head office, create VLANs for Management, Tellers, Loans, Servers and Voice, and give the two core switches HSRP for each one.
2. Connect the two edge routers to the two ISPs.
3. Put the DHCP, DNS and web servers in the server farm, the access point on the staff network and the IP phones on the voice VLAN.
4. At each branch, set up the router, the switch, two PCs and an IP phone.
5. Run OSPF area 0 between all sites and open the head office web server by name from every branch.

## Check your work

1. From a PC in each branch, Desktop > Web Browser opens the head office web server by name.
2. On a head office core switch: `show standby brief`.

Step-by-step guide: [Bank network: head office and three branches on the NetPilot blog](https://netpilot.io/blog/how-to-design-office-network-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer bank network: a head office and three branches. Head office: two ISR 4331 edge routers to two ISPs, two 3650 core switches with HSRP, VLANs for Management, Tellers, Loans, Servers and Voice, a server farm with DHCP, DNS and a web server, a wireless access point for staff and IP phones on the voice VLAN. Each branch: one 2911 router, one 2960 switch, two PCs and an IP phone. OSPF area 0 between all sites. A PC in every branch must reach the head office web server by name. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20bank%20network%3A%20a%20head%20office%20and%20three%20branches.%20Head%20office%3A%20two%20ISR%204331%20edge%20routers%20to%20two%20ISPs%2C%20two%203650%20core%20switches%20with%20HSRP%2C%20VLANs%20for%20Management%2C%20Tellers%2C%20Loans%2C%20Servers%20and%20Voice%2C%20a%20server%20farm%20with%20DHCP%2C%20DNS%20and%20a%20web%20server%2C%20a%20wireless%20access%20point%20for%20staff%20and%20IP%20phones%20on%20the%20voice%20VLAN.%20Each%20branch%3A%20one%202911%20router%2C%20one%202960%20switch%2C%20two%20PCs%20and%20an%20IP%20phone.%20OSPF%20area%200%20between%20all%20sites.%20A%20PC%20in%20every%20branch%20must%20reach%20the%20head%20office%20web%20server%20by%20name.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
