# 49. Project: a bank head office and branches: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/49-proyecto-banco-oficina-central-sucursales/) · [Português](../../pt/49-projeto-banco-matriz-e-agencias/)

![Packet Tracer workspace of the lab: HQ, BR1, BR2, ISP, SW-HQ, SW-BR1, SW-BR2, SRV-BANK, SRV-NET, PC-LOAN, PC-TELLER, PC-BR1, PC-BR2](images/topology.png)

A bank head office and two branches from one /24: VLSM, router-on-a-stick, OSPF over serial links, PAT to the internet, two extended ACLs and port security.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐⭐ · **Time:** about 120 minutes

**CCNA 200-301 v2.0:** 3.3 (Single-area OSPFv2 and OSPFv3), 4.3 (NAT and PAT), 4.6 (IPv4 access control lists).

**v1.1, last test day 2 February 2027:** 1.6 (IPv4 addressing and subnetting), 2.1 (VLANs), 3.4 (Single-area OSPFv2), 4.1 (NAT), 5.6 (Access control lists).

## What you learn

- Split one /24 into five subnets of the right size
- Join VLANs, OSPF, a default route and PAT in one network
- Protect a server VLAN with an ACL and the teller ports with port security

## Download

| File | What it is |
|---|---|
| [`project-bank-head-office-branches-start.pkt`](project-bank-head-office-branches-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`project-bank-head-office-branches-solution.pkt`](project-bank-head-office-branches-solution.pkt) | The finished lab |
| [`project-bank-head-office-branches-broken.pkt`](project-bank-head-office-branches-broken.pkt) | The finished lab with 4 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20bank%20network%20project%20with%20a%20head%20office%20and%20two%20branches.%20Three%20ISR%204331%20routers%20HQ%2C%20BR1%20and%20BR2%2C%20one%202911%20router%20ISP%2C%20three%202960%20switches%20SW-HQ%2C%20SW-BR1%20and%20SW-BR2%2C%20two%20servers%20SRV-BANK%20and%20SRV-NET%2C%20and%20four%20PCs%20PC-TELLER%2C%20PC-LOAN%2C%20PC-BR1%20and%20PC-BR2.%20HQ%20Serial0%2F1%2F0%20to%20BR1%20Serial0%2F1%2F0%20and%20HQ%20Serial0%2F1%2F1%20to%20BR2%20Serial0%2F1%2F0%2C%20each%20router%20with%20a%20NIM-2T.%20HQ%20G0%2F0%2F0%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20SRV-NET%2C%20HQ%20G0%2F0%2F1%20to%20SW-HQ%20G0%2F1%2C%20BR1%20G0%2F0%2F0%20to%20SW-BR1%20G0%2F1%20and%20BR2%20G0%2F0%2F0%20to%20SW-BR2%20G0%2F1.%20PC-TELLER%20on%20SW-HQ%20F0%2F1%2C%20PC-LOAN%20on%20SW-HQ%20F0%2F2%2C%20SRV-BANK%20on%20SW-HQ%20F0%2F3%2C%20PC-BR1%20on%20SW-BR1%20F0%2F1%20and%20PC-BR2%20on%20SW-BR2%20F0%2F1.%20The%20bank%27s%20block%2010.20.0.0%2F24%20is%20split%20with%20VLSM%3A%20VLAN%2010%20TELLERS%2010.20.0.0%2F26%20%28HQ%20.1%2C%20PC-TELLER%20.11%29%2C%20VLAN%2020%20LOANS%2010.20.0.64%2F27%20%28HQ%20.65%2C%20PC-LOAN%20.75%29%2C%20VLAN%2050%20SERVERS%2010.20.0.96%2F28%20%28HQ%20.97%2C%20SRV-BANK%20.100%29%2C%20branch%201%20LAN%2010.20.0.128%2F26%20%28BR1%20.129%2C%20PC-BR1%20.139%29%20and%20branch%202%20LAN%2010.20.0.192%2F26%20%28BR2%20.193%2C%20PC-BR2%20.203%29.%20HQ%20routes%20the%20three%20VLANs%20with%20router-on-a-stick%20on%20G0%2F0%2F1.10%2C%20G0%2F0%2F1.20%20and%20G0%2F0%2F1.50%2C%20and%20SW-HQ%20G0%2F1%20is%20the%20trunk%20for%20VLANs%2010%2C%2020%20and%2050.%20WAN%20links%3A%20HQ%20to%20BR1%2010.20.255.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%20and%20HQ%20to%20BR2%2010.20.255.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29.%20HQ%20G0%2F0%2F0%20is%20203.0.113.2%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.1%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-NET%20is%20198.51.100.10%20with%20a%20web%20page.%20Every%20host%20uses%20its%20router%27s%20address%20as%20the%20gateway%20and%20SRV-BANK%2010.20.0.100%20as%20DNS%20server.%20SRV-BANK%20runs%20DNS%20with%20an%20A%20record%20www.bank.lab%20to%2010.20.0.100%20and%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20bank.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20with%20all%20their%20inside%20networks%20in%20area%200.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20ISP%20has%20no%20route%20to%2010.20.0.0%2F24.%20PAT%20on%20HQ%20G0%2F0%2F0%20for%20access%20list%201%2C%20which%20permits%2010.20.0.0%200.0.0.255%2C%20with%20the%20three%20subinterfaces%20and%20both%20serial%20interfaces%20as%20NAT%20inside.%20Named%20extended%20access%20list%20TELLERS-IN%2C%20inbound%20on%20HQ%20G0%2F0%2F1.10%3A%20deny%20ip%2010.20.0.0%200.0.0.63%2010.20.0.64%200.0.0.31%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20SERVERS-OUT%2C%20outbound%20on%20HQ%20G0%2F0%2F1.50%3A%20permit%20tcp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20www%2C%20then%20permit%20udp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20domain%2C%20then%20deny%20ip%20any%20any.%20SW-HQ%20F0%2F1%20and%20F0%2F2%20have%20port%20security%20with%20maximum%201%2C%20sticky%20learning%20and%20violation%20restrict.%20Leave%20the%20sticky%20addresses%20to%20be%20learned.%20Every%20PC%20opens%20www.bank.lab%20and%20http%3A%2F%2F198.51.100.10.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=49-project-bank-head-office-branches-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| HQ | ISR4331 | Router |
| BR1 | ISR4331 | Router |
| BR2 | ISR4331 | Router |
| ISP | 2911 | Router |
| SW-HQ | 2960-24TT | Switch |
| SW-BR1 | 2960-24TT | Switch |
| SW-BR2 | 2960-24TT | Switch |
| SRV-BANK | Server-PT | Server |
| SRV-NET | Server-PT | Server |
| PC-LOAN | PC-PT | PC |
| PC-TELLER | PC-PT | PC |
| PC-BR1 | PC-PT | PC |
| PC-BR2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the head office: TELLERS VLAN 10 10.20.0.0/26 (HQ .1, PC-TELLER .11), LOANS VLAN 20 10.20.0.64/27 (HQ .65, PC-LOAN .75) and SERVERS VLAN 50 10.20.0.96/28 (HQ .97, SRV-BANK .100). On HQ use G0/0/1.10, .20 and .50. SW-HQ G0/1 is the trunk, F0/1 to F0/3 the access ports.
2. Address the branches: BR1 10.20.0.128/26 (BR1 .129, PC-BR1 .139) and BR2 10.20.0.192/26 (BR2 .193, PC-BR2 .203). Every host uses its router as the gateway and 10.20.0.100 as DNS server.
3. Address the links: HQ S0/1/0 10.20.255.1/30 to BR1 .2, HQ S0/1/1 10.20.255.5/30 to BR2 .6 (HQ is the DCE end: `clock rate 64000` on both), HQ G0/0/0 203.0.113.2/30 to ISP G0/0 .1, and ISP G0/1 198.51.100.1/24 to SRV-NET .10, gateway 198.51.100.1.
4. Run OSPF process 1 area 0 on HQ, BR1 and BR2 for the inside networks. On HQ, `ip route 0.0.0.0 0.0.0.0 203.0.113.1` and `default-information originate`. On SRV-BANK, an A record www.bank.lab to 10.20.0.100 and a web page. On SRV-NET, a web page.
5. On HQ, PAT: `access-list 1 permit 10.20.0.0 0.0.0.255`, `ip nat inside` on the three subinterfaces and both serial interfaces, `ip nat outside` on G0/0/0, and `ip nat inside source list 1 interface g0/0/0 overload`.
6. On HQ, TELLERS-IN inbound on G0/0/1.10 denies ip from 10.20.0.0 0.0.0.63 to 10.20.0.64 0.0.0.31 and permits the rest. SERVERS-OUT outbound on G0/0/1.50 permits tcp www and udp domain from 10.20.0.0 0.0.0.255 to host 10.20.0.100 and denies the rest.
7. On SW-HQ F0/1 and F0/2: `switchport port-security`, maximum 1, sticky and violation restrict.

