# Site-to-site IPsec VPN between two routers, with NAT to the internet: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/vpn-ipsec-sitio-a-sitio-routers-nat-internet/) · [Português](../pt/vpn-ipsec-site-a-site-roteadores-nat-internet/)

Two offices, each behind a 2911 router, joined through an ISP router that has no route to either office. Office-to-office traffic goes through an IPsec tunnel, and everything else leaves with PAT to a web server on the internet. The point to study is the NAT access list, which leaves the VPN traffic out.

**Download:** [`router-site-to-site-ipsec-vpn-nat-internet.pkt`](router-site-to-site-ipsec-vpn-nat-internet.pkt) (10 devices, 9 links). Packet Tracer 9.0 or later.

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Two%20offices%20with%20a%202911%20router%20each%2C%20joined%20through%20an%20ISP%20router%20that%20knows%20nothing%20about%20the%20office%20networks.%20Build%20a%20site-to-site%20IPsec%20VPN%20between%20the%20two%20routers%2C%20PCs%20in%20each%20office%20still%20reach%20a%20web%20server%20on%20the%20internet%20with%20NAT%2C%20and%20tell%20me%20how%20to%20prove%20the%20traffic%20is%20encrypted.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=router-site-to-site-ipsec-vpn-nat-internet-top).

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-27: every check below passed there.

**CCNA 200-301 v2.0:** 4.3 (NAT and PAT), 4.5 (IPsec VPNs).

**CCNA 200-301 v1.1:** 4.1 (NAT), 5.5 (IPsec VPNs).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| ISP | 2911 | Router |
| R2 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| Web | Server-PT | Server |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Address office A 192.168.1.0/24 (R1 G0/1 .1, PC-A1 .10, PC-A2 .11) and office B 192.168.2.0/24 (R2 G0/1 .1, PC-B1 .10, PC-B2 .11), each PC with its router as gateway.
2. Address the internet side: R1 G0/0 198.51.100.2/30 to ISP G0/0 .1, R2 G0/0 198.51.100.6/30 to ISP G0/1 .5, and ISP G0/2 203.0.113.1/24 to the server Web .10. R1 and R2 each get a default route to the ISP. The ISP gets no route to the offices.
3. On R1 and R2, build the tunnel: `crypto isakmp policy 10` (AES 256, SHA, pre-shared key, group 2), the key for the other router's address, the transform set `esp-aes 256 esp-sha-hmac`, access list 101 from the own LAN to the other LAN, and a crypto map on G0/0.
4. On both, access list 110 first denies the own LAN to the other LAN, then permits the own LAN to any. Use it for `ip nat inside source list 110 interface GigabitEthernet0/0 overload`.
5. Prove the encryption: in Simulation mode, filter on ICMP, send a ping from PC-A1 to PC-B1 and open the packet at the ISP. Look for ESP between 198.51.100.2 and 198.51.100.6.

## Check your work

1. From PC-A1, keep sending pings to PC-B1 (192.168.2.10), with Add Simple PDU for example. The first 8 or so fail while the tunnel comes up, then every one gets through. After that, PC-B1 pings PC-A1 (192.168.1.10) every time.
2. On R1, `show crypto ipsec sa`: the encrypted and the decrypted packet counts are both above zero.
3. On PC-A1 and on PC-B1, Desktop > Web Browser: `http://203.0.113.10` opens the page of the internet web server.

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Two offices with a 2911 router each, joined through an ISP router that knows nothing about the office networks. Build a site-to-site IPsec VPN between the two routers, PCs in each office still reach a web server on the internet with NAT, and tell me how to prove the traffic is encrypted. As a Packet Tracer file.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Two%20offices%20with%20a%202911%20router%20each%2C%20joined%20through%20an%20ISP%20router%20that%20knows%20nothing%20about%20the%20office%20networks.%20Build%20a%20site-to-site%20IPsec%20VPN%20between%20the%20two%20routers%2C%20PCs%20in%20each%20office%20still%20reach%20a%20web%20server%20on%20the%20internet%20with%20NAT%2C%20and%20tell%20me%20how%20to%20prove%20the%20traffic%20is%20encrypted.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=router-site-to-site-ipsec-vpn-nat-internet-bottom), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

[All Packet Tracer labs](../README.md)
