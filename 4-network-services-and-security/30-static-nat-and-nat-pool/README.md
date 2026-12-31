# 30. Inside source NAT: static and with a pool: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/30-nat-estatico-y-pool-nat/) · [Português](../../pt/30-nat-estatico-e-pool-nat/)

![Packet Tracer workspace of the lab: R1, ISP, SW1, SRV-WEB, SRV1, PC1, PC2, PC3](images/topology.png)

R1 gives an inside server one fixed public address and lends the PCs public addresses from a small pool, so an outside server can reach the first and answer the others.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 4.3 (NAT and PAT).

**v1.1, last test day 2 February 2027:** 4.1 (NAT).

## What you learn

- Publish an inside server with static NAT
- Translate a group of hosts with an access list and a NAT pool
- Read `show ip nat translations` and `show ip nat statistics`

## Download

| File | What it is |
|---|---|
| [`static-nat-and-nat-pool-start.pkt`](static-nat-and-nat-pool-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`static-nat-and-nat-pool-solution.pkt`](static-nat-and-nat-pool-solution.pkt) | The finished lab |
| [`static-nat-and-nat-pool-broken.pkt`](static-nat-and-nat-pool-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20static%20NAT%20and%20dynamic%20NAT%20with%20a%20pool.%20Two%202911%20routers%20R1%20and%20ISP%2C%20one%202960%20switch%20SW1%2C%20an%20inside%20server%20SRV1%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20an%20outside%20server%20SRV-WEB.%20SW1%20G0%2F1%20to%20R1%20G0%2F0.%20SRV1%20on%20SW1%20F0%2F1%2C%20PC1%20on%20F0%2F2%2C%20PC2%20on%20F0%2F3%20and%20PC3%20on%20F0%2F4.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20Inside%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20SRV1%20192.168.1.10%2C%20PC1%20192.168.1.11%2C%20PC2%20192.168.1.12%20and%20PC3%20192.168.1.13%2C%20each%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2.%20ISP%20has%20a%20static%20route%20for%20the%20public%20block%20203.0.113.16%2F28%20to%20203.0.113.1%20and%20no%20route%20to%20192.168.1.0%2F24.%20On%20R1%3A%20static%20NAT%20maps%20192.168.1.10%20to%20203.0.113.17%2C%20and%20a%20pool%20named%20PUBLIC%20from%20203.0.113.18%20to%20203.0.113.20%20with%20the%20netmask%20255.255.255.240%20translates%20the%20hosts%20in%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%2C%20with%20no%20overload.%20R1%20G0%2F0%20is%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=30-static-nat-and-nat-pool-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| ISP | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV-WEB | Server-PT | Server |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the LAN 192.168.1.0/24: R1 G0/0 .1, SRV1 .10, PC1 .11, PC2 .12 and PC3 .13, each host with the gateway 192.168.1.1.
2. Address the outside: R1 G0/1 203.0.113.1/30, ISP G0/0 203.0.113.2/30, ISP G0/1 198.51.100.1/24, and SRV-WEB 198.51.100.10 with the gateway 198.51.100.1.
3. On R1, `ip route 0.0.0.0 0.0.0.0 203.0.113.2`. On ISP, `ip route 203.0.113.16 255.255.255.240 203.0.113.1`, the public block R1 translates to. ISP gets no route to 192.168.1.0/24.
4. On R1, put `ip nat inside` on G0/0 and `ip nat outside` on G0/1, then `ip nat inside source static 192.168.1.10 203.0.113.17`.
5. On R1, `access-list 1 permit 192.168.1.0 0.0.0.255`, `ip nat pool PUBLIC 203.0.113.18 203.0.113.20 netmask 255.255.255.240` and `ip nat inside source list 1 pool PUBLIC`.

## Check your work

1. On SRV-WEB, Desktop > Command Prompt: `ping 203.0.113.17`. Replies from 203.0.113.17, which is SRV1 behind the static translation. The first ping can time out.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC1 and PC2: `ping 198.51.100.10`. Right after, on R1: `show ip nat translations`. 192.168.1.10 maps to 203.0.113.17, and PC1 and PC2 each have their own address from 203.0.113.18 to 203.0.113.20.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show ip nat statistics`. GigabitEthernet0/1 as the outside interface, GigabitEthernet0/0 as the inside interface, and a Hits counter above zero.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- A pool without `overload` gives one public address to each inside host. With three addresses, a fourth PC gets none.
- Inside local is the private address of the host. Inside global is the public address the outside sees.

<details>
<summary>Hints</summary>

- Static NAT needs no access list. The pool does.
- The pool addresses are on no interface, so ISP needs a route to their block.
- Pool entries age out: look at the table right after a ping.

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
 ip nat inside
 no shutdown
!
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 no shutdown
!
ip nat pool PUBLIC 203.0.113.18 203.0.113.20 netmask 255.255.255.240
ip nat inside source static 192.168.1.10 203.0.113.17
ip nat inside source list 1 pool PUBLIC
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
!
access-list 1 permit 192.168.1.0 0.0.0.255
!
end
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
!
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
!
ip route 203.0.113.16 255.255.255.240 203.0.113.1
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
interface FastEthernet0/2
 switchport mode access
interface FastEthernet0/3
 switchport mode access
interface FastEthernet0/4
 switchport mode access
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** SRV-WEB cannot ping 203.0.113.17. On R1, `show ip nat translations` maps 203.0.113.17 to 192.168.1.100. **Fix:** On R1, `no ip nat inside source static 192.168.1.100 203.0.113.17` and `ip nat inside source static 192.168.1.10 203.0.113.17`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC1, PC2 and PC3 cannot ping 198.51.100.10, while R1 can. `show access-lists` on R1 permits 192.168.10.0. **Fix:** On R1, `no access-list 1` and `access-list 1 permit 192.168.1.0 0.0.0.255`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/54-scp-config-backup-ios/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/31-pat-overload-static-routing/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20static%20NAT%20and%20dynamic%20NAT%20with%20a%20pool.%20Two%202911%20routers%20R1%20and%20ISP%2C%20one%202960%20switch%20SW1%2C%20an%20inside%20server%20SRV1%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20an%20outside%20server%20SRV-WEB.%20SW1%20G0%2F1%20to%20R1%20G0%2F0.%20SRV1%20on%20SW1%20F0%2F1%2C%20PC1%20on%20F0%2F2%2C%20PC2%20on%20F0%2F3%20and%20PC3%20on%20F0%2F4.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20Inside%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20SRV1%20192.168.1.10%2C%20PC1%20192.168.1.11%2C%20PC2%20192.168.1.12%20and%20PC3%20192.168.1.13%2C%20each%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2.%20ISP%20has%20a%20static%20route%20for%20the%20public%20block%20203.0.113.16%2F28%20to%20203.0.113.1%20and%20no%20route%20to%20192.168.1.0%2F24.%20On%20R1%3A%20static%20NAT%20maps%20192.168.1.10%20to%20203.0.113.17%2C%20and%20a%20pool%20named%20PUBLIC%20from%20203.0.113.18%20to%20203.0.113.20%20with%20the%20netmask%20255.255.255.240%20translates%20the%20hosts%20in%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%2C%20with%20no%20overload.%20R1%20G0%2F0%20is%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=30-static-nat-and-nat-pool-bottom).
