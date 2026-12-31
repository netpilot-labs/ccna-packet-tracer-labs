# 42. Extended ACLs: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/42-acl-extendida/) · [Português](../../pt/42-acl-estendida/)

![Packet Tracer workspace of the lab: R1, SW1, SW2, SW3, SRV-FTP, SRV-WEB, PC1, PC2](images/topology.png)

Two named extended ACLs on one router: staff lose only FTP to one server, guests keep only the web page.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 4.6 (IPv4 access control lists).

**v1.1, last test day 2 February 2027:** 5.6 (Access control lists).

## What you learn

- Filter by protocol, source, destination and port
- Place an extended ACL close to the source, inbound
- Order permit and deny lines so the exception comes first

## Download

| File | What it is |
|---|---|
| [`extended-acl-start.pkt`](extended-acl-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`extended-acl-solution.pkt`](extended-acl-solution.pkt) | The finished lab |
| [`extended-acl-broken.pkt`](extended-acl-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20extended%20access%20lists.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20two%20PCs%20PC1%20and%20PC2%2C%20and%20two%20servers%20SRV-WEB%20and%20SRV-FTP.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%20and%20SW3%20G0%2F1%20to%20R1%20G0%2F2.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20SW3%20F0%2F1%20and%20SRV-FTP%20on%20SW3%20F0%2F2.%20Staff%20LAN%20192.168.10.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Guest%20LAN%20192.168.20.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC2%20at%20.11.%20Server%20LAN%20192.168.100.0%2F24%20with%20R1%20G0%2F2%20at%20.1%2C%20SRV-WEB%20at%20.10%20and%20SRV-FTP%20at%20.20.%20Each%20host%20uses%20R1%20as%20its%20gateway.%20SRV-WEB%20serves%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20web%20server.%20SRV-FTP%20has%20the%20FTP%20user%20student%20with%20password%20student123.%20Named%20extended%20access%20list%20STAFF-IN%2C%20inbound%20on%20R1%20G0%2F0%3A%20deny%20tcp%20192.168.10.0%200.0.0.255%20host%20192.168.100.20%20eq%20ftp%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20GUEST-IN%2C%20inbound%20on%20R1%20G0%2F1%3A%20permit%20tcp%20192.168.20.0%200.0.0.255%20host%20192.168.100.10%20eq%20www%2C%20then%20deny%20ip%20192.168.20.0%200.0.0.255%20192.168.100.0%200.0.0.255%2C%20then%20permit%20ip%20any%20any.%20So%20PC1%20reaches%20everything%20but%20FTP%20on%20SRV-FTP%2C%20and%20PC2%20reaches%20only%20the%20web%20page%20in%20the%20server%20LAN.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=42-extended-acl-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV-FTP | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the LANs, R1 at .1 in each: staff 192.168.10.0/24 (G0/0, PC1 .11), guests 192.168.20.0/24 (G0/1, PC2 .11), servers 192.168.100.0/24 (G0/2, SRV-WEB .10, SRV-FTP .20). Each host uses R1 as its gateway.
2. On SRV-WEB turn on HTTP with a page that says Welcome to the web server. On SRV-FTP add the FTP user student, password student123.
3. On R1, `ip access-list extended STAFF-IN`: `deny tcp 192.168.10.0 0.0.0.255 host 192.168.100.20 eq ftp`, then `permit ip any any`. On G0/0, `ip access-group STAFF-IN in`.
4. On R1, `ip access-list extended GUEST-IN`: `permit tcp 192.168.20.0 0.0.0.255 host 192.168.100.10 eq www`, `deny ip 192.168.20.0 0.0.0.255 192.168.100.0 0.0.0.255`, then `permit ip any any`.
5. On G0/1, `ip access-group GUEST-IN in`.

## Check your work

1. On PC2, Desktop > Web Browser: `http://192.168.100.10`. Then Command Prompt: `ping 192.168.100.10`. The page Welcome to the web server opens. The ping gets Destination host unreachable from 192.168.20.1.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On PC1, Command Prompt: `ping 192.168.100.20`, then `ftp 192.168.100.20`. The ping gets replies. The FTP connection times out.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show access-lists`. Both lists in order, with matches on the `eq www` permit, the guest deny and the `eq ftp` deny.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- Without `permit ip any any` at the end, the hidden `deny ip any any` blocks all the rest.
- An interface takes one ACL per direction and protocol. A second `ip access-group ... in` replaces the first.

<details>
<summary>Hints</summary>

- A web request is TCP to port 80, `www`. FTP control is TCP port 21, `ftp`.
- The narrow permit goes above the wide deny.
- Inbound on the LAN interface drops the packet before R1 routes it.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip access-list extended STAFF-IN
 deny tcp 192.168.10.0 0.0.0.255 host 192.168.100.20 eq ftp
 permit ip any any
!
ip access-list extended GUEST-IN
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.100.10 eq www
 deny ip 192.168.20.0 0.0.0.255 192.168.100.0 0.0.0.255
 permit ip any any
!
interface GigabitEthernet0/0
 description Staff LAN
 ip address 192.168.10.1 255.255.255.0
 ip access-group STAFF-IN in
 no shutdown
!
interface GigabitEthernet0/1
 description Guest LAN
 ip address 192.168.20.1 255.255.255.0
 ip access-group GUEST-IN in
 no shutdown
!
interface GigabitEthernet0/2
 description Server LAN
 ip address 192.168.100.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
!
end
```

**SW3**

```
hostname SW3
!
interface FastEthernet0/1
 switchport mode access
!
interface FastEthernet0/2
 switchport mode access
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** On PC1, `ftp 192.168.100.20` connects and asks for a username. `show access-lists` on R1 has `eq www` in STAFF-IN. **Fix:** On R1, under `ip access-list extended STAFF-IN`, `no 10` and `10 deny tcp 192.168.10.0 0.0.0.255 host 192.168.100.20 eq ftp`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC2 pings SRV-WEB and SRV-FTP. `show ip interface g0/1` on R1 lists GUEST-IN as the outgoing list. **Fix:** On R1 G0/1, `no ip access-group GUEST-IN out` and `ip access-group GUEST-IN in`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

3. **Symptom:** After that fix PC2 cannot open http://192.168.100.10. `show access-lists` on R1 permits www to host 192.168.100.11. **Fix:** On R1, under `ip access-list extended GUEST-IN`, `no 10` and `10 permit tcp 192.168.20.0 0.0.0.255 host 192.168.100.10 eq www`.

   ![Symptom 3](images/fault-3.png)

   ![Symptom 3](images/fault-3b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/41-standard-acl/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/43-port-security/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20extended%20access%20lists.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20two%20PCs%20PC1%20and%20PC2%2C%20and%20two%20servers%20SRV-WEB%20and%20SRV-FTP.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%20and%20SW3%20G0%2F1%20to%20R1%20G0%2F2.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20SW3%20F0%2F1%20and%20SRV-FTP%20on%20SW3%20F0%2F2.%20Staff%20LAN%20192.168.10.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Guest%20LAN%20192.168.20.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC2%20at%20.11.%20Server%20LAN%20192.168.100.0%2F24%20with%20R1%20G0%2F2%20at%20.1%2C%20SRV-WEB%20at%20.10%20and%20SRV-FTP%20at%20.20.%20Each%20host%20uses%20R1%20as%20its%20gateway.%20SRV-WEB%20serves%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20web%20server.%20SRV-FTP%20has%20the%20FTP%20user%20student%20with%20password%20student123.%20Named%20extended%20access%20list%20STAFF-IN%2C%20inbound%20on%20R1%20G0%2F0%3A%20deny%20tcp%20192.168.10.0%200.0.0.255%20host%20192.168.100.20%20eq%20ftp%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20GUEST-IN%2C%20inbound%20on%20R1%20G0%2F1%3A%20permit%20tcp%20192.168.20.0%200.0.0.255%20host%20192.168.100.10%20eq%20www%2C%20then%20deny%20ip%20192.168.20.0%200.0.0.255%20192.168.100.0%200.0.0.255%2C%20then%20permit%20ip%20any%20any.%20So%20PC1%20reaches%20everything%20but%20FTP%20on%20SRV-FTP%2C%20and%20PC2%20reaches%20only%20the%20web%20page%20in%20the%20server%20LAN.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=42-extended-acl-bottom).