## Check your work

1. On PC-BR1, Desktop > Web Browser: `http://www.bank.lab`. Then Command Prompt: `ping 10.20.0.100`. The page Welcome to the bank opens. The ping gets Destination host unreachable from 10.20.255.1: SERVERS-OUT permits only web and DNS.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On PC-TELLER, Command Prompt: `ping 10.20.0.75`, then `ping 10.20.0.139`. The ping to PC-LOAN gets Destination host unreachable from 10.20.0.1 (TELLERS-IN). PC-BR1 replies. The first ping can time out.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC-BR2, Web Browser: `http://198.51.100.10`. Right after, on HQ: `show ip nat translations`. SRV-NET's page opens, and a TCP entry maps 10.20.0.203 to 203.0.113.2.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- An ACL on a router-on-a-stick goes on the subinterface, not on G0/0/1.
- The default route reaches the branches only with `default-information originate` on HQ.

<details>
<summary>Hints</summary>

- Subnet the largest networks first: three /26, then the /27, then the /28.
- Every inside path needs `ip nat inside`, the serial links to the branches included.
- A name that does not open while the address does points at DNS, or at an ACL that blocks it.

</details>

<details>
<summary>Full solution configs</summary>

**HQ**

```
hostname HQ
ip access-list extended TELLERS-IN
 deny ip 10.20.0.0 0.0.0.63 10.20.0.64 0.0.0.31
 permit ip any any
ip access-list extended SERVERS-OUT
 permit tcp 10.20.0.0 0.0.0.255 host 10.20.0.100 eq www
 permit udp 10.20.0.0 0.0.0.255 host 10.20.0.100 eq domain
 deny ip any any
access-list 1 permit 10.20.0.0 0.0.0.255
interface GigabitEthernet0/0/0
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
interface GigabitEthernet0/0/1
 no shutdown
interface GigabitEthernet0/0/1.10
 encapsulation dot1Q 10
 ip address 10.20.0.1 255.255.255.192
 ip access-group TELLERS-IN in
 ip nat inside
interface GigabitEthernet0/0/1.20
 encapsulation dot1Q 20
 ip address 10.20.0.65 255.255.255.224
 ip nat inside
interface GigabitEthernet0/0/1.50
 encapsulation dot1Q 50
 ip address 10.20.0.97 255.255.255.240
 ip access-group SERVERS-OUT out
 ip nat inside
interface Serial0/1/0
 ip address 10.20.255.1 255.255.255.252
 clock rate 64000
 ip nat inside
 no shutdown
interface Serial0/1/1
 ip address 10.20.255.5 255.255.255.252
 clock rate 64000
 ip nat inside
 no shutdown
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
router ospf 1
 network 10.20.0.0 0.0.0.63 area 0
 network 10.20.0.64 0.0.0.31 area 0
 network 10.20.0.96 0.0.0.15 area 0
 network 10.20.255.0 0.0.0.3 area 0
 network 10.20.255.4 0.0.0.3 area 0
 default-information originate
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

**BR1**

```
hostname BR1
interface GigabitEthernet0/0/0
 ip address 10.20.0.129 255.255.255.192
 no shutdown
