# 29. Project: three sites with OSPF, NAT, ACLs and SSH: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/29-proyecto-tres-sedes-ospf-nat-acl-ssh/) · [Português](../../pt/29-projeto-tres-sites-ospf-nat-acl-ssh/)

![Packet Tracer workspace of the lab: ISP, HQ, BR1, BR2, SW-HQ, SW-BR1, SW-BR2, SRV-HQ, PC-HQ1, PC-HQ2, PC-BR1A, PC-BR1B, PC-BR2A, PC-BR2B](images/topology.png)

Three ISR 4331 sites in an OSPF triangle with a VLSM plan, PAT to an ISP over a serial link, a standard and an extended ACL, and SSH-only management with syslog and NTP.

**Section:** 3. IP Routing · **Level:** ⭐⭐⭐ · **Time:** about 90 minutes

**CCNA 200-301 v2.0:** 3.3 (Single-area OSPFv2 and OSPFv3), 4.1 (Local usernames and AAA (TACACS+ and RADIUS)), 4.3 (NAT and PAT), 4.6 (IPv4 access control lists).

**v1.1, last test day 2 February 2027:** 1.6 (IPv4 addressing and subnetting), 3.4 (Single-area OSPFv2), 4.1 (NAT), 4.2 (NTP), 4.8 (SSH remote access), 5.6 (Access control lists).

## What you learn

- Join the section's routing skills in one network: VLSM, OSPF and a default route
- Translate three LANs to one public address with PAT
- Lock management down with SSH, a VTY access list, syslog and NTP

## Download

