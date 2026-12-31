# ASA 5506-X firewalls with a DMZ, NAT and a site-to-site VPN: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/firewall-asa-dmz-nat-vpn-ipsec-sitio-a-sitio/) · [Português](../pt/firewall-asa-dmz-nat-vpn-ipsec-site-to-site/)

Two sites, each behind an ASA 5506-X: PAT to the internet, a DMZ web server published with static NAT, and an IPsec VPN between the inside LANs. Packet Tracer's ASA cannot send one host both to the internet and through the VPN, so in each inside LAN the lower half (PC-A1, PC-B1) uses the internet and the upper half (PC-A2, PC-B2) uses the VPN.

**Download:** [`asa-firewall-dmz-site-to-site-vpn.pkt`](asa-firewall-dmz-site-to-site-vpn.pkt) (13 devices, 12 links). Packet Tracer 9.0 or later.

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Two%20sites%2C%20each%20behind%20an%20ASA%205506-X%2C%20a%20DMZ%20web%20server%20at%20one%2C%20NAT%20to%20an%20ISP%2C%20and%20a%20site-to-site%20IPsec%20VPN%20between%20the%20inside%20LANs.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-firewall-dmz-site-to-site-vpn-top).

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-16: every check below passed there.

**CCNA 200-301 v2.0:** 4.3 (NAT and PAT), 4.5 (IPsec VPNs), 4.6 (IPv4 access control lists).

**CCNA 200-301 v1.1:** 4.1 (NAT), 5.5 (IPsec VPNs), 5.6 (Access control lists).

## What is in the file

| Device | Model | Type |
|---|---|---|
| ISP | 2911 | Router |
| ASA-A | 5506-X | Firewall |
| ASA-B | 5506-X | Firewall |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| ISP-SW | 2960-24TT | Switch |
| WEB-DMZ | Server-PT | Server |
| Inet-Server | Server-PT | Server |
| Inet-PC | PC-PT | PC |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. On ASA-A, name and address outside (G1/1, security 0), inside (G1/2, security 100) and dmz (G1/3, security 50). On ASA-B, outside and inside.
2. Give each ASA a default route to the ISP router.
3. Add dynamic PAT to the outside interface for 10.1.0.0/25 on ASA-A and 10.2.0.0/25 on ASA-B.
4. Publish the DMZ web server 172.16.1.10 as 203.0.113.10 with static NAT, and permit web traffic to it in the outside access list.
5. On both ASAs, build the VPN for 10.1.0.128/25 to 10.2.0.128/25: an IKEv1 policy, a transform set, a tunnel group with the shared key, and a crypto map on outside.
6. Bring the tunnel up from PC-B2, then read it with `show crypto isakmp sa`.

## Check your work

1. Start the VPN from Site B, before PC-A2 sends anything: on PC-B2, `ping -n 30 10.1.0.130`. About the first 11 pings time out while the tunnel comes up, then every ping replies. If PC-A2 pings first, the tunnel stays down in Packet Tracer.
2. Then from PC-A2, `ping -n 10 10.2.0.130`: all 10 reply.
3. On ASA-A, `show crypto isakmp sa`: one active SA with peer 198.51.100.2, state QM_IDLE.
4. From PC-A1 and PC-B1, ping 192.0.2.10 (the first ping or two can time out) and open `http://192.0.2.10`.
5. From PC-A1, open `http://172.16.1.10`: the DMZ page loads.
6. From Inet-PC, open `http://203.0.113.10`: the same DMZ page loads. A ping from Inet-PC to 10.1.0.10 gets no reply from it.

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Two sites, each behind an ASA 5506-X, a DMZ web server at one, NAT to an ISP, and a site-to-site IPsec VPN between the inside LANs. As a Packet Tracer file.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Two%20sites%2C%20each%20behind%20an%20ASA%205506-X%2C%20a%20DMZ%20web%20server%20at%20one%2C%20NAT%20to%20an%20ISP%2C%20and%20a%20site-to-site%20IPsec%20VPN%20between%20the%20inside%20LANs.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-firewall-dmz-site-to-site-vpn-bottom), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

[All Packet Tracer labs](../README.md)
