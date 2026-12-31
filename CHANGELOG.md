# Change log

Newest first. Each entry names the labs added or changed and the Packet Tracer version they were checked in.

## 2026-12-31: course pages lead with the labs and quizzes

All 55 labs are live. No lab file changed.

- The course page and the lesson pages start with what is ready, the lab and the quiz, and list a video once it is out.
- Every lab page links its prompt beside the files, in English, Spanish and Portuguese.

## 2026-12-27: a VLAN troubleshooting practice lab, and a router VPN with NAT

All 55 labs are live, and there are two more labs beyond the CCNA.

- VLAN troubleshooting practice with three planted faults: one router, two switches, two VLANs and six PCs, with the answers folded at the bottom of the page. The symptoms and the three fixes were checked in Packet Tracer 9.0.1.
- Site-to-site IPsec VPN between two routers, with NAT: two offices ping each other through the tunnel, and their PCs open a web server on the internet with PAT on the same routers. Checked in Packet Tracer 9.0.1.

## 2026-12-27: star, bus, ring and mesh topologies compared

All 55 labs are live, and there is one more lab beyond the CCNA.

- Star, bus, ring and mesh topologies compared: four separate networks in one file, four PCs in each. Every PC pings the others in its network, and the ring and the mesh keep working after a switch-to-switch cable is deleted. Checked in Packet Tracer 9.0.1.

## 2026-12-20: start files with every router port shut

All 55 labs are live. Solutions and broken files did not change.

- Labs 01, 04, 05, 07, 09, 12, 14, 17, 18, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 33, 34, 35, 36, 39, 40, 41, 42, 44, 46, 47, 49, 50, 51, 52, 54 and 56: new start files. Every router port now starts administratively down, as on a real router with no config, so `no shutdown` is the step that brings it up. Before, a router port came up as soon as the file opened.
- Labs 01 and 51, whose tasks set the hostname: the start file has no hostnames, so R1 opens at `Router>`. Every other start file keeps its device names, and its page now says "placed, named and cabled, nothing else configured".

## 2026-12-20: labs 05, 29, 34, 35, 42 and 49 laid out to fit one window

All 55 labs are live. No config changed, so no check or fault was run again.

- Labs 05, 29, 34, 35, 42 and 49: the devices are placed again so every device and its name fit a Packet Tracer window 1360 points wide at the default zoom. Some devices used to sit off the right edge until you scrolled. Where a switch has a PC or server cabled straight beside it, they now sit side by side on one row. Same places in the start, solution and broken files, each cable still clear of every name, and lab 35's shaded areas are dropped, as in the other relaid labs. New files and new topology pictures.

## 2026-12-20: lab 12 laid out again, and the same areas in every lab's three files

All 55 labs are live. No config changed, so no check or fault was run again.

- Lab 12, router-on-a-stick: the devices are placed again so all eight fit one window, with each department's PCs side by side under SW1. The IT PCs used to sit outside the lab area, the last one off the screen. New files and a new topology picture.
- Labs 01, 02, 04, 07, 09, 11, 13, 14, 18, 23, 25, 26, 30, 31, 33, 35, 36, 39, 43 and 44: the start and broken files now have the same shaded areas and area names as the solution. In labs 07, 30 and 33 a few devices used to sit outside their area.

## 2026-12-18: v1.2, 16 labs laid out again

All 55 labs are live. The configs did not change, so no check or fault was run again.

- Labs 05, 15, 19, 20, 21, 27, 28, 29, 34, 37, 42, 48, 49, 50, 51 and 56: the devices are placed again so each cable keeps clear of the model and name under every device, with new files and a new topology picture. All 16 were opened in Packet Tracer 9.0.1, and no wired cable touches a label.

## 2026-12-18: v1.1, labs 50 and 51, and 14 labs laid out again

All 55 labs are live, each with a start file, the solution and a broken file, checked in Packet Tracer 9.0.1.

- Lab 50, controller-based networking with the Packet Tracer Network Controller: two saved Python scripts on PC-ADMIN add the device login, start a CDP discovery and list R1, SW1 and SW2 as Managed. The broken file has the controller on the wrong address and SW2's management interface shut.
- Lab 51, REST API calls and JSON from a PC to the controller: four saved Python scripts get a ticket, start a discovery, list the devices and read one value from the JSON. The broken file has three one-word faults in the scripts.
- Labs 05, 15, 19, 20, 21, 27, 28, 29, 34, 37, 42, 48, 49 and 56: the devices are placed again so the cables run clear of the names, with new files and a new topology picture. The configs did not change. Lab 29 now fits one window.

## 2026-12-16: lab 19, the step that gives LAP2 its new address

No `.pkt` file changed.

