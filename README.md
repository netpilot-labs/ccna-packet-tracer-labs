# CCNA 2.0 Packet Tracer labs: free .pkt files for CCNA 200-301 v2.0

English · [Español](es/) · [Português](pt/)

## Free CCNA course: lab, quiz, video

These labs are the home of a **[free CCNA 200-301 v2.0 course](course/README.md)**: 45 lessons in the order of the
five exam domains, with Packet Tracer labs to do yourself, broken copies to troubleshoot and a five-question quiz each.
For anyone starting the CCNA, from zero to exam day.

1. **Open the lab** on the [lesson page](course/README.md): do the start file, then fix the broken file.
2. **Take the quiz** on the lesson page.
3. **Tick it off** in your copy of the [progress checklist](PROGRESS.md), and keep your work in a [portfolio](PORTFOLIO.md).

New videos join the lessons as they come out on the [NetPilot YouTube channel](https://www.youtube.com/@NetPilotio).
The first one is [lesson 1, your first network](https://www.youtube.com/watch?v=GuphW3SNTno).

Questions and study partners: the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

## The labs at a glance

Free Cisco Packet Tracer labs for the new CCNA exam, 200-301 v2.0 (CCNA 2.0), grouped by its five domains. Each lab has
three files: a **start** file (cabled and named, nothing else configured), the **solution**, and a **broken** version with planted
faults to troubleshoot. Every file is opened and checked in real Packet Tracer before it is published, and each lab
page shows the screenshots from that check. No sign-up needed.

**Which version is your exam?** v2.0 starts on 3 February 2027. The last day to take v1.1 is 2 February 2027. The exam
code is 200-301 for both, and every lab below lists its topics in both: [v2.0 coverage](#ccna-v20-exam-topic-coverage),
[v1.1 coverage](#taking-ccna-v11).

**[Download all 55 labs in one zip](https://github.com/netpilot-labs/ccna-packet-tracer-labs/releases/latest/download/ccna-packet-tracer-labs.zip)**, or open one lab below and take its files there. If the labs help you,
[star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

All 55 labs are live. Watch the repository to hear when one changes.

## CCNA v2.0 troubleshooting labs

Eight of the 29 topics in v2.0 start with "Troubleshoot" or "Diagnose". None did in v1.1. Open the **broken** file of
these labs, find the planted faults with `show` commands and ping, fix them, then check yourself against the fault list
at the bottom of the lab's page.

| v2.0 topic | What you troubleshoot | Labs with a broken file for it |
|---|---|---|
| 1.1 | Interface and cable issues | 2. [Cables and interfaces: speed, duplex and interface errors](1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/) |
| 1.3 | IPv4 addressing and subnetting | 1. [Your first network: cabling, CLI basics and ping](1-network-infrastructure-and-connectivity/01-first-network-cli-basics/)<br>4. [IPv4 addressing, private ranges and checking a client's IP settings](1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/)<br>5. [Subnetting with VLSM: one block split across three LANs](1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/)<br>12. [Router-on-a-stick inter-VLAN routing](2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/) |
| 1.4 | IPv6 addressing and prefixes | 7. [IPv6 addressing: global, link-local, unique local and EUI-64](1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/)<br>24. [IPv6 static routing and SLAAC](3-ip-routing/24-ipv6-static-routing-slaac/) |
| 1.6 | Wired and wireless client connectivity | 56. [Client troubleshooting: IP settings, gateway, DNS and Wi-Fi](1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/)<br>4. [IPv4 addressing, private ranges and checking a client's IP settings](1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/)<br>8. [Wireless basics: SSID, channels and a home router](1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/)<br>9. [Project: a small office with wireless, DHCP, DNS and a web server](1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/)<br>48. [A WLAN with WPA2 PSK in the GUI](2-switching-and-network-access/48-wlan-wpa2-psk-gui/) |
| 1.7 | DHCPv4 client, server and relay | 33. [A DHCP server on a router](1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/)<br>34. [DHCP relay with ip helper-address](1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/)<br>18. [IP phones on a voice VLAN](2-switching-and-network-access/18-ip-phones-voice-vlan/)<br>56. [Client troubleshooting: IP settings, gateway, DNS and Wi-Fi](1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/) |
| 2.4 | Layer 2 and layer 3 connectivity with show, ping and traceroute | 1. [Your first network: cabling, CLI basics and ping](1-network-infrastructure-and-connectivity/01-first-network-cli-basics/)<br>11. [Trunks: 802.1Q, allowed VLANs and the native VLAN](2-switching-and-network-access/11-trunks-802-1q-native-vlan/)<br>13. [Inter-VLAN routing on a layer 3 switch with SVIs](2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/) |
| 3.2 | IPv4 and IPv6 static routing | 22. [IPv4 static routes: network, host and default routes](3-ip-routing/22-ipv4-static-default-host-routes/)<br>23. [A floating static route as a backup link](3-ip-routing/23-floating-static-route-backup-link/)<br>24. [IPv6 static routing and SLAAC](3-ip-routing/24-ipv6-static-routing-slaac/) |
| 4.4 | DNS record issues | 35. [DNS, web and email servers](4-network-services-and-security/35-dns-web-email-servers/)<br>55. [DNS records: A, AAAA and CNAME, and the faults they cause](4-network-services-and-security/55-dns-records-a-aaaa-cname/)<br>39. [Project: a server farm with DHCP, DNS, web, FTP and email](4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/) |

Every other lab has a broken file too.

## The labs

**Need a lab that is not here, or one with your own addresses?** [Describe it in NetPilot](https://app.netpilot.io/sign-in?utm_source=github&utm_medium=readme&utm_campaign=ccna-labs&utm_content=front-top) and get the `.pkt` file.

### 1. Network Infrastructure and Connectivity

25% of the v2.0 exam.

| # | Lab | v2.0 topics | v1.1 topics | Level | Time | Course day |
|---|---|---|---|---|---|---|
| 1 | [Your first network: cabling, CLI basics and ping](1-network-infrastructure-and-connectivity/01-first-network-cli-basics/) | 1.3, 2.4 | 1.1, 1.6 | ⭐ | 20 min | 1, 4 |
| 2 | [Cables and interfaces: speed, duplex and interface errors](1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/) | 1.1 | 1.3, 1.4 | ⭐ | 25 min | 2, 9 |
| 4 | [IPv4 addressing, private ranges and checking a client's IP settings](1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/) | 1.3, 1.6 | 1.6, 1.7, 1.10 | ⭐ | 25 min | 7, 8 |
| 5 | [Subnetting with VLSM: one block split across three LANs](1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/) | 1.3 | 1.6 | ⭐⭐ | 35 min | 13, 14, 15 |
| 7 | [IPv6 addressing: global, link-local, unique local and EUI-64](1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/) | 1.4 | 1.8, 1.9 | ⭐⭐ | 30 min | 31, 32, 33 |
| 8 | [Wireless basics: SSID, channels and a home router](1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/) | 1.5, 1.6 | 1.11 | ⭐ | 20 min | 55 |
| 9 | [Project: a small office with wireless, DHCP, DNS and a web server](1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/) | 1.5, 1.6 | 1.1, 1.2, 1.11, 4.3, 5.10 | ⭐⭐ | 60 min | - |
| 33 | [A DHCP server on a router](1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/) | 1.7 | 4.3, 4.6 | ⭐ | 25 min | 39 |
| 34 | [DHCP relay with ip helper-address](1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/) | 1.7 | 4.3, 4.6 | ⭐⭐ | 30 min | 39 |
| 56 | [Client troubleshooting: IP settings, gateway, DNS and Wi-Fi](1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/) | 1.6, 1.7 | 1.10, 4.6 | ⭐⭐ | 40 min | - |


### 2. Switching and Network Access

25% of the v2.0 exam.

| # | Lab | v2.0 topics | v1.1 topics | Level | Time | Course day |
|---|---|---|---|---|---|---|
| 10 | [VLANs: access ports for data and voice](2-switching-and-network-access/10-vlans-access-ports-data-voice/) | 2.2.a, 2.2.c | 2.1 | ⭐ | 25 min | 16, 46 |
| 11 | [Trunks: 802.1Q, allowed VLANs and the native VLAN](2-switching-and-network-access/11-trunks-802-1q-native-vlan/) | 2.1.b, 2.4 | 2.1, 2.2 | ⭐⭐ | 30 min | 17, 19 |
| 12 | [Router-on-a-stick inter-VLAN routing](2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/) | 1.3, 2.1.b | 1.6, 2.1, 2.2 | ⭐⭐ | 35 min | 18 |
| 13 | [Inter-VLAN routing on a layer 3 switch with SVIs](2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/) | 2.1.a, 2.1.d, 2.4 | 2.1, 3.1 | ⭐⭐ | 30 min | 18 |
| 14 | [CDP and LLDP: map a network you cannot see](2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/) | 2.3 | 2.3 | ⭐ | 20 min | 36 |
| 15 | [Rapid PVST+: root bridge, port roles, PortFast and BPDU guard](2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/) | 2.5 | 2.5 | ⭐⭐ | 40 min | 20, 21, 22 |
| 53 | [Root guard and storm control on switch ports](2-switching-and-network-access/53-root-guard-storm-control/) | 2.5.d, 4.7.c | 2.5 | ⭐⭐ | 30 min | - |
| 16 | [EtherChannel with LACP, layer 2 and layer 3](2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/) | 2.1.c | 2.4 | ⭐⭐ | 35 min | 23 |
| 18 | [IP phones on a voice VLAN](2-switching-and-network-access/18-ip-phones-voice-vlan/) | 1.7, 2.2.c | 1.1, 2.1 | ⭐⭐ | 40 min | 46 |
| 19 | [A wireless LAN controller, lightweight APs and the WLAN GUI](2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/) | 1.5, 2.2.b | 2.6, 2.7, 2.9 | ⭐⭐⭐ | 50 min | 56, 58 |
| 48 | [A WLAN with WPA2 PSK in the GUI](2-switching-and-network-access/48-wlan-wpa2-psk-gui/) | 1.5, 1.6, 2.2.b | 2.9, 5.9, 5.10 | ⭐ | 25 min | 57, 58 |
| 20 | [Project: a campus with VLANs, EtherChannel, HSRP and DHCP](2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/) | 1.7, 2.1.c, 2.1.d, 3.4 | 2.1, 2.2, 2.4, 3.5, 4.3 | ⭐⭐⭐ | 90 min | - |


### 3. IP Routing

20% of the v2.0 exam.

| # | Lab | v2.0 topics | v1.1 topics | Level | Time | Course day |
|---|---|---|---|---|---|---|
| 21 | [Reading the routing table: codes, AD, metric and longest prefix match](3-ip-routing/21-routing-table-longest-prefix-match/) | 3.1 | 3.1, 3.2 | ⭐⭐ | 30 min | 11, 12 |
| 22 | [IPv4 static routes: network, host and default routes](3-ip-routing/22-ipv4-static-default-host-routes/) | 3.2 | 3.3 | ⭐ | 30 min | 11 |
| 23 | [A floating static route as a backup link](3-ip-routing/23-floating-static-route-backup-link/) | 3.1, 3.2 | 3.2, 3.3 | ⭐⭐ | 25 min | 11, 24 |
| 24 | [IPv6 static routing and SLAAC](3-ip-routing/24-ipv6-static-routing-slaac/) | 1.4, 3.2 | 1.8, 3.3 | ⭐⭐ | 35 min | 32, 33 |
| 25 | [Single-area OSPF: neighbors on point-to-point links](3-ip-routing/25-ospf-single-area-point-to-point/) | 3.3 | 3.4 | ⭐⭐ | 35 min | 26 |
| 26 | [OSPF on a shared LAN: DR and BDR election and the router ID](3-ip-routing/26-ospf-dr-bdr-election-router-id/) | 3.3 | 3.4 | ⭐⭐ | 35 min | 27, 28 |
| 27 | [OSPF: a default route, passive interfaces and cost](3-ip-routing/27-ospf-default-route-passive-interfaces/) | 3.1, 3.3 | 3.1, 3.4 | ⭐⭐ | 35 min | 28 |
| 52 | [OSPFv3 for IPv6: single area, beside OSPFv2](3-ip-routing/52-ospfv3-single-area-ipv6/) | 1.4, 3.3 | 1.8, 3.4 | ⭐⭐ | 40 min | - |
| 28 | [First hop redundancy with HSRP](3-ip-routing/28-hsrp-first-hop-redundancy/) | 3.4 | 3.5 | ⭐⭐ | 30 min | 29 |
| 29 | [Project: three sites with OSPF, NAT, ACLs and SSH](3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/) | 3.3, 4.1, 4.3, 4.6 | 1.6, 3.4, 4.1, 4.2, 4.8, 5.6 | ⭐⭐⭐ | 90 min | - |


### 4. Network Services and Security

20% of the v2.0 exam.

| # | Lab | v2.0 topics | v1.1 topics | Level | Time | Course day |
|---|---|---|---|---|---|---|
| 17 | [Managing devices: console, Telnet and SSH](4-network-services-and-security/17-device-management-console-telnet-ssh-https/) | 4.1 | 2.8, 4.8 | ⭐ | 30 min | 42 |
| 40 | [Device access with local passwords and enable secret](4-network-services-and-security/40-local-passwords-enable-secret/) | 4.1 | 5.3 | ⭐ | 20 min | 4 |
| 46 | [AAA: logins checked by a RADIUS server](4-network-services-and-security/46-aaa-radius-server-login/) | 4.1 | 2.8, 5.8 | ⭐⭐ | 35 min | 48 |
| 54 | [SCP: copy a configuration between routers securely](4-network-services-and-security/54-scp-config-backup-ios/) | 4.1, 4.2 | 4.8 | ⭐⭐ | 30 min | - |
| 30 | [Inside source NAT: static and with a pool](4-network-services-and-security/30-static-nat-and-nat-pool/) | 4.3 | 4.1 | ⭐⭐ | 30 min | 44, 45 |
| 31 | [PAT (NAT overload) to the internet](4-network-services-and-security/31-pat-overload-static-routing/) | 3.2, 4.3 | 3.3, 4.1 | ⭐ | 30 min | 45 |
| 35 | [DNS, web and email servers](4-network-services-and-security/35-dns-web-email-servers/) | 4.4 | 4.3 | ⭐ | 30 min | 38 |
| 55 | [DNS records: A, AAAA and CNAME, and the faults they cause](4-network-services-and-security/55-dns-records-a-aaaa-cname/) | 4.4 | 4.3 | ⭐⭐ | 30 min | - |
| 41 | [Standard ACLs](4-network-services-and-security/41-standard-acl/) | 4.6 | 5.6 | ⭐⭐ | 30 min | 34 |
| 42 | [Extended ACLs](4-network-services-and-security/42-extended-acl/) | 4.6 | 5.6 | ⭐⭐ | 35 min | 35 |
| 43 | [Port security](4-network-services-and-security/43-port-security/) | 4.7.e | 5.7 | ⭐ | 25 min | 49 |
| 44 | [DHCP snooping against a rogue DHCP server](4-network-services-and-security/44-dhcp-snooping/) | 4.7.a | 5.7 | ⭐⭐ | 30 min | 50 |
| 47 | [A site-to-site IPsec VPN between two routers](4-network-services-and-security/47-site-to-site-ipsec-vpn/) | 4.5 | 5.5 | ⭐⭐⭐ | 45 min | 53 |
| 39 | [Project: a server farm with DHCP, DNS, web, FTP and email](4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/) | 1.7, 4.4 | 4.3, 4.6, 4.9 | ⭐⭐ | 60 min | - |
| 49 | [Project: a bank head office and branches](4-network-services-and-security/49-project-bank-head-office-branches/) | 3.3, 4.3, 4.6 | 1.6, 2.1, 3.4, 4.1, 5.6 | ⭐⭐⭐ | 120 min | - |


### 5. AI, and Network Operations and Management

10% of the v2.0 exam.

| # | Lab | v2.0 topics | v1.1 topics | Level | Time | Course day |
|---|---|---|---|---|---|---|
| 36 | [SNMP and syslog: what the network tells you](5-ai-and-network-operations/36-snmp-and-syslog/) | 5.4, 5.6 | 4.4, 4.5 | ⭐⭐ | 30 min | 40, 41 |
| 50 | [Controller-based networking with the Packet Tracer network controller](5-ai-and-network-operations/50-network-controller-sdn/) | 5.3 | 6.2, 6.3 | ⭐⭐ | 35 min | 62 |
| Guide | [AI prompts for network operations](5-ai-and-network-operations/ai-prompts-for-network-operations/) | 5.1, 5.2 | 6.4 | - | - | - |


### Foundations

The v2.0 topics do not name these, and the labs above still build on them. All are on v1.1.

| # | Lab | v2.0 topics | v1.1 topics | Level | Time | Course day |
|---|---|---|---|---|---|---|
| 3 | [How a switch learns: the MAC address table, flooding and aging](foundations/03-switching-mac-address-table/) | - | 1.13 | ⭐ | 20 min | 5, 6 |
| 6 | [TCP and UDP in simulation mode: a web page and a DNS lookup](foundations/06-tcp-udp-web-dns-simulation/) | - | 1.5 | ⭐ | 25 min | 30 |
| 32 | [NTP: a server, clients and checking the clock](foundations/32-ntp-client-server/) | - | 4.2 | ⭐ | 20 min | 37 |
| 37 | [QoS: classify and mark voice traffic](foundations/37-qos-classification-marking/) | - | 4.7 | ⭐⭐⭐ | 40 min | 46, 47 |
| 38 | [TFTP and FTP: back up and restore a configuration](foundations/38-tftp-ftp-config-backup/) | - | 4.9 | ⭐ | 25 min | 43 |
| 51 | [REST API calls and JSON from a PC to the network controller](foundations/51-rest-api-json-network-controller/) | - | 6.5, 6.7 | ⭐⭐⭐ | 40 min | 60, 61 |

"Course day" matches each lab to the days of Jeremy's IT Lab free CCNA course ([playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ)), so you can do
the lab after the video. The topic columns use the numbers of Cisco's published exam lists ([v2.0](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf),
[v1.1](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301-CCNA-v1.1.pdf)). These labs are not from Cisco and are not graded: they are plain `.pkt` files for practice.


## CCNA v2.0 exam topic coverage

All 29 topics. A lab marked "coming" in the tables above is not published yet.

| Topic | What | Labs |
|---|---|---|
| 1.1 | Interface and cable issues | 2 |
| 1.2 | Hypervisors, virtual machines and containers | Not in Packet Tracer: it has no hypervisor or containers. |
| 1.3 | IPv4 addressing and subnetting | 1, 4, 5, 12 |
| 1.4 | IPv6 addressing and prefixes | 7, 24, 52 |
| 1.5 | Wireless principles | 8, 9, 19, 48 |
| 1.6 | Wired and wireless client connectivity | 4, 8, 9, 48, 56 |
| 1.7 | DHCPv4 client, server and relay | 18, 20, 33, 34, 39, 56 |
| 2.1 | Switch-to-switch and switch-to-router links | 11, 12, 13, 16, 20 |
| 2.2 | Switch ports for hosts, phones and access points | 10, 18, 19, 48 |
| 2.3 | CDP and LLDP against the documentation | 14 |
| 2.4 | Layer 2 and layer 3 connectivity with show, ping and traceroute | 1, 11, 13 |
| 2.5 | Rapid PVST+ | 15, 53. Packet Tracer has no loop guard. |
| 3.1 | Routing table | 21, 23, 27 |
| 3.2 | IPv4 and IPv6 static routing | 22, 23, 24, 31 |
| 3.3 | Single-area OSPFv2 and OSPFv3 | 25, 26, 27, 29, 49, 52 |
| 3.4 | First hop redundancy status (HSRP and VRRP) | 20, 28. Packet Tracer has HSRP, not VRRP. |
| 4.1 | Local usernames and AAA (TACACS+ and RADIUS) | 17, 29, 40, 46, 54 |
| 4.2 | Secure file transfer (SFTP and SCP) | 54. Packet Tracer has SCP, not SFTP. |
| 4.3 | NAT and PAT | 29, 30, 31, 49 |
| 4.4 | DNS record issues | 35, 39, 55. Packet Tracer serves A, AAAA, CNAME, NS and SOA records, not MX or PTR. |
| 4.5 | IPsec VPNs | 47 |
| 4.6 | IPv4 access control lists | 29, 41, 42, 49 |
| 4.7 | Layer 2 security | 43, 44, 53. Packet Tracer has no RA guard, and it takes the dynamic ARP inspection commands but drops no packet. |
| 5.1 | Agentic AI in network operations | [guide](5-ai-and-network-operations/ai-prompts-for-network-operations/) |
| 5.2 | Prompts for generative AI | [guide](5-ai-and-network-operations/ai-prompts-for-network-operations/) |
| 5.3 | Network management approaches | 50 |
| 5.4 | SNMP | 36 |
| 5.5 | Ansible | Not in Packet Tracer: Ansible does not run inside it. |
| 5.6 | Syslog messages | 36 |

## Taking CCNA v1.1?

The last test day is 2 February 2027. Use the v1.1 column in the tables above, or this index.

<details>
<summary>CCNA 200-301 v1.1 exam topic coverage</summary>

| Topic | What | Labs |
|---|---|---|
| 1.1 | Network components | 1, 9, 18 |
| 1.2 | Network topology architectures | 9 |
| 1.3 | Interface and cabling types | 2 |
| 1.4 | Interface and cable issues | 2 |
| 1.5 | TCP and UDP | 6 |
| 1.6 | IPv4 addressing and subnetting | 1, 4, 5, 12, 29, 49 |
| 1.7 | Private IPv4 addressing | 4 |
| 1.8 | IPv6 addressing and prefix | 7, 24, 52 |
| 1.9 | IPv6 address types | 7 |
| 1.10 | Client IP settings | 4, 56 |
| 1.11 | Wireless principles | 8, 9 |
| 1.12 | Virtualization | Not in Packet Tracer: Server virtualization, containers and VRFs: Packet Tracer has no hypervisor or containers. |
| 1.13 | Switching concepts | 3 |
| 2.1 | VLANs | 10, 11, 12, 13, 18, 20, 49 |
| 2.2 | Trunks and 802.1Q | 11, 12, 20 |
| 2.3 | CDP and LLDP | 14 |
| 2.4 | EtherChannel (LACP) | 16, 20 |
| 2.5 | Rapid PVST+ | 15, 53 |
| 2.6 | Wireless architectures and AP modes | 19 |
| 2.7 | WLAN component connections | 19 |
| 2.8 | Device management access | 17, 46 |
| 2.9 | Wireless LAN GUI configuration | 19, 48 |
| 3.1 | Routing table | 13, 21, 27 |
| 3.2 | Router forwarding decisions | 21, 23 |
| 3.3 | IPv4 and IPv6 static routing | 22, 23, 24, 31 |
| 3.4 | Single-area OSPFv2 | 25, 26, 27, 29, 49, 52 |
| 3.5 | First hop redundancy | 20, 28 |
| 4.1 | NAT | 29, 30, 31, 49 |
| 4.2 | NTP | 29, 32 |
| 4.3 | DHCP and DNS | 9, 20, 33, 34, 35, 39, 55 |
| 4.4 | SNMP | 36 |
| 4.5 | Syslog | 36 |
| 4.6 | DHCP client and relay | 33, 34, 39, 56 |
| 4.7 | QoS per-hop behavior | 37 |
| 4.8 | SSH remote access | 17, 29, 54 |
| 4.9 | TFTP and FTP | 38, 39 |
| 5.1 | Security concepts | Not in Packet Tracer: Threats, vulnerabilities and exploits are concepts, not configuration. |
| 5.2 | Security program elements | Not in Packet Tracer: User awareness, training and physical access control are a program, not configuration. |
| 5.3 | Local passwords | 40 |
| 5.4 | Password policies | Not in Packet Tracer: Password policy, MFA, certificates and biometrics are policy. Labs 40 and 46 configure the parts a device holds. |
| 5.5 | IPsec VPNs | 47 |
| 5.6 | Access control lists | 29, 41, 42, 49 |
| 5.7 | Layer 2 security | 43, 44 |
| 5.8 | AAA | 46 |
| 5.9 | Wireless security protocols | 48 |
| 5.10 | WLAN with WPA2 PSK | 9, 48 |
| 6.1 | Automation and network management | Not in Packet Tracer: How automation changes network management is a concept. |
| 6.2 | Controller-based networking | 50 |
| 6.3 | Software-defined architecture | 50 |
| 6.4 | AI and machine learning | [guide](5-ai-and-network-operations/ai-prompts-for-network-operations/) |
| 6.5 | REST APIs | 51 |
| 6.6 | Ansible and Terraform | Not in Packet Tracer: Ansible and Terraform do not run inside Packet Tracer. |
| 6.7 | JSON | 51 |

</details>

## Beyond the CCNA

| Lab | Why it is extra |
|---|---|
| [Serial WAN with PPP, CHAP and BGP](serial-wan-ppp-chap-bgp-multi-protocol/) | PPP and BGP left the CCNA in 2020 |
| [ASA 5506 firewall: inside, outside and NAT](asa-5506-firewall-inside-outside-nat/) | an ASA is a CCNP Security device |
| [ASA 5506 firewalls: DMZ, NAT and a site-to-site IPsec VPN](asa-firewall-dmz-site-to-site-vpn/) | an ASA is a CCNP Security device, and the IPsec VPN is v2.0 topic 4.5 |
| [IoT smart home](iot-smart-home-packet-tracer/) | IoT is not on the CCNA list |
| [Star, bus, ring and mesh topologies compared](star-bus-ring-mesh-topology-comparison/) | network shapes are a class project topic, not on the CCNA list |
| [VLAN troubleshooting practice with three planted faults](vlan-trunk-gateway-troubleshooting-practice/) | extra troubleshooting practice: VLAN, trunk and gateway faults in one file |
| [Site-to-site IPsec VPN between two routers, with NAT](router-site-to-site-ipsec-vpn-nat-internet/) | lab 47 builds the tunnel alone, this one adds NAT to the internet on the same routers |

## How these files are made

Each lab is built by [NetPilot](https://netpilot.io) from one plain-English prompt that names every device and port,
three times: the solution, the start file and the broken file. Then each file is opened in real Cisco Packet Tracer,
the page's checks are run on the solution and each fault's symptom on the broken file, and the screenshots are taken
there. A file is published only after it passes. For example, lab 1's prompt:

> Build me a Cisco Packet Tracer file for a first network with CLI basics. One 2911 router R1 and one 2960 switch SW1, with R1 G0/0 cabled to SW1 G0/1. Two PCs, PC1 on SW1 F0/1 and PC2 on SW1 F0/2. The LAN is 192.168.1.0/24: R1 G0/0 is 192.168.1.1 with the description LAN, PC1 is 192.168.1.10 and PC2 is 192.168.1.11, both with the default gateway 192.168.1.1. SW1 has the management address 192.168.1.2 on VLAN 1 and the default gateway 192.168.1.1. Both devices have a hostname, a banner motd that says Authorized access only, and no ip domain-lookup. Every device must ping every other device. Do not ask me questions.

## Get a Packet Tracer file for your own lab

Describe the network you need (devices, models, VLANs, addresses, protocols) and get a `.pkt` back:

- **NetPilot app:** [app.netpilot.io](https://app.netpilot.io/sign-in?utm_source=github&utm_medium=readme&utm_campaign=ccna-labs&utm_content=front-bottom), then download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) and ask for a Packet Tracer file.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot) and ask for a Packet Tracer file.

Using Packet Tracer 8.2? Say so in the prompt and you get a file that opens there.

## Want a lab that is not here?

[Request a lab](https://github.com/netpilot-labs/ccna-packet-tracer-labs/issues/new?template=request-a-lab.yml). Every change is in the [change log](CHANGELOG.md).
The whole set is [one zip](https://github.com/netpilot-labs/ccna-packet-tracer-labs/releases/latest/download/ccna-packet-tracer-labs.zip), and older versions are on the [releases page](https://github.com/netpilot-labs/ccna-packet-tracer-labs/releases).

By the NetPilot team. Lab files under the [BSD 3-Clause license](LICENSE).
