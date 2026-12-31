# 41. Standard ACLs: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/41-acl-estandar/) · [Português](../../pt/41-acl-padrao/)

![Packet Tracer workspace of the lab: R1, R2, SW1, SW2, SW3, SRV1, PC1, PC2, PC3](images/topology.png)

One named standard ACL on R2 decides which hosts reach a server LAN: PC1 gets in, PC2 and the second LAN do not.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 4.6 (IPv4 access control lists).

**v1.1, last test day 2 February 2027:** 5.6 (Access control lists).

## What you learn

- Write a named standard ACL with a host line and a wildcard mask
- Place it close to the destination, in the right direction
- Read the match counters in `show access-lists`

## Download

| File | What it is |
|---|---|
| [`standard-acl-start.pkt`](standard-acl-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`standard-acl-solution.pkt`](standard-acl-solution.pkt) | The finished lab |
| [`standard-acl-broken.pkt`](standard-acl-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20standard%20access%20lists.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20one%20server%20SRV1.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%2C%20R1%20G0%2F2%20to%20R2%20G0%2F0%2C%20and%20R2%20G0%2F1%20to%20SW3%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%20and%20SRV1%20on%20SW3%20F0%2F1.%20LAN%201%20is%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%2C%20PC1%20at%20.11%20and%20PC2%20at%20.12.%20LAN%202%20is%20192.168.2.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC3%20at%20.11.%20The%20server%20LAN%20is%20192.168.3.0%2F24%20with%20R2%20G0%2F1%20at%20.1%20and%20SRV1%20at%20.10.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20The%20link%20R1%20to%20R2%20is%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29.%20R1%20has%20a%20static%20route%20to%20192.168.3.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20On%20R2%20a%20named%20standard%20access%20list%20TO-SERVERS%20has%20two%20lines%2C%20deny%20host%20192.168.1.12%20and%20then%20permit%20192.168.1.0%200.0.0.255%2C%20and%20is%20applied%20outbound%20on%20R2%20G0%2F1.%20So%20PC1%20reaches%20SRV1%2C%20PC2%20and%20PC3%20do%20not%2C%20and%20the%20three%20PCs%20reach%20each%20other.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=41-standard-acl-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-16: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the LANs: LAN 1 192.168.1.0/24 (R1 G0/0 .1, PC1 .11, PC2 .12), LAN 2 192.168.2.0/24 (R1 G0/1 .1, PC3 .11), server LAN 192.168.3.0/24 (R2 G0/1 .1, SRV1 .10), each host's gateway its router's LAN address.
2. Address the link 10.0.12.0/30: R1 G0/2 .1, R2 G0/0 .2.
3. On R1, `ip route 192.168.3.0 255.255.255.0 10.0.12.2`. On R2, `ip route 192.168.1.0 255.255.255.0 10.0.12.1` and `ip route 192.168.2.0 255.255.255.0 10.0.12.1`. Check that every PC pings SRV1 before you filter.
4. On R2, `ip access-list standard TO-SERVERS`, then `deny host 192.168.1.12` and `permit 192.168.1.0 0.0.0.255`.
5. On R2 G0/1, `ip access-group TO-SERVERS out`.

## Check your work

1. On PC1 and then PC2, Desktop > Command Prompt: `ping 192.168.3.10`. PC1 gets replies. PC2 gets Destination host unreachable from 10.0.12.2.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On PC3: `ping 192.168.3.10`, then `ping 192.168.1.11`. The ping to SRV1 fails: no line permits LAN 2. PC1 replies, because that traffic never crosses R2.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R2: `show access-lists`. TO-SERVERS with `deny host 192.168.1.12` first, then the permit for 192.168.1.0, each with its matches.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- Every ACL ends with a hidden `deny any`. It is why PC3 is blocked with no line of its own.
- A standard ACL goes near the destination. Near the source it would cut the host off from everything.

<details>
<summary>Hints</summary>

- A standard ACL sees only the source address.
- Lines are read from the top and the first match decides.
- Outbound on G0/1 means the packets R2 sends toward SRV1.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
ip route 192.168.3.0 255.255.255.0 10.0.12.2
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
ip access-list standard TO-SERVERS
 deny host 192.168.1.12
 permit 192.168.1.0 0.0.0.255
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.3.1 255.255.255.0
 ip access-group TO-SERVERS out
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.2.0 255.255.255.0 10.0.12.1
```

**SW1**

```
hostname SW1
```

**SW2**

```
hostname SW2
```

**SW3**

```
hostname SW3
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** No PC can ping SRV1. `show ip interface g0/1` on R2 lists TO-SERVERS as the inbound access list. **Fix:** On R2 G0/1, `no ip access-group TO-SERVERS in` and `ip access-group TO-SERVERS out`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** After that fix PC2 still pings SRV1. `show access-lists` on R2 denies host 192.168.1.21. **Fix:** On R2, under `ip access-list standard TO-SERVERS`, `no 10` and `10 deny host 192.168.1.12`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/42-extended-acl/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20standard%20access%20lists.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20one%20server%20SRV1.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%2C%20R1%20G0%2F2%20to%20R2%20G0%2F0%2C%20and%20R2%20G0%2F1%20to%20SW3%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%20and%20SRV1%20on%20SW3%20F0%2F1.%20LAN%201%20is%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%2C%20PC1%20at%20.11%20and%20PC2%20at%20.12.%20LAN%202%20is%20192.168.2.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC3%20at%20.11.%20The%20server%20LAN%20is%20192.168.3.0%2F24%20with%20R2%20G0%2F1%20at%20.1%20and%20SRV1%20at%20.10.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20The%20link%20R1%20to%20R2%20is%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29.%20R1%20has%20a%20static%20route%20to%20192.168.3.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20On%20R2%20a%20named%20standard%20access%20list%20TO-SERVERS%20has%20two%20lines%2C%20deny%20host%20192.168.1.12%20and%20then%20permit%20192.168.1.0%200.0.0.255%2C%20and%20is%20applied%20outbound%20on%20R2%20G0%2F1.%20So%20PC1%20reaches%20SRV1%2C%20PC2%20and%20PC3%20do%20not%2C%20and%20the%20three%20PCs%20reach%20each%20other.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=41-standard-acl-bottom).
