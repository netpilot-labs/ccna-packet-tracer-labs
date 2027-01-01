# Free CCNA 200-301 v2.0 course with Packet Tracer labs

[All labs](../README.md) · [Progress checklist](../PROGRESS.md) · [Portfolio guide](../PORTFOLIO.md) · [Study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions)

A free course for the new CCNA exam, 200-301 v2.0 (CCNA 2.0), which starts on 3 February 2027. The labs and quizzes
are ready now: Packet Tracer labs you open and do yourself, a broken copy of each lab to troubleshoot, and a
five-question quiz on every lesson. The 45 lessons follow the five domains of Cisco's
[v2.0 exam topics](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf),
in the order you learn them best. Videos join the lessons as they come out on the
[NetPilot YouTube channel](https://www.youtube.com/@NetPilotio), with David Kim from the NetPilot team.

## Who it is for

- You are studying for the CCNA and want to learn by doing, not only by reading.
- You start from zero: Part 0 assumes nothing beyond a computer with Packet Tracer 9.0 or later.
- You took v1.1 material and want what changed: eight v2.0 topics start with "Troubleshoot" or "Diagnose", and every lab here has a broken file for exactly that.

## How to follow it

1. **Open the lab.** Do the tasks in the start file, run the checks, then find the planted faults in the broken file.
2. **Take the quiz** at the bottom of the lesson page. The answers are folded under it.
3. **Tick the lesson** in your copy of the [progress checklist](../PROGRESS.md).
4. **Keep your work.** The [portfolio guide](../PORTFOLIO.md) turns your finished labs into a GitHub portfolio you can show an employer.
5. **Watch the video** where the lesson has one. Start with [lesson 1](https://www.youtube.com/watch?v=GuphW3SNTno).

Stuck? Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions). A lesson video
carries the lesson's number in its title, so "Lesson 13" on YouTube is lesson 13 here.

A "coming" in the Lab column means the lab is not published yet. A "coming" in the Video column means the video is not
out yet: watch the repository to hear when it is.

## The lessons

### Part 0. Start here

The groundwork the exam assumes you already have.

| Lesson | v2.0 topics | Lab | Video |
|---|---|---|---|
| [01. Your first network: cabling, CLI basics and ping](0-start-here/01-first-network-cli-basics/) | 1.3, 2.4 | [1](../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/) | [watch](https://www.youtube.com/watch?v=GuphW3SNTno) |
| [02. How a switch learns: the MAC address table, flooding and aging](0-start-here/02-how-a-switch-learns/) | groundwork | [3](../foundations/03-switching-mac-address-table/) | [watch](https://www.youtube.com/watch?v=xtElorRigVA) |
| [03. TCP and UDP: a web page and a DNS lookup in simulation mode](0-start-here/03-tcp-and-udp/) | groundwork | [6](../foundations/06-tcp-udp-web-dns-simulation/) | coming |

### Part 1. Network Infrastructure and Connectivity

25% of the v2.0 exam.

| Lesson | v2.0 topics | Lab | Video |
|---|---|---|---|
| [04. Cables and interfaces: speed, duplex and interface errors](1-network-infrastructure-and-connectivity/04-cables-interfaces-speed-duplex/) | 1.1 | [2](../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/) | coming |
| [05. IPv4 addressing, private ranges and a client's IP settings](1-network-infrastructure-and-connectivity/05-ipv4-addressing-private-ranges/) | 1.3 | [4](../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/) | coming |
| [06. Subnetting with VLSM: one block split across three LANs](1-network-infrastructure-and-connectivity/06-subnetting-vlsm/) | 1.3 | [5](../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/) | coming |
| [07. IPv6 addressing: global, link-local, unique local and EUI-64](1-network-infrastructure-and-connectivity/07-ipv6-addressing/) | 1.4 | [7](../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/) | coming |
| [08. Wireless principles: bands, channels, security and interference](1-network-infrastructure-and-connectivity/08-wireless-principles/) | 1.5 | [8](../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/), [48](../2-switching-and-network-access/48-wlan-wpa2-psk-gui/) | coming |
| [09. DHCPv4: a server on a router, and relay with ip helper-address](1-network-infrastructure-and-connectivity/09-dhcpv4-server-and-relay/) | 1.7 | [33](../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/), [34](../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/) | coming |
| [10. Client troubleshooting: IP settings, gateway, DNS and Wi-Fi](1-network-infrastructure-and-connectivity/10-client-connectivity-troubleshooting/) | 1.6 | [56](../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/) | coming |
| [11. Hypervisors, virtual machines and containers](1-network-infrastructure-and-connectivity/11-hypervisors-vms-containers/) | 1.2 | coming | coming |

**Project builds for this part:** [Lab 9. Project: a small office with wireless, DHCP, DNS and a web server](../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/). Each one builds a whole network from several lessons: do it after the lessons above.

### Part 2. Switching and Network Access

25% of the v2.0 exam.

| Lesson | v2.0 topics | Lab | Video |
|---|---|---|---|
| [12. VLANs: access ports for data and voice](2-switching-and-network-access/12-vlans-access-ports/) | 2.2.a, 2.2.c | [10](../2-switching-and-network-access/10-vlans-access-ports-data-voice/) | coming |
| [13. Trunks: 802.1Q, allowed VLANs and the native VLAN](2-switching-and-network-access/13-trunks-802-1q-native-vlan/) | 2.1.b | [11](../2-switching-and-network-access/11-trunks-802-1q-native-vlan/) | coming |
| [14. Inter-VLAN routing: router-on-a-stick and SVIs](2-switching-and-network-access/14-inter-vlan-routing/) | 2.1.a, 2.1.d | [12](../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/), [13](../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/) | [lab 12 faults](https://www.youtube.com/watch?v=TZIhPIQ1cTM), lesson coming |
| [15. EtherChannel with LACP, layer 2 and layer 3](2-switching-and-network-access/15-etherchannel-lacp/) | 2.1.c | [16](../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/) | coming |
| [16. CDP and LLDP: check the network against its documentation](2-switching-and-network-access/16-cdp-lldp/) | 2.3 | [14](../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/) | coming |
| [17. Rapid PVST+: root bridge, port roles, PortFast and the guards](2-switching-and-network-access/17-rapid-pvst/) | 2.5 | [15](../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/), [53](../2-switching-and-network-access/53-root-guard-storm-control/) | coming |
| [18. IP phones on a voice VLAN](2-switching-and-network-access/18-ip-phones-voice-vlan/) | 2.2.c | [18](../2-switching-and-network-access/18-ip-phones-voice-vlan/) | coming |
| [19. A wireless LAN controller, lightweight APs and WLANs in the GUI](2-switching-and-network-access/19-wlc-lightweight-aps/) | 2.2.b, 1.5 | [19](../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/), [48](../2-switching-and-network-access/48-wlan-wpa2-psk-gui/) | coming |
| [20. Troubleshoot layer 2 and layer 3 with show, ping and traceroute](2-switching-and-network-access/20-troubleshoot-layer-2-layer-3/) | 2.4 | [1](../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/), [11](../2-switching-and-network-access/11-trunks-802-1q-native-vlan/), [13](../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/) | coming |

**Project builds for this part:** [Lab 20. Project: a campus with VLANs, EtherChannel, HSRP and DHCP](../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/). Each one builds a whole network from several lessons: do it after the lessons above.

### Part 3. IP Routing

20% of the v2.0 exam.

| Lesson | v2.0 topics | Lab | Video |
|---|---|---|---|
| [21. Reading the routing table: codes, AD, metric and longest prefix match](3-ip-routing/21-routing-table/) | 3.1 | [21](../3-ip-routing/21-routing-table-longest-prefix-match/) | coming |
| [22. IPv4 static routes: network, host and default routes](3-ip-routing/22-ipv4-static-routes/) | 3.2 | [22](../3-ip-routing/22-ipv4-static-default-host-routes/) | coming |
| [23. A floating static route as a backup link](3-ip-routing/23-floating-static-route/) | 3.2.d | [23](../3-ip-routing/23-floating-static-route-backup-link/) | coming |
| [24. IPv6 static routing and SLAAC](3-ip-routing/24-ipv6-static-routing-slaac/) | 1.4, 3.2 | [24](../3-ip-routing/24-ipv6-static-routing-slaac/) | coming |
| [25. Single-area OSPF: neighbors on point-to-point links](3-ip-routing/25-ospf-point-to-point/) | 3.3 | [25](../3-ip-routing/25-ospf-single-area-point-to-point/) | coming |
| [26. OSPF on a shared LAN: DR and BDR election and the router ID](3-ip-routing/26-ospf-dr-bdr-router-id/) | 3.3 | [26](../3-ip-routing/26-ospf-dr-bdr-election-router-id/) | coming |
| [27. OSPF: a default route, passive interfaces and cost](3-ip-routing/27-ospf-default-route-passive-cost/) | 3.1, 3.3 | [27](../3-ip-routing/27-ospf-default-route-passive-interfaces/) | coming |
| [28. OSPFv3 for IPv6: single area, beside OSPFv2](3-ip-routing/28-ospfv3-ipv6/) | 3.3 | [52](../3-ip-routing/52-ospfv3-single-area-ipv6/) | coming |
| [29. First hop redundancy with HSRP](3-ip-routing/29-hsrp/) | 3.4 | [28](../3-ip-routing/28-hsrp-first-hop-redundancy/) | coming |

**Project builds for this part:** [Lab 29. Project: three sites with OSPF, NAT, ACLs and SSH](../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/). Each one builds a whole network from several lessons: do it after the lessons above.

### Part 4. Network Services and Security

20% of the v2.0 exam.

| Lesson | v2.0 topics | Lab | Video |
|---|---|---|---|
| [30. Device access with local passwords and enable secret](4-network-services-and-security/30-local-passwords-enable-secret/) | 4.1 | [40](../4-network-services-and-security/40-local-passwords-enable-secret/) | coming |
| [31. Managing devices: console, Telnet and SSH](4-network-services-and-security/31-console-telnet-ssh/) | 4.1 | [17](../4-network-services-and-security/17-device-management-console-telnet-ssh-https/) | coming |
| [32. AAA: logins checked by a RADIUS server](4-network-services-and-security/32-aaa-radius/) | 4.1 | [46](../4-network-services-and-security/46-aaa-radius-server-login/) | coming |
| [33. SCP: copy a configuration between routers securely](4-network-services-and-security/33-scp-secure-file-transfer/) | 4.2 | [54](../4-network-services-and-security/54-scp-config-backup-ios/) | coming |
| [34. Inside source NAT: static and with a pool](4-network-services-and-security/34-static-nat-nat-pool/) | 4.3 | [30](../4-network-services-and-security/30-static-nat-and-nat-pool/) | coming |
| [35. PAT (NAT overload) to the internet](4-network-services-and-security/35-pat-overload/) | 4.3 | [31](../4-network-services-and-security/31-pat-overload-static-routing/) | coming |
| [36. DNS: servers and the record faults that break names](4-network-services-and-security/36-dns-records/) | 4.4 | [35](../4-network-services-and-security/35-dns-web-email-servers/), [55](../4-network-services-and-security/55-dns-records-a-aaaa-cname/) | coming |
| [37. Standard ACLs](4-network-services-and-security/37-standard-acls/) | 4.6 | [41](../4-network-services-and-security/41-standard-acl/) | coming |
| [38. Extended ACLs](4-network-services-and-security/38-extended-acls/) | 4.6 | [42](../4-network-services-and-security/42-extended-acl/) | coming |
| [39. Port security](4-network-services-and-security/39-port-security/) | 4.7.e | [43](../4-network-services-and-security/43-port-security/) | coming |
| [40. DHCP snooping against a rogue DHCP server](4-network-services-and-security/40-dhcp-snooping/) | 4.7.a | [44](../4-network-services-and-security/44-dhcp-snooping/) | coming |
| [41. IPsec VPNs: site-to-site and remote access](4-network-services-and-security/41-ipsec-vpns/) | 4.5 | [47](../4-network-services-and-security/47-site-to-site-ipsec-vpn/) | coming |

**Project builds for this part:** [Lab 39. Project: a server farm with DHCP, DNS, web, FTP and email](../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/), [Lab 49. Project: a bank head office and branches](../4-network-services-and-security/49-project-bank-head-office-branches/). Each one builds a whole network from several lessons: do it after the lessons above.

### Part 5. AI, and Network Operations and Management

10% of the v2.0 exam.

| Lesson | v2.0 topics | Lab | Video |
|---|---|---|---|
| [42. Network management approaches: device, controller, cloud and code](5-ai-and-network-operations/42-network-management-approaches/) | 5.3 | [50](../5-ai-and-network-operations/50-network-controller-sdn/), [51](../foundations/51-rest-api-json-network-controller/) | coming |
| [43. SNMP and syslog: what the network tells you](5-ai-and-network-operations/43-snmp-and-syslog/) | 5.4, 5.6 | [36](../5-ai-and-network-operations/36-snmp-and-syslog/) | coming |
| [44. AI in network operations: agents and the prompts you send](5-ai-and-network-operations/44-ai-in-network-operations/) | 5.1, 5.2 | [guide](../5-ai-and-network-operations/ai-prompts-for-network-operations/) | coming |
| [45. Configuration management with Ansible](5-ai-and-network-operations/45-ansible/) | 5.5 | coming | coming |

## Extra labs

Not on the v2.0 topic list, still worth an evening each:

- [Lab 32. NTP: a server, clients and checking the clock](../foundations/32-ntp-client-server/)
- [Lab 37. QoS: classify and mark voice traffic](../foundations/37-qos-classification-marking/)
- [Lab 38. TFTP and FTP: back up and restore a configuration](../foundations/38-tftp-ftp-config-backup/)

## Languages

The lab pages already have Spanish ([es](../es/)) and Portuguese ([pt](../pt/)) versions. The lesson pages will follow
the languages the videos come out in: a translated lesson goes in `course/<language code>/`, with the same part and
lesson folder names as the English page (for example `course/es/2-switching-and-network-access/13-trunks-802-1q-native-vlan/`),
and the English page links it in a language line under its title. No lesson is translated yet.

## Want a lab that is not here?

[Request a lab](https://github.com/netpilot-labs/ccna-packet-tracer-labs/issues/new?template=request-a-lab.yml), or describe it in [NetPilot](https://app.netpilot.io/sign-in?utm_source=github&utm_medium=readme&utm_campaign=ccna-course&utm_content=course-bottom) and get the Packet Tracer file free.

These lessons and labs are not from Cisco and are not graded: they are practice for the exam.
