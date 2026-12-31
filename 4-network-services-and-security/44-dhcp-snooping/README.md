# 44. DHCP snooping against a rogue DHCP server: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/44-dhcp-snooping-servidor-intruso/) · [Português](../../pt/44-dhcp-snooping-servidor-intruso/)

![Packet Tracer workspace of the lab: R1, SW1, SW2, SRV-ROGUE, PC1, PC2, PC3, PC4](images/topology.png)

A rogue server on the LAN offers itself as the gateway. DHCP snooping on two 2960 switches lets only the real router's offers through.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 4.7.a (DHCP snooping).

**v1.1, last test day 2 February 2027:** 5.7 (Layer 2 security).

## What you learn

- Turn on DHCP snooping for a VLAN and choose the trusted ports
- Read the binding table the switch builds from real leases
- Recognize a host that took an address from a rogue server

## Download

| File | What it is |
|---|---|
| [`dhcp-snooping-start.pkt`](dhcp-snooping-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`dhcp-snooping-solution.pkt`](dhcp-snooping-solution.pkt) | The finished lab |
| [`dhcp-snooping-broken.pkt`](dhcp-snooping-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DHCP%20snooping%20against%20a%20rogue%20DHCP%20server.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20four%20PCs%20PC1%20to%20PC4%20and%20one%20server%20SRV-ROGUE.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%2C%20PC4%20on%20SW2%20F0%2F2%20and%20SRV-ROGUE%20on%20SW2%20F0%2F10.%20Everything%20is%20in%20VLAN%2010%20LAN%2C%20192.168.10.0%2F24%3A%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%20is%20an%20802.1Q%20trunk%20that%20allows%20VLAN%2010%2C%20every%20other%20used%20switch%20port%20is%20an%20access%20port%20in%20VLAN%2010.%20R1%20G0%2F0%20is%20192.168.10.1%20and%20R1%20is%20the%20real%20DHCP%20server%3A%20pool%20LAN10%2C%20network%20192.168.10.0%2F24%2C%20gateway%20192.168.10.1%2C%20DNS%208.8.8.8%2C%20and%20192.168.10.1%20to%20192.168.10.99%20excluded.%20SRV-ROGUE%20at%20192.168.10.66%20runs%20a%20DHCP%20pool%20for%20192.168.10.0%2F24%20that%20starts%20at%20192.168.10.200%20and%20hands%20out%20itself%2C%20192.168.10.66%2C%20as%20the%20gateway%20and%20DNS%20server.%20The%20four%20PCs%20use%20DHCP.%20On%20SW1%20and%20SW2%3A%20ip%20dhcp%20snooping%2C%20ip%20dhcp%20snooping%20vlan%2010%20and%20no%20ip%20dhcp%20snooping%20information%20option.%20Trusted%20ports%3A%20SW1%20G0%2F1%20and%20SW2%20G0%2F1%20only.%20The%20PC%20ports%20and%20SW2%20F0%2F10%20stay%20untrusted%20with%20ip%20dhcp%20snooping%20limit%20rate%2010.%20Every%20PC%20gets%20its%20address%20from%20R1%2C%20never%20from%20SRV-ROGUE.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=44-dhcp-snooping-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV-ROGUE | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tasks

Open the start file and:

1. On SW1 and SW2, create VLAN 10 LAN and put every used port in it as an access port, except SW1 G0/2 to SW2 G0/1, an 802.1Q trunk that allows VLAN 10.
2. Give R1 G0/0 192.168.10.1/24. On R1: `ip dhcp excluded-address 192.168.10.1 192.168.10.99` and pool LAN10 with network 192.168.10.0/24, gateway 192.168.10.1 and DNS 8.8.8.8.
3. Give SRV-ROGUE 192.168.10.66/24 and a DHCP pool that starts at 192.168.10.200 with itself, 192.168.10.66, as gateway and DNS server.
4. On SW1 and SW2: `ip dhcp snooping`, `ip dhcp snooping vlan 10` and `no ip dhcp snooping information option`.
5. `ip dhcp snooping trust` on SW1 G0/1 and SW2 G0/1 only. `ip dhcp snooping limit rate 10` on the PC ports and on SW2 F0/10.
6. Set PC1 to PC4 to DHCP, or to Static and back to DHCP if they already hold an address.

## Check your work

1. On PC1 and PC3, Desktop > Command Prompt: `ipconfig /all`. Each has a 192.168.10.x address from .100 up, gateway 192.168.10.1 and DHCP server 192.168.10.1.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On SW2: `show ip dhcp snooping binding`. PC3 on FastEthernet0/1 and PC4 on FastEthernet0/2, each with its MAC address, its IP address and VLAN 10.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On SW1: `show ip dhcp snooping`. Snooping is enabled on VLAN 10, option 82 insertion is disabled, and GigabitEthernet0/1 is the trusted port.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- `ip dhcp snooping` alone does nothing: it also needs `ip dhcp snooping vlan`.
- With snooping on, every port is untrusted until you say otherwise, the uplink included.

<details>
<summary>Hints</summary>

- Trust follows the path to the real server: the port toward R1 on each switch.
- Offers and acknowledgements that enter an untrusted port are dropped.
- A binding appears only for a lease taken after snooping was on.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip dhcp excluded-address 192.168.10.1 192.168.10.99
!
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
!
vlan 10
 name LAN
!
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
!
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping trust
 no shutdown
!
interface GigabitEthernet0/2
 switchport mode trunk
 switchport trunk allowed vlan 10
 no shutdown
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
end
```

**SW2**

```
hostname SW2
!
vlan 10
 name LAN
!
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10
 ip dhcp snooping trust
 no shutdown
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
interface FastEthernet0/10
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1 and PC2 get no lease and fall back to 169.254.x.x. `show ip dhcp snooping` on SW1 lists no trusted port. **Fix:** On SW1 G0/1, `ip dhcp snooping trust`. Then renew PC1 and PC2.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC3 and PC4 get an address from 192.168.10.200 up with the gateway 192.168.10.66. **Fix:** On SW2 F0/10, `no ip dhcp snooping trust`. Then renew PC3 and PC4.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/43-port-security/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DHCP%20snooping%20against%20a%20rogue%20DHCP%20server.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20four%20PCs%20PC1%20to%20PC4%20and%20one%20server%20SRV-ROGUE.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%2C%20PC4%20on%20SW2%20F0%2F2%20and%20SRV-ROGUE%20on%20SW2%20F0%2F10.%20Everything%20is%20in%20VLAN%2010%20LAN%2C%20192.168.10.0%2F24%3A%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%20is%20an%20802.1Q%20trunk%20that%20allows%20VLAN%2010%2C%20every%20other%20used%20switch%20port%20is%20an%20access%20port%20in%20VLAN%2010.%20R1%20G0%2F0%20is%20192.168.10.1%20and%20R1%20is%20the%20real%20DHCP%20server%3A%20pool%20LAN10%2C%20network%20192.168.10.0%2F24%2C%20gateway%20192.168.10.1%2C%20DNS%208.8.8.8%2C%20and%20192.168.10.1%20to%20192.168.10.99%20excluded.%20SRV-ROGUE%20at%20192.168.10.66%20runs%20a%20DHCP%20pool%20for%20192.168.10.0%2F24%20that%20starts%20at%20192.168.10.200%20and%20hands%20out%20itself%2C%20192.168.10.66%2C%20as%20the%20gateway%20and%20DNS%20server.%20The%20four%20PCs%20use%20DHCP.%20On%20SW1%20and%20SW2%3A%20ip%20dhcp%20snooping%2C%20ip%20dhcp%20snooping%20vlan%2010%20and%20no%20ip%20dhcp%20snooping%20information%20option.%20Trusted%20ports%3A%20SW1%20G0%2F1%20and%20SW2%20G0%2F1%20only.%20The%20PC%20ports%20and%20SW2%20F0%2F10%20stay%20untrusted%20with%20ip%20dhcp%20snooping%20limit%20rate%2010.%20Every%20PC%20gets%20its%20address%20from%20R1%2C%20never%20from%20SRV-ROGUE.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=44-dhcp-snooping-bottom).