- Lab 19 (a wireless LAN controller with lightweight APs), fault 3: after the trunk fix, restart the port with `shutdown` and `no shutdown`. LAP2 then took a 10.0.10.x address and joined WLC1 in Packet Tracer 9.0.1.

## 2026-12-16: v1.0, the whole set in one zip

53 of 55 labs are live, each with a start file, the solution and a broken file. No `.pkt` file changed.

- The front page now links one zip with every lab. The link always gives the newest release.
- The zip also holds the four labs beyond the CCNA.
- Labs 50 and 51 (the network controller and its REST API) are still to come.

## 2026-12-16: the labs beyond the CCNA, both exam versions named

No `.pkt` file changed.

- Serial WAN, ASA 5506 inside and outside, and IoT smart home: each page now lists its topics for exam v2.0 and for v1.1.
- Labs 50 and 51 (the network controller and its REST API) are still to come. They are not built yet.

## 2026-12-16: the wireless controller labs, with a sign-in

Checked in Packet Tracer 9.0.1, with screenshots from the check. The controller's page was checked up to its login button.

- Added: 48 A WLAN with WPA2-PSK in the controller's web page.
- Lab 19 Wireless LAN controller: all three files are rebuilt. The controller in the solution and broken files now has an admin account, named on the page, so you can fix faults 1 and 2 there. If you downloaded lab 19 before, get its files again.
- Lab 19, fault 3: the page now gives every command of the fix. In the check, LAP2 still had its old address three and a half minutes after it.

## 2026-12-16: lab 54, a new solution file

Checked in Packet Tracer 9.0.1, with new screenshots from the check.

- Lab 54 Configuration backup with SCP: the solution file is rebuilt. R2 now shows `ip scp server enable` in its running config as soon as the file opens, so check 2 no longer has you type it first. The copy was checked up to the password prompt.
- The start and broken files did not change.

## 2026-12-16: a site-to-site IPsec VPN

Checked in Packet Tracer 9.0.1. It has a start file, the solution and a broken file, with screenshots from the check.

- Added: 47 A site-to-site IPsec VPN between two routers.
- The tunnel starts with the first traffic. In the check, the first six pings from PC1 were lost before PC2 replied.

## 2026-12-16: passwords, access lists, RADIUS and the bank project

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 40 Local passwords and enable secret, 41 Standard ACLs, 42 Extended ACLs, 46 AAA logins checked by a RADIUS server.
- Rebuilt from the first set: 49 Project: a bank head office and two branches.
- Labs 40 and 46: the logins were checked up to the password prompt. Logging in is one of your tasks.
- Lab 19: a new hint. The controller in its solution and broken files asks for a sign-in that the files do not hold. No file changed.
- Lab 48 (a WLAN with WPA2-PSK) follows when its files hold that sign-in. Lab 47 (IPsec VPN) is rebuilt and waits for its check.

## 2026-12-16: DNS records, the last CCNA v2.0 topic lab

Checked in Packet Tracer 9.0.1. It has a start file, the solution and a broken file, with screenshots from the check.

- Added: 55 DNS records: A, AAAA and CNAME, and the faults they cause.
- Labs 52 to 56, written for the v2.0 topics, are now all live.

## 2026-12-16: DHCP relay and QoS

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 34 DHCP relay with ip helper-address, 37 QoS classification and marking.
- Labs 35 and 39: new topology pictures that show every device whole. No file changed.
- Labs 30 to 39 are now all live.

## 2026-12-16: OSPFv3 and SCP, two more CCNA v2.0 topics

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 52 OSPFv3 in a single area for IPv6, 54 Configuration backup with SCP.
- Lab 54: Packet Tracer leaves `ip scp server enable` out of R2's running config when the solution file opens, so check 2 has you type it first. The copy was checked up to the password prompt.

## 2026-12-16: EtherChannel with LACP

Checked in Packet Tracer 9.0.1. It has a start file, the solution and a broken file, with screenshots from the check.

- Added: 16 EtherChannel with LACP, layer 2 and layer 3.
- Lab 20, second fault: the page now says what `show etherchannel summary` prints in Packet Tracer, which leaves the faulty port out of the list. No file changed.

## 2026-12-16: IP routing is complete, the last four labs

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 21 The routing table and longest prefix match, 27 OSPF default route and passive interfaces, 28 First hop redundancy with HSRP.
- Rebuilt from the first set: 29 Project: three sites with OSPF, NAT, ACLs and SSH. Its SSH check was run up to the password prompt.
- All nine IP routing labs, 21 to 29, are now live.

## 2026-12-16: two ASA firewalls with a DMZ and a site-to-site VPN

Checked in Packet Tracer 9.0.1. One file, under Beyond the CCNA.