interface Serial0/1/0
 ip address 10.20.255.2 255.255.255.252
 no shutdown
router ospf 1
 network 10.20.0.128 0.0.0.63 area 0
 network 10.20.255.0 0.0.0.3 area 0
```

**BR2**

```
hostname BR2
interface GigabitEthernet0/0/0
 ip address 10.20.0.193 255.255.255.192
 no shutdown
interface Serial0/1/0
 ip address 10.20.255.6 255.255.255.252
 no shutdown
router ospf 1
 network 10.20.0.192 0.0.0.63 area 0
 network 10.20.255.4 0.0.0.3 area 0
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
```

**SW-HQ**

```
hostname SW-HQ
vlan 10
 name TELLERS
vlan 20
 name LOANS
vlan 50
 name SERVERS
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 50
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,50
```

**SW-BR1**

```
hostname SW-BR1
interface FastEthernet0/1
 switchport mode access
interface GigabitEthernet0/1
 switchport mode access
```

**SW-BR2**

```
hostname SW-BR2
interface FastEthernet0/1
 switchport mode access
interface GigabitEthernet0/1
 switchport mode access
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC-BR2 reaches nothing past BR2. `show ip ospf neighbor` on HQ lists only BR1. **Fix:** On BR2, under `router ospf 1`, `no network 10.20.255.4 0.0.0.3 area 1` and `network 10.20.255.4 0.0.0.3 area 0`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC-BR1 cannot open http://198.51.100.10, while PC-TELLER can. `show access-lists` on HQ has the wildcard 0.0.0.127 in list 1. **Fix:** On HQ, `no access-list 1` and `access-list 1 permit 10.20.0.0 0.0.0.255`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

