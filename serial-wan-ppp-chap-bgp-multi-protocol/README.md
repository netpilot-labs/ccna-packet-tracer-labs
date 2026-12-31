# Serial WAN with PPP CHAP, HDLC, OSPF, EIGRP, RIPv2 and eBGP: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/wan-serial-ppp-chap-ospf-eigrp-rip-bgp/) · [Português](../pt/wan-serial-ppp-chap-hdlc-ospf-eigrp-rip-bgp/)

Four 2911 routers in a chain of serial links (PPP with CHAP, HDLC, PPP) run OSPF, EIGRP and RIPv2 with redistribution, and eBGP to an ISP.

**Download:** [`serial-wan-ppp-chap-bgp-multi-protocol.pkt`](serial-wan-ppp-chap-bgp-multi-protocol.pkt) (9 devices, 8 links). Packet Tracer 9.0 or later.

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20WAN%20lab%20with%20four%202911%20routers%20R1%20to%20R4%20joined%20in%20a%20chain%20by%20serial%20links%20%28add%20the%20HWIC-2T%20modules%29.%20R1-R2%20serial%20uses%20PPP%20with%20CHAP%2C%20R2-R3%20uses%20HDLC%2C%20R3-R4%20uses%20PPP.%20R1%20and%20R2%20run%20OSPF%20with%20R1%20in%20area%201%20and%20R2%20the%20ABR%20to%20area%200%2C%20R3%20runs%20EIGRP%20100%20with%20R2%2C%20and%20R4%20runs%20RIPv2%20with%20R3.%20Redistribute%20so%20every%20LAN%20reaches%20every%20LAN.%20R4%20also%20has%20eBGP%20AS%2065002%20to%20an%20ISP%20router%20in%20AS%2065001%20advertising%20a%20loopback%208.8.8.8%2F32.%20Each%20router%20has%20one%20LAN%20with%20one%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=serial-wan-ppp-chap-bgp-multi-protocol-top).

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301 v2.0:** 3.1 (Routing table).

**CCNA 200-301 v1.1:** 1.2 (Network topology architectures), 3.1 (Routing table), 3.2 (Router forwarding decisions), 3.4 (Single-area OSPFv2).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| R4 | 2911 | Router |
| ISP | 2911 | Router |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Add HWIC-2T modules and cable R1 to R4 in a chain with serial links.
2. Set PPP with CHAP on R1-R2, HDLC on R2-R3 and PPP on R3-R4.
3. Run OSPF on R1 (area 1) and R2 (the ABR to area 0), EIGRP 100 between R2 and R3, and RIPv2 between R3 and R4.
4. Redistribute between the protocols until every LAN reaches every LAN.
5. On R4, bring up eBGP AS 65002 to the ISP in AS 65001, which advertises 8.8.8.8/32.
6. Read `show ip route` on R1 and name the source of each route.

## Check your work

1. On R1: `show interfaces serial0/0/0` shows encapsulation PPP, up and up.
2. From PC1, ping PC4 and `8.8.8.8`.
3. On R4: `show ip bgp summary` shows the ISP neighbor established.

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer WAN lab with four 2911 routers R1 to R4 joined in a chain by serial links (add the HWIC-2T modules). R1-R2 serial uses PPP with CHAP, R2-R3 uses HDLC, R3-R4 uses PPP. R1 and R2 run OSPF with R1 in area 1 and R2 the ABR to area 0, R3 runs EIGRP 100 with R2, and R4 runs RIPv2 with R3. Redistribute so every LAN reaches every LAN. R4 also has eBGP AS 65002 to an ISP router in AS 65001 advertising a loopback 8.8.8.8/32. Each router has one LAN with one PC. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20WAN%20lab%20with%20four%202911%20routers%20R1%20to%20R4%20joined%20in%20a%20chain%20by%20serial%20links%20%28add%20the%20HWIC-2T%20modules%29.%20R1-R2%20serial%20uses%20PPP%20with%20CHAP%2C%20R2-R3%20uses%20HDLC%2C%20R3-R4%20uses%20PPP.%20R1%20and%20R2%20run%20OSPF%20with%20R1%20in%20area%201%20and%20R2%20the%20ABR%20to%20area%200%2C%20R3%20runs%20EIGRP%20100%20with%20R2%2C%20and%20R4%20runs%20RIPv2%20with%20R3.%20Redistribute%20so%20every%20LAN%20reaches%20every%20LAN.%20R4%20also%20has%20eBGP%20AS%2065002%20to%20an%20ISP%20router%20in%20AS%2065001%20advertising%20a%20loopback%208.8.8.8%2F32.%20Each%20router%20has%20one%20LAN%20with%20one%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=serial-wan-ppp-chap-bgp-multi-protocol-bottom), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

[All Packet Tracer labs](../README.md)
