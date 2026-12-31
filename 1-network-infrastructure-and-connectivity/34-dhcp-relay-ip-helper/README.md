# 34. DHCP relay with ip helper-address: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/34-relay-dhcp-ip-helper-address/) · [Português](../../pt/34-relay-dhcp-ip-helper-address/)

![Packet Tracer workspace of the lab: R1, R2, SW1, SW2, SW3, SRV-DHCP, PC1, PC2, PC3](images/topology.png)

One DHCP server two routers away serves two LANs, because R1 forwards each PC's broadcast to it as unicast.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 1.7 (DHCPv4 client, server and relay).

**v1.1, last test day 2 February 2027:** 4.3 (DHCP and DNS), 4.6 (DHCP client and relay).

## What you learn

- Relay DHCP requests across routers with `ip helper-address`
- Build one server pool per remote LAN
- Check both directions: the request out and the offer back

## Download

| File | What it is |
|---|---|
| [`dhcp-relay-ip-helper-start.pkt`](dhcp-relay-ip-helper-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`dhcp-relay-ip-helper-solution.pkt`](dhcp-relay-ip-helper-solution.pkt) | The finished lab |
| [`dhcp-relay-ip-helper-broken.pkt`](dhcp-relay-ip-helper-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20DHCP%20relay%20with%20ip%20helper-address.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20a%20server%20SRV-DHCP%20and%20three%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW3%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW3%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20R1%20G0%2F2%20is%20192.168.2.1%2F24%2C%20R1%20G0%2F1%20is%2010.0.12.1%2F30%2C%20R2%20G0%2F0%20is%2010.0.12.2%2F30%20and%20R2%20G0%2F1%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%20with%20the%20gateway%20192.168.100.1.%20R1%20has%20a%20static%20route%20to%20192.168.100.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20SRV-DHCP%20has%20pool%20LAN1%20for%20192.168.1.0%2F24%20%28gateway%20192.168.1.1%2C%20first%20address%20192.168.1.100%2C%2050%20users%29%20and%20pool%20LAN2%20for%20192.168.2.0%2F24%20%28gateway%20192.168.2.1%2C%20first%20address%20192.168.2.100%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20R1%20G0%2F0%20and%20R1%20G0%2F2%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20three%20PCs%20use%20DHCP.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=34-dhcp-relay-ip-helper-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV-DHCP | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address R1: G0/0 192.168.1.1/24, G0/2 192.168.2.1/24 and G0/1 10.0.12.1/30. Address R2: G0/0 10.0.12.2/30 and G0/1 192.168.100.1/24. SRV-DHCP is 192.168.100.10 with the gateway 192.168.100.1.
2. On R1, `ip route 192.168.100.0 255.255.255.0 10.0.12.2`. On R2, `ip route 192.168.1.0 255.255.255.0 10.0.12.1` and `ip route 192.168.2.0 255.255.255.0 10.0.12.1`.
3. On SRV-DHCP, Services > DHCP, turn the service On and add pool LAN1 (gateway 192.168.1.1, DNS 8.8.8.8, start 192.168.1.100, 50 users) and pool LAN2 (gateway 192.168.2.1, DNS 8.8.8.8, start 192.168.2.100, 50 users), both with the mask 255.255.255.0.
4. On R1 G0/0 and G0/2, `ip helper-address 192.168.100.10`.
5. On PC1, PC2 and PC3, Desktop > IP Configuration, choose DHCP.

## Check your work

1. On PC1, Desktop > Command Prompt: `ipconfig /all`. A 192.168.1.x address from .100 up, gateway 192.168.1.1 and DHCP server 192.168.100.10.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC3: `ipconfig`, then `ping 192.168.100.10`. A 192.168.2.x address from .100 up with gateway 192.168.2.1, and replies from SRV-DHCP.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show ip interface g0/0`. Helper address is 192.168.100.10.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- Routers do not forward broadcasts. Without a helper, the PC's request stops at R1.
- The helper address is the server's address, not the next router's.

<details>
<summary>Hints</summary>

- The helper goes on the interface that faces the PCs, not the one that faces the server.
- R1 puts its own LAN address in the request, and the server picks the pool from it.
- The server's answer goes to R1's LAN address, so R2 needs a route to that LAN.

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
 ip helper-address 192.168.100.10
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 192.168.100.10
 no shutdown
!
ip route 192.168.100.0 255.255.255.0 10.0.12.2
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
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.100.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.2.0 255.255.255.0 10.0.12.1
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

**SW3**

```
hostname SW3
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC3 gets no 192.168.2.x address: `ipconfig` shows 0.0.0.0 or 169.254.x.x. On R1, `show ip interface g0/2` says Helper address is 192.168.100.1, which is R2. **Fix:** On R1 G0/2, `no ip helper-address 192.168.100.1` and `ip helper-address 192.168.100.10`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC1 and PC2 get no 192.168.1.x address, though R1 G0/0 has the right helper. On R2, `show ip route static` has no route to 192.168.1.0/24. **Fix:** On R2, `ip route 192.168.1.0 255.255.255.0 10.0.12.1`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/) · [All CCNA labs](../../README.md) · [Next →](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20DHCP%20relay%20with%20ip%20helper-address.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20a%20server%20SRV-DHCP%20and%20three%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW3%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW3%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20R1%20G0%2F2%20is%20192.168.2.1%2F24%2C%20R1%20G0%2F1%20is%2010.0.12.1%2F30%2C%20R2%20G0%2F0%20is%2010.0.12.2%2F30%20and%20R2%20G0%2F1%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%20with%20the%20gateway%20192.168.100.1.%20R1%20has%20a%20static%20route%20to%20192.168.100.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20SRV-DHCP%20has%20pool%20LAN1%20for%20192.168.1.0%2F24%20%28gateway%20192.168.1.1%2C%20first%20address%20192.168.1.100%2C%2050%20users%29%20and%20pool%20LAN2%20for%20192.168.2.0%2F24%20%28gateway%20192.168.2.1%2C%20first%20address%20192.168.2.100%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20R1%20G0%2F0%20and%20R1%20G0%2F2%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20three%20PCs%20use%20DHCP.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=34-dhcp-relay-ip-helper-bottom).
