# 23. A floating static route as a backup link: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/23-ruta-estatica-flotante-enlace-de-respaldo/) · [Português](../../pt/23-rota-estatica-flutuante-enlace-de-backup/)

![Packet Tracer workspace of the lab: R1, R2, SW1, SW2, PC1, PC2](images/topology.png)

Two 2911 routers joined by two links: static routes use the primary, and floating static routes with administrative distance 10 take over when it goes down.

**Section:** 3. IP Routing · **Level:** ⭐⭐ · **Time:** about 25 minutes

**CCNA 200-301 v2.0:** 3.1 (Routing table), 3.2 (IPv4 and IPv6 static routing).

**v1.1, last test day 2 February 2027:** 3.2 (Router forwarding decisions), 3.3 (IPv4 and IPv6 static routing).

## What you learn

- Make a backup route with a higher administrative distance
- See the floating route enter the table only when the primary route leaves
- Check both directions of a backup path

## Download

| File | What it is |
|---|---|
| [`floating-static-route-backup-link-start.pkt`](floating-static-route-backup-link-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`floating-static-route-backup-link-solution.pkt`](floating-static-route-backup-link-solution.pkt) | The finished lab |
| [`floating-static-route-backup-link-broken.pkt`](floating-static-route-backup-link-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20floating%20static%20route%20as%20a%20backup%20link.%20Two%202911%20routers%20R1%20and%20R2%20joined%20by%20two%20links%3A%20the%20primary%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.1.0%2F30%20and%20the%20backup%20R1%20G0%2F1%20to%20R2%20G0%2F1%20on%2010.0.2.0%2F30%2C%20R1%20.1%20and%20R2%20.2%20on%20both.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20Each%20router%20has%20a%20static%20route%20to%20the%20other%20LAN%20over%20the%20primary%20link%20and%20a%20floating%20static%20route%20to%20it%20over%20the%20backup%20link%20with%20administrative%20distance%2010.%20When%20the%20primary%20link%20goes%20down%2C%20PC1%20must%20still%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=23-floating-static-route-backup-link-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the primary link (G0/0) 10.0.1.1/30 on R1 and 10.0.1.2/30 on R2, and the backup link (G0/1) 10.0.2.1/30 and 10.0.2.2/30.
2. Address the LANs on G0/2: R1 192.168.1.1/24, R2 192.168.2.1/24. Give PC1 192.168.1.10 and PC2 192.168.2.10 with gateway .1.
3. On R1, `ip route 192.168.2.0 255.255.255.0 10.0.1.2` and `ip route 192.168.2.0 255.255.255.0 10.0.2.2 10`.
4. On R2, `ip route 192.168.1.0 255.255.255.0 10.0.1.1` and `ip route 192.168.1.0 255.255.255.0 10.0.2.1 10`.
5. Shut down R1 G0/0, ping PC2 from PC1 again, then bring G0/0 back up.

## Check your work

1. On R1: `show ip route static`. Only S 192.168.2.0/24 [1/0] via 10.0.1.2. The floating route is not in the table.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R1: `interface g0/0` then `shutdown`, and `show ip route static` again. S 192.168.2.0/24 [10/0] via 10.0.2.2.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. With G0/0 still shut, on PC1, Desktop > Command Prompt: `ping 192.168.2.10`. Then `no shutdown` on R1 G0/0. Replies from PC2 over the backup link. After `no shutdown` the [1/0] route returns. The first pings can time out while the routers learn MAC addresses (ARP): ping again.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- A floating route never shows in `show ip route` while the primary is up. Look in the running config.
- A backup route on one router only gives you one-way traffic when the primary fails.

<details>
<summary>Hints</summary>

- The number after the next hop is the administrative distance. It must be higher than the primary route's.
- `show running-config | include ip route` shows the floating route even while it is not in the table.
- Shutting one end of a link takes the other end down too, so both routers switch.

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
 description Primary to R2
 ip address 10.0.1.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 description Backup to R2
 ip address 10.0.2.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 description LAN
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
ip route 192.168.2.0 255.255.255.0 10.0.1.2
ip route 192.168.2.0 255.255.255.0 10.0.2.2 10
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
 description Primary to R1
 ip address 10.0.1.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 description Backup to R1
 ip address 10.0.2.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 description LAN
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.1.1
ip route 192.168.1.0 255.255.255.0 10.0.2.1 10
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

1. **Symptom:** On R1, `show ip route static` lists 192.168.2.0/24 [10/0] via 10.0.2.2 while the primary link is up. **Fix:** On R1, `no ip route 192.168.2.0 255.255.255.0 10.0.1.2 250` and `ip route 192.168.2.0 255.255.255.0 10.0.1.2`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** Shut down R2 G0/0: PC1 can no longer ping PC2, and R2's `show ip route` has no route to 192.168.1.0/24. **Fix:** On R2, `ip route 192.168.1.0 255.255.255.0 10.0.2.1 10`, then `no shutdown` on G0/0.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/22-ipv4-static-default-host-routes/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/24-ipv6-static-routing-slaac/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20floating%20static%20route%20as%20a%20backup%20link.%20Two%202911%20routers%20R1%20and%20R2%20joined%20by%20two%20links%3A%20the%20primary%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.1.0%2F30%20and%20the%20backup%20R1%20G0%2F1%20to%20R2%20G0%2F1%20on%2010.0.2.0%2F30%2C%20R1%20.1%20and%20R2%20.2%20on%20both.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20Each%20router%20has%20a%20static%20route%20to%20the%20other%20LAN%20over%20the%20primary%20link%20and%20a%20floating%20static%20route%20to%20it%20over%20the%20backup%20link%20with%20administrative%20distance%2010.%20When%20the%20primary%20link%20goes%20down%2C%20PC1%20must%20still%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=23-floating-static-route-backup-link-bottom).
