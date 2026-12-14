# Cisco Packet Tracer labs (.pkt files)

Free Cisco Packet Tracer lab files, each opened and checked in real Packet Tracer, each with the exact prompt that built it. Download a `.pkt`, open it, and run the checks on its page.

| Lab | Topic | File |
|---|---|---|
| [Beginner labs: static NAT, PAT with an ACL and static routing](static-nat-pat-static-routing-beginner/) | Beginner | [`static-nat-pat-static-routing-beginner.pkt`](static-nat-pat-static-routing-beginner/static-nat-pat-static-routing-beginner.pkt) |
| [Campus network with VLANs, HSRP, EtherChannel and DHCP](campus-vlans-hsrp-etherchannel-dhcp/) | Campus design | [`campus-vlans-hsrp-etherchannel-dhcp.pkt`](campus-vlans-hsrp-etherchannel-dhcp/campus-vlans-hsrp-etherchannel-dhcp.pkt) |
| [DHCP on a router for VLANs and a remote LAN with ip helper-address](dhcp-server-router-packet-tracer/) | DHCP | [`dhcp-server-router-packet-tracer.pkt`](dhcp-server-router-packet-tracer/dhcp-server-router-packet-tracer.pkt) |
| [SSH on a router and a switch](ssh-router-switch-configuration/) | Device security | [`ssh-router-switch-configuration.pkt`](ssh-router-switch-configuration/ssh-router-switch-configuration.pkt) |
| [ASA 5506-X firewall: inside, outside, PAT and inspection](asa-5506-firewall-inside-outside-nat/) | Firewalls and VPN | [`asa-5506-firewall-inside-outside-nat.pkt`](asa-5506-firewall-inside-outside-nat/asa-5506-firewall-inside-outside-nat.pkt) |
| [IPv6 basics: SLAAC and IPv6 static routes](ipv6-slaac-static-routing-packet-tracer/) | IPv6 | [`ipv6-slaac-static-routing-packet-tracer.pkt`](ipv6-slaac-static-routing-packet-tracer/ipv6-slaac-static-routing-packet-tracer.pkt) |
| [IPv6 dual stack with OSPFv3, SLAAC and stateless DHCPv6](ipv6-dual-stack-ospfv3-dhcpv6/) | IPv6 | [`ipv6-dual-stack-ospfv3-dhcpv6.pkt`](ipv6-dual-stack-ospfv3-dhcpv6/ipv6-dual-stack-ospfv3-dhcpv6.pkt) |
| [IoT smart home with a home gateway and IoT server](iot-smart-home-packet-tracer/) | IoT | [`iot-smart-home-packet-tracer.pkt`](iot-smart-home-packet-tracer/iot-smart-home-packet-tracer.pkt) |
| [Bank network: head office and three branches](bank-network-head-office-branches/) | Network design projects | [`bank-network-head-office-branches.pkt`](bank-network-head-office-branches/bank-network-head-office-branches.pkt) |
| [Three-site enterprise network with OSPF, NAT, ACLs and SSH](three-site-ospf-nat-acl-ssh/) | Routing and security | [`three-site-ospf-nat-acl-ssh.pkt`](three-site-ospf-nat-acl-ssh/three-site-ospf-nat-acl-ssh.pkt) |
| [Email, web and DNS servers](email-web-dns-server-packet-tracer/) | Servers and services | [`email-web-dns-server-packet-tracer.pkt`](email-web-dns-server-packet-tracer/email-web-dns-server-packet-tracer.pkt) |
| [Server services lab: DHCP, DNS, web, FTP and email](server-dhcp-dns-web-ftp-email/) | Servers and services | [`server-dhcp-dns-web-ftp-email.pkt`](server-dhcp-dns-web-ftp-email/server-dhcp-dns-web-ftp-email.pkt) |
| [Router-on-a-stick inter-VLAN routing](router-on-a-stick-inter-vlan-routing/) | VLANs and inter-VLAN routing | [`router-on-a-stick-inter-vlan-routing.pkt`](router-on-a-stick-inter-vlan-routing/router-on-a-stick-inter-vlan-routing.pkt) |
| [IP phones and a voice VLAN on exact models: 2811, 3650, 3560, hub and AP](ip-phones-voice-vlan-cme-exact-models/) | Voice and exact topologies | [`ip-phones-voice-vlan-cme-exact-models.pkt`](ip-phones-voice-vlan-cme-exact-models/ip-phones-voice-vlan-cme-exact-models.pkt) |
| [Serial WAN with PPP CHAP, HDLC, OSPF, EIGRP, RIPv2 and eBGP](serial-wan-ppp-chap-bgp-multi-protocol/) | WAN and routing protocols | [`serial-wan-ppp-chap-bgp-multi-protocol.pkt`](serial-wan-ppp-chap-bgp-multi-protocol/serial-wan-ppp-chap-bgp-multi-protocol.pkt) |
| [Small office wireless network with WPA2, DHCP, DNS and a web server](small-office-wireless-wpa2-dhcp-dns-web/) | Wireless | [`small-office-wireless-wpa2-dhcp-dns-web.pkt`](small-office-wireless-wpa2-dhcp-dns-web/small-office-wireless-wpa2-dhcp-dns-web.pkt) |
| [Wireless LAN controller with lightweight APs and WPA2-Enterprise](wireless-lan-controller-lightweight-ap-radius/) | Wireless | [`wireless-lan-controller-lightweight-ap-radius.pkt`](wireless-lan-controller-lightweight-ap-radius/wireless-lan-controller-lightweight-ap-radius.pkt) |

## How these files are made

Each lab is built by [NetPilot](https://netpilot.io) from one plain-English prompt, then opened in real Cisco Packet Tracer, where the checks on its page are run (pings, web pages, logins). A file is added here only after it passes. Each lab's page says which Packet Tracer version it was checked in and when.

## Get a Packet Tracer file for your own lab

Describe the network you need (devices, models, VLANs, addresses, protocols) and get a `.pkt` back:

- **NetPilot app:** [app.netpilot.io](https://app.netpilot.io/sign-in), then download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) and ask for a Packet Tracer file.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot) and ask for a Packet Tracer file.

Using Packet Tracer 8.2? Say so in the prompt and you get a file that opens there.

Questions or a lab you want added: [open an issue](https://github.com/netpilot-labs/packet-tracer-labs/issues).

By the NetPilot team. Lab files under the [BSD 3-Clause license](LICENSE).
