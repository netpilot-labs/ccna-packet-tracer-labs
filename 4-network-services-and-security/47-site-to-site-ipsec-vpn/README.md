# 47. A site-to-site IPsec VPN between two routers: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/47-vpn-ipsec-sitio-a-sitio/) · [Português](../../pt/47-vpn-ipsec-site-a-site/)

![Packet Tracer workspace of the lab: R1, ISP, R2, SW1, SW2, PC1, PC2](images/topology.png)

Two 2911 routers build an IPsec tunnel across an ISP that knows neither LAN, so PC1 reaches PC2 only through the VPN.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐⭐ · **Time:** about 45 minutes

**CCNA 200-301 v2.0:** 4.5 (IPsec VPNs).

**v1.1, last test day 2 February 2027:** 5.5 (IPsec VPNs).

## What you learn

- Match an ISAKMP policy and a pre-shared key on two peers
- Choose the traffic to protect with a mirrored access list
- Check both phases with `show crypto isakmp sa` and `show crypto ipsec sa`

## Download

| File | What it is |
|---|---|
| [`site-to-site-ipsec-vpn-start.pkt`](site-to-site-ipsec-vpn-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`site-to-site-ipsec-vpn-solution.pkt`](site-to-site-ipsec-vpn-solution.pkt) | The finished lab |
| [`site-to-site-ipsec-vpn-broken.pkt`](site-to-site-ipsec-vpn-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20site-to-site%20IPsec%20VPN%20between%20two%20routers.%20Three%202911%20routers%20R1%2C%20ISP%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%2C%20R1%20G0%2F1%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW2%20G0%2F1%2C%20and%20PC2%20on%20SW2%20F0%2F1.%20Site%20A%20LAN%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Site%20B%20LAN%20192.168.2.0%2F24%20with%20R2%20G0%2F0%20at%20.1%20and%20PC2%20at%20.11.%20Each%20PC%20uses%20its%20router%20as%20the%20gateway.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20R2%20G0%2F1%20is%20198.51.100.1%2F30%20and%20ISP%20G0%2F1%20is%20198.51.100.2%2F30.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20R2%20a%20default%20route%20to%20198.51.100.2.%20ISP%20has%20no%20static%20routes%2C%20so%20it%20knows%20neither%20LAN.%20No%20NAT.%20On%20R1%20and%20R2%20the%20securityk9%20license%20is%20on.%20ISAKMP%20policy%2010%3A%20encryption%20aes%20256%2C%20hash%20sha%2C%20authentication%20pre-share%2C%20group%205%2C%20lifetime%2086400.%20Pre-shared%20key%20Vpnkey123%20for%20the%20other%20router%27s%20public%20address.%20Transform%20set%20VPN-SET%20esp-aes%20256%20esp-sha-hmac.%20Access%20list%20110%20permits%20ip%20from%20the%20own%20LAN%20to%20the%20other%20LAN.%20Crypto%20map%20VPN-MAP%2010%20ipsec-isakmp%20with%20the%20other%20router%20as%20peer%2C%20transform%20set%20VPN-SET%20and%20match%20address%20110%2C%20applied%20on%20G0%2F1.%20PC1%20pings%20PC2%20through%20the%20tunnel.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=47-site-to-site-ipsec-vpn-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-16: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| ISP | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address site A 192.168.1.0/24 (R1 G0/0 .1, PC1 .11) and site B 192.168.2.0/24 (R2 G0/0 .1, PC2 .11), each PC with its router as gateway.
2. Address the ISP links: R1 G0/1 203.0.113.1/30 to ISP G0/0 .2, and R2 G0/1 198.51.100.1/30 to ISP G0/1 .2. Default routes: R1 to 203.0.113.2, R2 to 198.51.100.2. ISP gets no static route.
3. If R1 or R2 refuses `crypto isakmp`: `license boot module c2900 technology-package securityk9`, accept, save and `reload`.
4. On R1 and R2, `crypto isakmp policy 10` with `encryption aes 256`, `hash sha`, `authentication pre-share`, `group 5` and `lifetime 86400`. Then `crypto isakmp key Vpnkey123 address` with the other router's public address.
5. On both: `crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac`, and access list 110 that permits ip from the own LAN to the other LAN.
6. On both: `crypto map VPN-MAP 10 ipsec-isakmp` with `set peer`, `set transform-set VPN-SET` and `match address 110`. On G0/1, `crypto map VPN-MAP`.

## Check your work

1. On PC1, Command Prompt: `ping 192.168.2.11`, two or three times. The first pings are lost while the tunnel comes up, then PC2 replies.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R1: `show crypto isakmp sa`. A line with 198.51.100.1 in state QM_IDLE, ACTIVE.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show crypto ipsec sa`. Packets encapsulated and decapsulated, both above zero, between 192.168.1.0 and 192.168.2.0.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- Phase 1 (ISAKMP) must match on encryption, hash, authentication and group. The transform set belongs to phase 2.
- With PAT on the same interface, the VPN traffic has to be left out of the NAT access list.

<details>
<summary>Hints</summary>

- The tunnel starts only when traffic matches access list 110: send a ping first.
- The two access lists are mirror images of each other.
- The route lookup comes before the crypto map, so each router needs its default route.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
hostname R1
license boot module c2900 technology-package securityk9
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key Vpnkey123 address 198.51.100.1
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 198.51.100.1
 set transform-set VPN-SET
 match address 110
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 crypto map VPN-MAP
 no shutdown
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.2 255.255.255.252
 no shutdown
```

**R2**

```
hostname R2
license boot module c2900 technology-package securityk9
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key Vpnkey123 address 203.0.113.1
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 203.0.113.1
 set transform-set VPN-SET
 match address 110
interface GigabitEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.252
 crypto map VPN-MAP
 no shutdown
ip route 0.0.0.0 0.0.0.0 198.51.100.2
```

**SW1**

```
hostname SW1
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 switchport mode access
 no shutdown
```

**SW2**

```
hostname SW2
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 switchport mode access
 no shutdown
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1 cannot ping PC2 and `show crypto isakmp sa` on R1 has no QM_IDLE line. `show crypto isakmp policy` on R2 has Diffie-Hellman group 2, on R1 group 5. **Fix:** On R2, `crypto isakmp policy 10`, `group 5`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** After that fix the ping still fails. `show access-lists` on R2 has 192.168.10.0 as the destination in list 110. **Fix:** On R2, `no access-list 110` and `access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/44-dhcp-snooping/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20site-to-site%20IPsec%20VPN%20between%20two%20routers.%20Three%202911%20routers%20R1%2C%20ISP%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%2C%20R1%20G0%2F1%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW2%20G0%2F1%2C%20and%20PC2%20on%20SW2%20F0%2F1.%20Site%20A%20LAN%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Site%20B%20LAN%20192.168.2.0%2F24%20with%20R2%20G0%2F0%20at%20.1%20and%20PC2%20at%20.11.%20Each%20PC%20uses%20its%20router%20as%20the%20gateway.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20R2%20G0%2F1%20is%20198.51.100.1%2F30%20and%20ISP%20G0%2F1%20is%20198.51.100.2%2F30.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20R2%20a%20default%20route%20to%20198.51.100.2.%20ISP%20has%20no%20static%20routes%2C%20so%20it%20knows%20neither%20LAN.%20No%20NAT.%20On%20R1%20and%20R2%20the%20securityk9%20license%20is%20on.%20ISAKMP%20policy%2010%3A%20encryption%20aes%20256%2C%20hash%20sha%2C%20authentication%20pre-share%2C%20group%205%2C%20lifetime%2086400.%20Pre-shared%20key%20Vpnkey123%20for%20the%20other%20router%27s%20public%20address.%20Transform%20set%20VPN-SET%20esp-aes%20256%20esp-sha-hmac.%20Access%20list%20110%20permits%20ip%20from%20the%20own%20LAN%20to%20the%20other%20LAN.%20Crypto%20map%20VPN-MAP%2010%20ipsec-isakmp%20with%20the%20other%20router%20as%20peer%2C%20transform%20set%20VPN-SET%20and%20match%20address%20110%2C%20applied%20on%20G0%2F1.%20PC1%20pings%20PC2%20through%20the%20tunnel.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=47-site-to-site-ipsec-vpn-bottom).