- Added: [ASA 5506-X firewalls with a DMZ, NAT and a site-to-site VPN](asa-firewall-dmz-site-to-site-vpn/), with its tasks and checks in English, Spanish and Portuguese.
- Start the VPN from PC-B2. If PC-A2 pings first, the tunnel stays down in Packet Tracer.

## 2026-12-16: port security and DHCP snooping

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 43 Port security, 44 DHCP snooping against a rogue DHCP server.
- Dropped: 45 Dynamic ARP inspection. Packet Tracer 9.0.1 takes the commands and shows them, but it drops no ARP packet, so there is nothing to see. The set is now 55 labs.
- Labs 40, 41, 42, 46, 48 and 49 follow when they pass another check. Lab 47 (IPsec VPN) is being rebuilt.

## 2026-12-15: network services, eight labs

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 30 Static NAT and a NAT pool, 32 NTP, 36 SNMP and syslog, 38 TFTP and FTP backups.
- Rebuilt from the first set: 31 PAT with static routing, 33 A DHCP server on a router, 35 DNS, web and email servers, 39 Project: a server farm.
- In lab 36 the MIB Browser read is a task, not one of the checks we ran.
- Lab 32: R2 takes about 10 minutes of simulated time to synchronize.
- Labs 34 (DHCP relay) and 37 (QoS) follow when they pass another check with a clearer layout.

## 2026-12-15: two labs for the v2.0 topics

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 53 Root guard and storm control, 56 Client connectivity troubleshooting.
- Lab 53 says where Packet Tracer behaves differently from a real switch: a port blocked by root guard still passes pings.
- In lab 56 the DNS fault was checked on PC1. LAPTOP1 uses the same DHCP pool.
- Labs 52 (OSPFv3) and 54 (SCP) follow when they pass a second check.

## 2026-12-15: switching and network access, four more labs

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 15 Rapid PVST+, root bridge, PortFast and BPDU Guard.
- Rebuilt from the first set: 17 Managing devices: console, Telnet and SSH, 19 Wireless LAN controller with lightweight APs, 20 Project: campus network with HSRP and EtherChannel.
- Labs 17 and 19 were checked up to the login prompts, not past them.
- Lab 16 (EtherChannel) follows when it passes another check.

## 2026-12-15: IP routing, the first five labs

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 22 IPv4 static routes, 23 A floating static route, 25 Single-area OSPF on point-to-point links, 26 DR and BDR election.
- Rebuilt from the first set: 24 IPv6 static routing and SLAAC.
- Labs 21, 27, 28 and 29 follow when they pass a second check.

## 2026-12-15: network infrastructure, labs 5 and 8

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 5 Subnetting with VLSM for three LANs, 8 Wireless basics: SSID, channels and a home router.
- In lab 8 the solution file opens on channel 1. You set channel 6 yourself in the first task.

## 2026-12-15: network infrastructure and foundations, seven labs

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 1 First network and CLI basics, 2 Cables, speed and duplex, 3 The MAC address table, 4 IPv4 addressing, 6 TCP and UDP in simulation mode, 7 IPv6 addressing.
- Rebuilt from the first set: 9 Project: a small office with wireless, DHCP, DNS and a web server.
- Labs 5 and 8 follow when they pass the same check.

## 2026-12-15: organised for CCNA 200-301 v2.0

The new exam starts on 3 February 2027. The last day to take v1.1 is 2 February 2027. Lab numbers and lab files are unchanged.

- The sections now follow the five v2.0 domains, plus Foundations for labs that v2.0 does not name.
- The section 2 folder is now `2-switching-and-network-access`. It was `2-network-access`.
- The front page starts with the eight v2.0 topics that ask you to troubleshoot, and the labs with a broken file for each.
- Every lab page shows its topics in v2.0 and in v1.1. The v1.1 index stays until its last test day.
- Added: a guide to AI prompts for network operations, topics 5.1 and 5.2, in English, Spanish and Portuguese.
- Built and waiting for their check in Packet Tracer: 52 OSPFv3, 53 Root guard and storm control, 54 SCP, 56 Client troubleshooting.

## 2026-12-15: section 2, network access, the first six labs

Checked in Packet Tracer 9.0.1. Each has a start file, the solution and a broken file, with screenshots from the check.

- Added: 10 VLANs with access ports for data and voice, 11 Trunks with 802.1Q and the native VLAN, 13 Inter-VLAN routing on a layer 3 switch, 14 CDP and LLDP.
- Rebuilt from the first set: 12 Router-on-a-stick inter-VLAN routing, 18 IP phones on a voice VLAN.
- Labs 15, 16, 17, 19 and 20 follow when they pass the same check.
