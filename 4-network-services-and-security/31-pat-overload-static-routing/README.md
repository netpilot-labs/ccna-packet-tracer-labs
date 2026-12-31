# 31. PAT (NAT overload) to the internet: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/31-pat-overload-rutas-estaticas/) · [Português](../../pt/31-pat-overload-rotas-estaticas/)

![Packet Tracer workspace of the lab: R1, R2, ISP, SW1, SW2, SRV-WEB, PC1, PC2, PC3](images/topology.png)

Two LANs, one of them behind a second router, share R1's single public address to open a web server on the internet side.

**Section:** 4. Network Services and Security · **Level:** ⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 3.2 (IPv4 and IPv6 static routing), 4.3 (NAT and PAT).

**v1.1, last test day 2 February 2027:** 3.3 (IPv4 and IPv6 static routing), 4.1 (NAT).

## What you learn

- Translate many private hosts to one public address with PAT
- Join a LAN behind a second router with static and default routes
- Tell a NAT fault from a routing fault

## Download

| File | What it is |
|---|---|
| [`pat-overload-static-routing-start.pkt`](pat-overload-static-routing-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`pat-overload-static-routing-solution.pkt`](pat-overload-static-routing-solution.pkt) | The finished lab |
| [`pat-overload-static-routing-broken.pkt`](pat-overload-static-routing-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20PAT%20%28NAT%20overload%29%20with%20static%20routing.%20Three%202911%20routers%20R1%2C%20R2%20and%20ISP%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20a%20server%20SRV-WEB.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20PC1%20is%20192.168.1.11%20and%20PC2%20is%20192.168.1.12%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F2%20is%2010.0.0.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.0.2%2F30.%20R2%20G0%2F1%20is%20192.168.2.1%2F24%20and%20PC3%20is%20192.168.2.11%20with%20the%20gateway%20192.168.2.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20a%20static%20route%20to%20192.168.2.0%2F24%20through%2010.0.0.2.%20R2%20has%20a%20default%20route%20to%2010.0.0.1.%20ISP%20has%20no%20route%20to%20any%20private%20network.%20On%20R1%2C%20PAT%20overloads%20the%20G0%2F1%20address%20for%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%20and%20192.168.2.0%200.0.0.255.%20G0%2F0%20and%20G0%2F2%20are%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Every%20PC%20must%20open%20the%20web%20page%20of%20SRV-WEB.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=31-pat-overload-static-routing-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| ISP | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address LAN 1, 192.168.1.0/24: R1 G0/0 .1, PC1 .11 and PC2 .12, gateway 192.168.1.1. Address LAN 2, 192.168.2.0/24: R2 G0/1 .1 and PC3 .11, gateway 192.168.2.1.
2. Address the links: R1 G0/2 10.0.0.1/30 to R2 G0/0 10.0.0.2/30, and R1 G0/1 203.0.113.1/30 to ISP G0/0 203.0.113.2/30. ISP G0/1 is 198.51.100.1/24 and SRV-WEB 198.51.100.10, gateway 198.51.100.1.
3. On R1, `ip route 0.0.0.0 0.0.0.0 203.0.113.2` and `ip route 192.168.2.0 255.255.255.0 10.0.0.2`. On R2, `ip route 0.0.0.0 0.0.0.0 10.0.0.1`. ISP gets no route to the private networks.
4. On R1, `access-list 1 permit 192.168.1.0 0.0.0.255` and `access-list 1 permit 192.168.2.0 0.0.0.255`.
5. On R1, `ip nat inside` on G0/0 and G0/2, `ip nat outside` on G0/1, and `ip nat inside source list 1 interface g0/1 overload`.

## Check your work

1. On PC1 and PC3, Desktop > Web Browser: `http://198.51.100.10`. SRV-WEB's page opens on both.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. Right after, on R1: `show ip nat translations`. TCP entries for 192.168.1.11 and 192.168.2.11, both with the inside global address 203.0.113.1 and the outside address 198.51.100.10:80.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show ip route static`. S 192.168.2.0/24 [1/0] via 10.0.0.2 and S* 0.0.0.0/0 [1/0] via 203.0.113.2.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- Without `overload`, only one inside host at a time could use the single public address.
- An access list for NAT chooses what is translated. It does not block anything.

<details>
<summary>Hints</summary>

- PAT keeps the hosts apart by port number.
- A LAN behind another router needs its own line in the access list and `ip nat inside` on the link to it.
- Test LAN to LAN first, then the internet side.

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
interface GigabitEthernet0/2
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
 no shutdown
!
ip nat inside source list 1 interface GigabitEthernet0/1 overload
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
ip route 192.168.2.0 255.255.255.0 10.0.0.2
!
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.2.0 0.0.0.255
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.0.1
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
end
```

**SW1**

```
hostname SW1
!
end
```

**SW2**

```
hostname SW2
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1 and PC2 cannot open 198.51.100.10, while R1 can ping it. `show access-lists` on R1 shows the wildcard 0.0.0.7, which stops at 192.168.1.7. **Fix:** On R1, take out that line and add `access-list 1 permit 192.168.1.0 0.0.0.255`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC3 cannot ping 192.168.1.1, though it pings R2. On R1, `show ip route static` lists 192.168.20.0/24 and no route to 192.168.2.0/24. **Fix:** On R1, `no ip route 192.168.20.0 255.255.255.0 10.0.0.2` and `ip route 192.168.2.0 255.255.255.0 10.0.0.2`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/30-static-nat-and-nat-pool/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/35-dns-web-email-servers/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20PAT%20%28NAT%20overload%29%20with%20static%20routing.%20Three%202911%20routers%20R1%2C%20R2%20and%20ISP%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20a%20server%20SRV-WEB.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20PC1%20is%20192.168.1.11%20and%20PC2%20is%20192.168.1.12%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F2%20is%2010.0.0.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.0.2%2F30.%20R2%20G0%2F1%20is%20192.168.2.1%2F24%20and%20PC3%20is%20192.168.2.11%20with%20the%20gateway%20192.168.2.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20a%20static%20route%20to%20192.168.2.0%2F24%20through%2010.0.0.2.%20R2%20has%20a%20default%20route%20to%2010.0.0.1.%20ISP%20has%20no%20route%20to%20any%20private%20network.%20On%20R1%2C%20PAT%20overloads%20the%20G0%2F1%20address%20for%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%20and%20192.168.2.0%200.0.0.255.%20G0%2F0%20and%20G0%2F2%20are%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Every%20PC%20must%20open%20the%20web%20page%20of%20SRV-WEB.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=31-pat-overload-static-routing-bottom).
