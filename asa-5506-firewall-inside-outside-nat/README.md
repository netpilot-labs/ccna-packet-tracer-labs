# ASA 5506-X firewall: inside, outside, PAT and inspection: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/firewall-asa-5506-x-inside-outside-pat/) · [Português](../pt/firewall-asa-5506-inside-outside-pat/)

An ASA 5506-X gives inside PCs DHCP and PAT to the outside, inspects ICMP and HTTP so replies come back, and lets nothing in from outside.

**Download:** [`asa-5506-firewall-inside-outside-nat.pkt`](asa-5506-firewall-inside-outside-nat.pkt) (6 devices, 5 links). Packet Tracer 9.0 or later.

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20ASA%20firewall%20lab%3A%20an%20ASA%205506-X%20with%20inside%20%28G1%2F2%2C%20192.168.1.1%2F24%2C%20security%20100%29%20and%20outside%20%28G1%2F1%2C%20209.165.200.226%2F29%2C%20security%200%29%2C%20a%202960%20switch%20with%20two%20inside%20PCs%20on%20DHCP%20from%20the%20ASA%2C%20an%20outside%20router%20R1%20%28209.165.200.225%29%20with%20a%20web%20server%20behind%20it%20at%2010.10.10.10.%20Dynamic%20PAT%20for%20inside%20to%20outside%2C%20an%20inspection%20policy%20so%20ICMP%20and%20HTTP%20replies%20come%20back%2C%20and%20a%20default%20route%20to%20R1.%20Inside%20PCs%20ping%20and%20open%20the%20web%20server.%20The%20outside%20cannot%20start%20a%20connection%20in.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-5506-firewall-inside-outside-nat-top).

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301 v2.0:** 4.3 (NAT and PAT).

**CCNA 200-301 v1.1:** 1.1 (Network components), 4.1 (NAT), 4.3 (DHCP and DNS).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| ASA1 | 5506-X | Firewall |
| SW1 | 2960-24TT | Switch |
| WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Name and address the ASA's inside (G1/2, security 100) and outside (G1/1, security 0) interfaces.
2. Run a DHCP server on the inside for the two PCs.
3. Add a default route to R1 at 209.165.200.225.
4. Add dynamic PAT from inside to outside.
5. Add the inspection policy for ICMP and HTTP, then show that the outside cannot start a connection in.

## Check your work

1. An inside PC gets a 192.168.1.x address by DHCP.
2. From it, ping 10.10.10.10 and open `http://10.10.10.10`.
3. On the ASA: `show xlate`.

Step-by-step guide: [ASA 5506-X firewall: inside, outside, PAT and inspection on the NetPilot blog](https://netpilot.io/blog/configure-asa-firewall-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer ASA firewall lab: an ASA 5506-X with inside (G1/2, 192.168.1.1/24, security 100) and outside (G1/1, 209.165.200.226/29, security 0), a 2960 switch with two inside PCs on DHCP from the ASA, an outside router R1 (209.165.200.225) with a web server behind it at 10.10.10.10. Dynamic PAT for inside to outside, an inspection policy so ICMP and HTTP replies come back, and a default route to R1. Inside PCs ping and open the web server. The outside cannot start a connection in. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20ASA%20firewall%20lab%3A%20an%20ASA%205506-X%20with%20inside%20%28G1%2F2%2C%20192.168.1.1%2F24%2C%20security%20100%29%20and%20outside%20%28G1%2F1%2C%20209.165.200.226%2F29%2C%20security%200%29%2C%20a%202960%20switch%20with%20two%20inside%20PCs%20on%20DHCP%20from%20the%20ASA%2C%20an%20outside%20router%20R1%20%28209.165.200.225%29%20with%20a%20web%20server%20behind%20it%20at%2010.10.10.10.%20Dynamic%20PAT%20for%20inside%20to%20outside%2C%20an%20inspection%20policy%20so%20ICMP%20and%20HTTP%20replies%20come%20back%2C%20and%20a%20default%20route%20to%20R1.%20Inside%20PCs%20ping%20and%20open%20the%20web%20server.%20The%20outside%20cannot%20start%20a%20connection%20in.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-5506-firewall-inside-outside-nat-bottom), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

[All Packet Tracer labs](../README.md)
