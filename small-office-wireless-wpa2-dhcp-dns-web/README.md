# Small office wireless network with WPA2, DHCP, DNS and a web server: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/red-inalambrica-oficina-wpa2-dhcp-dns-web/) · [Português](../pt/rede-sem-fio-escritorio-wpa2-dhcp-dns-web/)

A 1941 router, a 2960 switch, an access point with WPA2-PSK, a server for DHCP, DNS and a web page, three wireless laptops, a smartphone and two wired PCs.

**Download:** [`small-office-wireless-wpa2-dhcp-dns-web.pkt`](small-office-wireless-wpa2-dhcp-dns-web.pkt) (10 devices, 5 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 1.2 (Network topology architectures), 1.11 (Wireless principles), 4.3 (DHCP and DNS), 5.9 (Wireless security protocols), 5.10 (WLAN with WPA2 PSK).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Access point |
| LAP1 | Laptop-PT | Laptop |
| LAP2 | Laptop-PT | Laptop |
| LAP3 | Laptop-PT | Laptop |
| PHONE1 | SMARTPHONE-PT | Smartphone |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Address the LAN 192.168.1.0/24: router .1, server .10.
2. On the server, turn on DHCP, DNS and the web page for www.office.lab.
3. On the access point, set SSID OFFICE with WPA2-PSK key Office2026.
4. Give the laptops and the smartphone wireless cards and join them to OFFICE.
5. Open www.office.lab from a wireless client.

## Check your work

1. Each laptop and the phone show a wireless link to AP1 and a 192.168.1.x address from the server.
2. On a laptop, Desktop > Web Browser: `www.office.lab` opens.

Step-by-step guide: [Small office wireless network with WPA2, DHCP, DNS and a web server on the NetPilot blog](https://netpilot.io/blog/configure-wireless-cisco-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer small office network: a 1941 router, a 2960 switch, a server that runs DHCP, DNS and a web page at www.office.lab, an AccessPoint-PT with SSID OFFICE and WPA2-PSK key Office2026, three wireless laptops and one smartphone on that SSID, and two wired PCs. LAN 192.168.1.0/24, router .1, server .10. Every wireless client gets an address from the server and opens www.office.lab. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20small%20office%20network%3A%20a%201941%20router%2C%20a%202960%20switch%2C%20a%20server%20that%20runs%20DHCP%2C%20DNS%20and%20a%20web%20page%20at%20www.office.lab%2C%20an%20AccessPoint-PT%20with%20SSID%20OFFICE%20and%20WPA2-PSK%20key%20Office2026%2C%20three%20wireless%20laptops%20and%20one%20smartphone%20on%20that%20SSID%2C%20and%20two%20wired%20PCs.%20LAN%20192.168.1.0%2F24%2C%20router%20.1%2C%20server%20.10.%20Every%20wireless%20client%20gets%20an%20address%20from%20the%20server%20and%20opens%20www.office.lab.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