| File | What it is |
|---|---|
| [`project-three-site-ospf-nat-acl-ssh-start.pkt`](project-three-site-ospf-nat-acl-ssh-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`project-three-site-ospf-nat-acl-ssh-solution.pkt`](project-three-site-ospf-nat-acl-ssh-solution.pkt) | The finished lab |
| [`project-three-site-ospf-nat-acl-ssh-broken.pkt`](project-three-site-ospf-nat-acl-ssh-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20three-site%20enterprise%20network%20project.%20Four%20ISR%204331%20routers%20HQ%2C%20BR1%2C%20BR2%20and%20ISP.%20HQ%20G0%2F0%2F0%20to%20BR1%20G0%2F0%2F0%20on%20172.16.2.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%2C%20HQ%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F0%20on%20172.16.2.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29%20and%20BR1%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F1%20on%20172.16.2.8%2F30%20%28BR1%20.9%2C%20BR2%20.10%29.%20HQ%20Serial0%2F1%2F0%20to%20ISP%20Serial0%2F1%2F0%2C%20each%20on%20a%20NIM-2T%2C%20on%20203.0.113.0%2F30%20%28HQ%20.2%2C%20ISP%20.1%29.%20Each%20site%20router%27s%20G0%2F0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW-HQ%2C%20SW-BR1%2C%20SW-BR2%29.%20HQ%20LAN%20172.16.0.0%2F24%20with%20HQ%20at%20.1%2C%20PC-HQ1%20at%20.11%20on%20SW-HQ%20F0%2F1%2C%20PC-HQ2%20at%20.12%20on%20F0%2F2%20and%20server%20SRV-HQ%20at%20.10%20on%20F0%2F3.%20BR1%20LAN%20172.16.1.0%2F25%20with%20BR1%20at%20.1%2C%20PC-BR1A%20at%20.11%20and%20PC-BR1B%20at%20.12%20on%20SW-BR1%20F0%2F1%20and%20F0%2F2.%20BR2%20LAN%20172.16.1.128%2F26%20with%20BR2%20at%20.129%2C%20PC-BR2A%20at%20.139%20and%20PC-BR2B%20at%20.140%20on%20SW-BR2%20F0%2F1%20and%20F0%2F2.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20area%200%20on%20their%20links%20and%20LANs%20with%20network%20statements%2C%20the%20LAN%20interface%20G0%2F0%2F2%20passive%20on%20each.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20PAT%20on%20HQ%27s%20serial%20interface%20for%20all%20three%20LANs%20with%20standard%20access%20list%201.%20Standard%20access%20list%2099%20on%20the%20VTY%20lines%20of%20HQ%2C%20BR1%20and%20BR2%20lets%20only%20the%20HQ%20LAN%20in.%20Extended%20access%20list%20100%20on%20BR2%20blocks%20telnet%20from%20BR1%27s%20LAN%20to%20BR2%27s%20LAN%20and%20permits%20everything%20else.%20On%20HQ%2C%20BR1%20and%20BR2%3A%20SSH%20version%202%20only%20with%20the%20local%20user%20admin%20and%20secret%20NetPilot123%2C%20enable%20secret%20Cisco123%2C%20domain%20lab.local%2C%20RSA%20keys%20generated%2C%20the%20login%20banner%20Authorized%20access%20only%2C%20and%20syslog%20and%20NTP%20to%20SRV-HQ%2C%20which%20runs%20the%20syslog%20and%20NTP%20services.%20Every%20PC%20must%20ping%20every%20other%20PC%20and%20203.0.113.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=29-project-three-site-ospf-nat-acl-ssh-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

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

## Tasks

Open the start file and:

1. Address the plan: HQ LAN 172.16.0.0/24 (HQ .1, SRV-HQ .10, PC-HQ1 .11, PC-HQ2 .12), BR1 LAN 172.16.1.0/25 (BR1 .1, PC-BR1A .11, PC-BR1B .12), BR2 LAN 172.16.1.128/26 (BR2 .129, PC-BR2A .139, PC-BR2B .140), each host's gateway its router's LAN address.
2. Address the links: HQ-BR1 172.16.2.0/30 (.1, .2), HQ-BR2 172.16.2.4/30 (.5, .6), BR1-BR2 172.16.2.8/30 (.9, .10), and HQ S0/1/0 203.0.113.2/30 to ISP S0/1/0 .1.
3. Run OSPF process 1 area 0 on HQ, BR1 and BR2. Make G0/0/2 passive on all three. On HQ, `ip route 0.0.0.0 0.0.0.0 203.0.113.1` and `default-information originate`.
4. On HQ, PAT: access list 1 for 172.16.0.0/24, 172.16.1.0/25 and 172.16.1.128/26, `ip nat inside` on G0/0/0, G0/0/1 and G0/0/2, `ip nat outside` on S0/1/0, and `ip nat inside source list 1 interface s0/1/0 overload`.
5. On HQ, BR1 and BR2: SSH version 2 with user admin, secret NetPilot123, enable secret Cisco123, domain lab.local, RSA keys, a login banner, access list 99 on the VTY lines that permits only 172.16.0.0/24, and `logging host` and `ntp server` 172.16.0.10. On BR2, extended access list 100 that denies telnet from 172.16.1.0/25 to 172.16.1.128/26 and permits everything else. Turn on SRV-HQ's syslog and NTP services.

## Check your work

1. On PC-BR1A, Desktop > Command Prompt: `ping 172.16.1.139`, `ping 172.16.0.11` and `ping 203.0.113.1`. Replies from PC-BR2A, PC-HQ1 and the ISP.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On HQ: `show ip nat translations` right after that ping. An ICMP entry from 172.16.1.11 translated to 203.0.113.2.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC-HQ1: `ssh -l admin 172.16.1.1`. On PC-BR1A: `ssh -l admin 172.16.0.1`. BR1 answers PC-HQ1 and asks for the password (NetPilot123). HQ refuses PC-BR1A with `% Connection refused by remote host`: that is the VTY access list.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- The OSPF wildcard is the inverse of the mask: a /26 is 0.0.0.63, a /25 is 0.0.0.127.
- An extended ACL needs a `permit ip any any` at the end, or its hidden deny drops everything else.

<details>
<summary>Hints</summary>

- Plan the largest LAN first when you split 172.16.0.0 with VLSM.
- Every inside interface needs `ip nat inside`, including the links to the branches.
- A standard ACL on the VTY lines goes on with `access-class`, not `ip access-group`.

</details>

<details>
<summary>Full solution configs</summary>

**ISP**

```
hostname ISP
interface Serial0/1/0
 ip address 203.0.113.1 255.255.255.252
 clock rate 64000
 no shutdown
```

**HQ**

```
hostname HQ
enable secret Cisco123
ip domain-name lab.local
username admin secret NetPilot123
ip ssh version 2
banner login ^Authorized access only^
logging host 172.16.0.10
ntp server 172.16.0.10
access-list 1 permit 172.16.0.0 0.0.0.255
access-list 1 permit 172.16.1.0 0.0.0.127
access-list 1 permit 172.16.1.128 0.0.0.63
access-list 99 permit 172.16.0.0 0.0.0.255
interface GigabitEthernet0/0/0
 ip address 172.16.2.1 255.255.255.252
 ip nat inside
 no shutdown
interface GigabitEthernet0/0/1
 ip address 172.16.2.5 255.255.255.252
 ip nat inside
 no shutdown
interface GigabitEthernet0/0/2
 ip address 172.16.0.1 255.255.255.0
 ip nat inside
 no shutdown
interface Serial0/1/0
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
ip nat inside source list 1 interface Serial0/1/0 overload
router ospf 1
 passive-interface GigabitEthernet0/0/2
 network 172.16.2.0 0.0.0.3 area 0
 network 172.16.2.4 0.0.0.3 area 0
 network 172.16.0.0 0.0.0.255 area 0
 default-information originate
ip route 0.0.0.0 0.0.0.0 203.0.113.1
line vty 0 4
 access-class 99 in
 login local
 transport input ssh
```

**BR1**

```
hostname BR1
enable secret Cisco123
ip domain-name lab.local
username admin secret NetPilot123
ip ssh version 2
banner login ^Authorized access only^
logging host 172.16.0.10
ntp server 172.16.0.10
access-list 99 permit 172.16.0.0 0.0.0.255
interface GigabitEthernet0/0/0
 ip address 172.16.2.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 172.16.2.9 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/2
 ip address 172.16.1.1 255.255.255.128
 no shutdown
router ospf 1
 passive-interface GigabitEthernet0/0/2
 network 172.16.2.0 0.0.0.3 area 0
 network 172.16.2.8 0.0.0.3 area 0
 network 172.16.1.0 0.0.0.127 area 0
line vty 0 4
 access-class 99 in
 login local
 transport input ssh
```

**BR2**

```
hostname BR2
enable secret Cisco123
ip domain-name lab.local
username admin secret NetPilot123
ip ssh version 2
banner login ^Authorized access only^
logging host 172.16.0.10
ntp server 172.16.0.10
access-list 99 permit 172.16.0.0 0.0.0.255
access-list 100 deny tcp 172.16.1.0 0.0.0.127 172.16.1.128 0.0.0.63 eq 23
access-list 100 permit ip any any
interface GigabitEthernet0/0/0
 ip address 172.16.2.6 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 172.16.2.10 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/2
 ip address 172.16.1.129 255.255.255.192
 ip access-group 100 out
 no shutdown
router ospf 1
 passive-interface GigabitEthernet0/0/2
 network 172.16.2.4 0.0.0.3 area 0
 network 172.16.2.8 0.0.0.3 area 0
 network 172.16.1.128 0.0.0.63 area 0
line vty 0 4
 access-class 99 in
 login local
 transport input ssh
```

**SW-HQ**

```
hostname SW-HQ
```

**SW-BR1**

```
hostname SW-BR1
```

**SW-BR2**

```
hostname SW-BR2
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** No PC reaches BR2's LAN from another site. On HQ, `show ip route` has no route to 172.16.1.128/26. **Fix:** On BR2, under `router ospf 1`, replace `network 172.16.1.0 0.0.0.63 area 0` with `network 172.16.1.128 0.0.0.63 area 0`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC-BR1A and PC-BR1B cannot ping 203.0.113.1, while PC-HQ1 can. Right after both pings, `show ip nat translations` on HQ has an entry for PC-HQ1 and none for 172.16.1.11. **Fix:** On HQ, add `access-list 1 permit 172.16.1.0 0.0.0.127`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

3. **Symptom:** `ssh -l admin 172.16.1.1` from PC-HQ1 is refused, while SSH from PC-HQ1 to HQ asks for the password. **Fix:** On BR1, `show access-lists` shows list 99 permitting 172.16.1.0. Replace it with `access-list 99 permit 172.16.0.0 0.0.0.255`.

   ![Symptom 3](images/fault-3.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/28-hsrp-first-hop-redundancy/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20three-site%20enterprise%20network%20project.%20Four%20ISR%204331%20routers%20HQ%2C%20BR1%2C%20BR2%20and%20ISP.%20HQ%20G0%2F0%2F0%20to%20BR1%20G0%2F0%2F0%20on%20172.16.2.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%2C%20HQ%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F0%20on%20172.16.2.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29%20and%20BR1%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F1%20on%20172.16.2.8%2F30%20%28BR1%20.9%2C%20BR2%20.10%29.%20HQ%20Serial0%2F1%2F0%20to%20ISP%20Serial0%2F1%2F0%2C%20each%20on%20a%20NIM-2T%2C%20on%20203.0.113.0%2F30%20%28HQ%20.2%2C%20ISP%20.1%29.%20Each%20site%20router%27s%20G0%2F0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW-HQ%2C%20SW-BR1%2C%20SW-BR2%29.%20HQ%20LAN%20172.16.0.0%2F24%20with%20HQ%20at%20.1%2C%20PC-HQ1%20at%20.11%20on%20SW-HQ%20F0%2F1%2C%20PC-HQ2%20at%20.12%20on%20F0%2F2%20and%20server%20SRV-HQ%20at%20.10%20on%20F0%2F3.%20BR1%20LAN%20172.16.1.0%2F25%20with%20BR1%20at%20.1%2C%20PC-BR1A%20at%20.11%20and%20PC-BR1B%20at%20.12%20on%20SW-BR1%20F0%2F1%20and%20F0%2F2.%20BR2%20LAN%20172.16.1.128%2F26%20with%20BR2%20at%20.129%2C%20PC-BR2A%20at%20.139%20and%20PC-BR2B%20at%20.140%20on%20SW-BR2%20F0%2F1%20and%20F0%2F2.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20area%200%20on%20their%20links%20and%20LANs%20with%20network%20statements%2C%20the%20LAN%20interface%20G0%2F0%2F2%20passive%20on%20each.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20PAT%20on%20HQ%27s%20serial%20interface%20for%20all%20three%20LANs%20with%20standard%20access%20list%201.%20Standard%20access%20list%2099%20on%20the%20VTY%20lines%20of%20HQ%2C%20BR1%20and%20BR2%20lets%20only%20the%20HQ%20LAN%20in.%20Extended%20access%20list%20100%20on%20BR2%20blocks%20telnet%20from%20BR1%27s%20LAN%20to%20BR2%27s%20LAN%20and%20permits%20everything%20else.%20On%20HQ%2C%20BR1%20and%20BR2%3A%20SSH%20version%202%20only%20with%20the%20local%20user%20admin%20and%20secret%20NetPilot123%2C%20enable%20secret%20Cisco123%2C%20domain%20lab.local%2C%20RSA%20keys%20generated%2C%20the%20login%20banner%20Authorized%20access%20only%2C%20and%20syslog%20and%20NTP%20to%20SRV-HQ%2C%20which%20runs%20the%20syslog%20and%20NTP%20services.%20Every%20PC%20must%20ping%20every%20other%20PC%20and%20203.0.113.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=29-project-three-site-ospf-nat-acl-ssh-bottom).