3. **Symptom:** On PC-TELLER www.bank.lab leaves the browser blank, but `http://10.20.0.100` opens. `show access-lists` on HQ has bootps in SERVERS-OUT. **Fix:** On HQ, under `ip access-list extended SERVERS-OUT`, `no 20` and `20 permit udp 10.20.0.0 0.0.0.255 host 10.20.0.100 eq domain`.

   ![Symptom 3](images/fault-3.png)

   ![Symptom 3](images/fault-3b.png)

4. **Symptom:** PC-TELLER pings PC-LOAN at 10.20.0.75. `show ip interface g0/0/1.10` on HQ lists TELLERS-IN as the outgoing list. **Fix:** On HQ G0/0/1.10, `no ip access-group TELLERS-IN out` and `ip access-group TELLERS-IN in`.

   ![Symptom 4](images/fault-4.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/) · [All CCNA labs](../../README.md) · [Next →](../../5-ai-and-network-operations/36-snmp-and-syslog/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20bank%20network%20project%20with%20a%20head%20office%20and%20two%20branches.%20Three%20ISR%204331%20routers%20HQ%2C%20BR1%20and%20BR2%2C%20one%202911%20router%20ISP%2C%20three%202960%20switches%20SW-HQ%2C%20SW-BR1%20and%20SW-BR2%2C%20two%20servers%20SRV-BANK%20and%20SRV-NET%2C%20and%20four%20PCs%20PC-TELLER%2C%20PC-LOAN%2C%20PC-BR1%20and%20PC-BR2.%20HQ%20Serial0%2F1%2F0%20to%20BR1%20Serial0%2F1%2F0%20and%20HQ%20Serial0%2F1%2F1%20to%20BR2%20Serial0%2F1%2F0%2C%20each%20router%20with%20a%20NIM-2T.%20HQ%20G0%2F0%2F0%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20SRV-NET%2C%20HQ%20G0%2F0%2F1%20to%20SW-HQ%20G0%2F1%2C%20BR1%20G0%2F0%2F0%20to%20SW-BR1%20G0%2F1%20and%20BR2%20G0%2F0%2F0%20to%20SW-BR2%20G0%2F1.%20PC-TELLER%20on%20SW-HQ%20F0%2F1%2C%20PC-LOAN%20on%20SW-HQ%20F0%2F2%2C%20SRV-BANK%20on%20SW-HQ%20F0%2F3%2C%20PC-BR1%20on%20SW-BR1%20F0%2F1%20and%20PC-BR2%20on%20SW-BR2%20F0%2F1.%20The%20bank%27s%20block%2010.20.0.0%2F24%20is%20split%20with%20VLSM%3A%20VLAN%2010%20TELLERS%2010.20.0.0%2F26%20%28HQ%20.1%2C%20PC-TELLER%20.11%29%2C%20VLAN%2020%20LOANS%2010.20.0.64%2F27%20%28HQ%20.65%2C%20PC-LOAN%20.75%29%2C%20VLAN%2050%20SERVERS%2010.20.0.96%2F28%20%28HQ%20.97%2C%20SRV-BANK%20.100%29%2C%20branch%201%20LAN%2010.20.0.128%2F26%20%28BR1%20.129%2C%20PC-BR1%20.139%29%20and%20branch%202%20LAN%2010.20.0.192%2F26%20%28BR2%20.193%2C%20PC-BR2%20.203%29.%20HQ%20routes%20the%20three%20VLANs%20with%20router-on-a-stick%20on%20G0%2F0%2F1.10%2C%20G0%2F0%2F1.20%20and%20G0%2F0%2F1.50%2C%20and%20SW-HQ%20G0%2F1%20is%20the%20trunk%20for%20VLANs%2010%2C%2020%20and%2050.%20WAN%20links%3A%20HQ%20to%20BR1%2010.20.255.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%20and%20HQ%20to%20BR2%2010.20.255.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29.%20HQ%20G0%2F0%2F0%20is%20203.0.113.2%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.1%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-NET%20is%20198.51.100.10%20with%20a%20web%20page.%20Every%20host%20uses%20its%20router%27s%20address%20as%20the%20gateway%20and%20SRV-BANK%2010.20.0.100%20as%20DNS%20server.%20SRV-BANK%20runs%20DNS%20with%20an%20A%20record%20www.bank.lab%20to%2010.20.0.100%20and%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20bank.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20with%20all%20their%20inside%20networks%20in%20area%200.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20ISP%20has%20no%20route%20to%2010.20.0.0%2F24.%20PAT%20on%20HQ%20G0%2F0%2F0%20for%20access%20list%201%2C%20which%20permits%2010.20.0.0%200.0.0.255%2C%20with%20the%20three%20subinterfaces%20and%20both%20serial%20interfaces%20as%20NAT%20inside.%20Named%20extended%20access%20list%20TELLERS-IN%2C%20inbound%20on%20HQ%20G0%2F0%2F1.10%3A%20deny%20ip%2010.20.0.0%200.0.0.63%2010.20.0.64%200.0.0.31%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20SERVERS-OUT%2C%20outbound%20on%20HQ%20G0%2F0%2F1.50%3A%20permit%20tcp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20www%2C%20then%20permit%20udp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20domain%2C%20then%20deny%20ip%20any%20any.%20SW-HQ%20F0%2F1%20and%20F0%2F2%20have%20port%20security%20with%20maximum%201%2C%20sticky%20learning%20and%20violation%20restrict.%20Leave%20the%20sticky%20addresses%20to%20be%20learned.%20Every%20PC%20opens%20www.bank.lab%20and%20http%3A%2F%2F198.51.100.10.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=49-project-bank-head-office-branches-bottom).
