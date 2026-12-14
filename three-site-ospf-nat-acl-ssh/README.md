# Three-site enterprise network with OSPF, NAT, ACLs and SSH: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/red-empresarial-tres-sedes-ospf-nat-acl-ssh/) · [Português](../pt/rede-empresa-tres-filiais-ospf-nat-acl-ssh/)

Three ISR 4331 sites in an OSPF triangle with a VLSM plan, PAT to an ISP, a standard and an extended ACL, and SSH-only management with syslog and NTP.

**Download:** [`three-site-ospf-nat-acl-ssh.pkt`](three-site-ospf-nat-acl-ssh.pkt) (14 devices, 14 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 1.6 (IPv4 addressing and subnetting), 3.4 (Single area OSPFv2), 4.1 (NAT), 4.2 (NTP), 4.8 (SSH remote access), 5.6 (Access control lists).

## What is in the file

| Device | Model | Type |
|---|---|---|
| ISP | ISR4331 | Router |
| HQ | ISR4331 | Router |
| BR1 | ISR4331 | Router |
| BR2 | ISR4331 | Router |
| SW-HQ | 2960-24TT | Switch |
| SW-BR1 | 2960-24TT | Switch |
| SW-BR2 | 2960-24TT | Switch |
| SRV-HQ | Server-PT | Server |
| PC-HQ1 | PC-PT | PC |
| PC-HQ2 | PC-PT | PC |
| PC-BR1A | PC-PT | PC |
| PC-BR1B | PC-PT | PC |
| PC-BR2A | PC-PT | PC |
| PC-BR2B | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Split 172.16.0.0/16 into a VLSM plan for the three LANs and the three router links.
2. Run OSPF area 0 on HQ, BR1 and BR2 and check every LAN reaches every LAN.
3. Connect HQ to the ISP on 203.0.113.0/30 and add PAT on HQ for all three LANs.
4. Add the standard ACL that lets only the HQ LAN reach the VTY lines, and the extended ACL on BR2 that stops telnet from BR1's LAN.
5. On every router: SSH version 2 only with the local user admin, the enable secret, a login banner, and syslog and NTP to 172.16.0.10.

## Check your work

1. From a PC at BR1, ping a PC at HQ and at BR2.
2. From a PC at HQ: `ssh -l admin 172.16.x.1` to HQ logs in with the secret from the prompt.
3. On HQ: `show ip nat translations` after a ping to the ISP.

Step-by-step guide: [Three-site enterprise network with OSPF, NAT, ACLs and SSH on the NetPilot blog](https://netpilot.io/blog/configure-ssh-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Make a Cisco Packet Tracer file of a three-site enterprise network. Routers HQ, BR1 and BR2 (ISR 4331) in a triangle running OSPF area 0, each with a LAN switch and two PCs. Use a VLSM plan from 172.16.0.0/16. HQ connects to an ISP router (203.0.113.0/30) with PAT on HQ for all three LANs. Add a standard ACL that only lets the HQ LAN reach the VTY lines, and an extended ACL on BR2 that blocks BR1's LAN from telnet to BR2's LAN. On every router: SSH version 2 only with local user admin / secret NetPilot123, enable secret Cisco123, domain lab.local, RSA keys generated, a login banner, syslog and NTP to a server at HQ (172.16.0.10). Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Make%20a%20Cisco%20Packet%20Tracer%20file%20of%20a%20three-site%20enterprise%20network.%20Routers%20HQ%2C%20BR1%20and%20BR2%20%28ISR%204331%29%20in%20a%20triangle%20running%20OSPF%20area%200%2C%20each%20with%20a%20LAN%20switch%20and%20two%20PCs.%20Use%20a%20VLSM%20plan%20from%20172.16.0.0%2F16.%20HQ%20connects%20to%20an%20ISP%20router%20%28203.0.113.0%2F30%29%20with%20PAT%20on%20HQ%20for%20all%20three%20LANs.%20Add%20a%20standard%20ACL%20that%20only%20lets%20the%20HQ%20LAN%20reach%20the%20VTY%20lines%2C%20and%20an%20extended%20ACL%20on%20BR2%20that%20blocks%20BR1%27s%20LAN%20from%20telnet%20to%20BR2%27s%20LAN.%20On%20every%20router%3A%20SSH%20version%202%20only%20with%20local%20user%20admin%20%2F%20secret%20NetPilot123%2C%20enable%20secret%20Cisco123%2C%20domain%20lab.local%2C%20RSA%20keys%20generated%2C%20a%20login%20banner%2C%20syslog%20and%20NTP%20to%20a%20server%20at%20HQ%20%28172.16.0.10%29.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
