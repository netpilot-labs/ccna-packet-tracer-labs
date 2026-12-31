# 33. A DHCP server on a router: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/33-servidor-dhcp-en-un-router/) · [Português](../../pt/33-servidor-dhcp-em-um-roteador/)

![Packet Tracer workspace of the lab: R1, SW1, SW2, PC1, PC2, PC3, PC4](images/topology.png)

One router hands out addresses, gateways and DNS to the PCs of two LANs, with the first ten addresses of each kept back.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐ · **Time:** about 25 minutes

**CCNA 200-301 v2.0:** 1.7 (DHCPv4 client, server and relay).

**v1.1, last test day 2 February 2027:** 4.3 (DHCP and DNS), 4.6 (DHCP client and relay).

## What you learn

- Create one DHCP pool per LAN on a Cisco router
- Keep addresses out of a pool with `ip dhcp excluded-address`
- Follow a lease from the PC to `show ip dhcp binding`

## Download

| File | What it is |
|---|---|
| [`dhcp-server-on-a-router-start.pkt`](dhcp-server-on-a-router-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`dhcp-server-on-a-router-solution.pkt`](dhcp-server-on-a-router-solution.pkt) | The finished lab |
| [`dhcp-server-on-a-router-broken.pkt`](dhcp-server-on-a-router-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20router%20as%20the%20DHCP%20server%20for%20two%20LANs.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20four%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1%20and%20PC4%20on%20SW2%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.20.1%2F24.%20On%20R1%2C%20exclude%20192.168.10.1%20to%20192.168.10.10%20and%20192.168.20.1%20to%20192.168.20.10%20from%20DHCP.%20Pool%20LAN10%20serves%20192.168.10.0%2F24%20with%20the%20default%20router%20192.168.10.1%20and%20pool%20LAN20%20serves%20192.168.20.0%2F24%20with%20the%20default%20router%20192.168.20.1%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20All%20four%20PCs%20use%20DHCP%2C%20and%20every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=33-dhcp-server-on-a-router-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tasks

Open the start file and:

1. On R1, G0/0 192.168.10.1/24 and G0/1 192.168.20.1/24, both up.
2. On R1, `ip dhcp excluded-address 192.168.10.1 192.168.10.10` and `ip dhcp excluded-address 192.168.20.1 192.168.20.10`.
3. On R1, `ip dhcp pool LAN10` with `network 192.168.10.0 255.255.255.0`, `default-router 192.168.10.1` and `dns-server 8.8.8.8`.
4. On R1, `ip dhcp pool LAN20` with `network 192.168.20.0 255.255.255.0`, `default-router 192.168.20.1` and `dns-server 8.8.8.8`.
5. On PC1 to PC4, Desktop > IP Configuration, choose DHCP.

## Check your work

1. On PC1, Desktop > Command Prompt: `ipconfig /all`. A 192.168.10.x address from .11 up, gateway 192.168.10.1 and DNS server 8.8.8.8.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R1: `show ip dhcp binding`. Four leases: two in 192.168.10.0/24 and two in 192.168.20.0/24, with the MAC address of each PC.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1: `ping` PC3's address from its `ipconfig`. Replies from PC3. The first ping can time out.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- `ip dhcp excluded-address` is a global command, not a line inside the pool.
- The pool's `default-router` is the PC's gateway. A wrong one still gives a lease, so the PC looks fine until it leaves its LAN.

<details>
<summary>Hints</summary>

- R1 picks the pool by the address of the interface the request came in on.
- Exclude addresses before you create the pool, so none is lent out first.
- A PC that shows 0.0.0.0 or a 169.254.x.x address got no answer from any DHCP server.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
!
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
!
ip dhcp pool LAN20
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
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
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1 and PC2 get no 192.168.10.x address. `show running-config` on R1 has `network 192.168.100.0 255.255.255.0` under pool LAN10. **Fix:** On R1, under `ip dhcp pool LAN10`, `network 192.168.10.0 255.255.255.0`. Then set PC1 and PC2 to Static and back to DHCP.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC3 gets a 192.168.20.x address but cannot ping 192.168.10.1. Its `ipconfig` shows the gateway 192.168.20.254. **Fix:** On R1, under `ip dhcp pool LAN20`, `default-router 192.168.20.1`. Then renew PC3 and PC4.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/) · [All CCNA labs](../../README.md) · [Next →](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20router%20as%20the%20DHCP%20server%20for%20two%20LANs.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20four%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1%20and%20PC4%20on%20SW2%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.20.1%2F24.%20On%20R1%2C%20exclude%20192.168.10.1%20to%20192.168.10.10%20and%20192.168.20.1%20to%20192.168.20.10%20from%20DHCP.%20Pool%20LAN10%20serves%20192.168.10.0%2F24%20with%20the%20default%20router%20192.168.10.1%20and%20pool%20LAN20%20serves%20192.168.20.0%2F24%20with%20the%20default%20router%20192.168.20.1%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20All%20four%20PCs%20use%20DHCP%2C%20and%20every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=33-dhcp-server-on-a-router-bottom).
