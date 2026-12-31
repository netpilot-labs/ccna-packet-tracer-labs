# 28. First hop redundancy with HSRP: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/28-hsrp-redundancia-de-primer-salto/) · [Português](../../pt/28-hsrp-redundancia-de-primeiro-salto/)

![Packet Tracer workspace of the lab: R1, R2, R3, SW1, SW2, SRV1, PC1, PC2](images/topology.png)

Two 2911 routers share the LAN's gateway address with HSRP, so the PCs keep reaching the server when the active router's LAN link goes down.

**Section:** 3. IP Routing · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 3.4 (First hop redundancy status (HSRP and VRRP)).

**v1.1, last test day 2 February 2027:** 3.5 (First hop redundancy).

## What you learn

- Configure an HSRP group with a virtual IP, priority and preempt
- Read active and standby roles in `show standby brief`
- Fail over the gateway and watch the standby router take over

## Download

| File | What it is |
|---|---|
| [`hsrp-first-hop-redundancy-start.pkt`](hsrp-first-hop-redundancy-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`hsrp-first-hop-redundancy-solution.pkt`](hsrp-first-hop-redundancy-solution.pkt) | The finished lab |
| [`hsrp-first-hop-redundancy-broken.pkt`](hsrp-first-hop-redundancy-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20first%20hop%20redundancy%20with%20HSRP.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F1%20to%202960%20switch%20SW1%20G0%2F1%20and%20R2%20G0%2F1%20to%20SW1%20G0%2F2%2C%20LAN%20192.168.1.0%2F24%20with%20R1%20at%20.2%20and%20R2%20at%20.3.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20PC2%20on%20SW1%20F0%2F2%20at%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20HSRP%20group%201%20on%20R1%20G0%2F1%20and%20R2%20G0%2F1%20with%20the%20virtual%20address%20192.168.1.1%3A%20R1%20priority%20110%20with%20preempt%20is%20active%2C%20R2%20keeps%20the%20default%20priority%20100%20with%20preempt.%20R1%20G0%2F0%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F0%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20server%20SRV1%20on%20SW2%20F0%2F1%20at%20172.16.0.10%2C%20gateway%20172.16.0.1%20%28R3%29%2C%20running%20a%20web%20page.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20every%20interface%20with%20network%20statements.%20R2%20G0%2F1%20has%20OSPF%20cost%2010%2C%20so%20R3%20sends%20the%20return%20traffic%20through%20R1.%20The%20PCs%20must%20reach%20SRV1%20through%20R1%2C%20and%20through%20R2%20when%20R1%20G0%2F1%20is%20shut%20down.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=28-hsrp-first-hop-redundancy-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the LAN: R1 G0/1 192.168.1.2/24 and R2 G0/1 192.168.1.3/24. Give PC1 192.168.1.10 and PC2 192.168.1.11, both with the gateway 192.168.1.1.
2. On R1 and R2 G0/1, `standby 1 ip 192.168.1.1` and `standby 1 preempt`. On R1, `standby 1 priority 110`.
3. Address the uplinks: R1 G0/0 10.0.13.1/30 to R3 G0/0 .2, R2 G0/0 10.0.23.1/30 to R3 G0/1 .2. R3 G0/2 172.16.0.1/24 and SRV1 172.16.0.10 with gateway 172.16.0.1, its HTTP service on.
4. Run OSPF process 1 area 0 on every interface of R1, R2 and R3. On R2 G0/1, `ip ospf cost 10`, so R3 sends the return traffic through R1 while it is active.
5. Shut down R1 G0/1 and ping SRV1 from PC1 again.

## Check your work

1. On R1: `show standby brief`. Gig0/1 group 1, priority 110, P (preempt), state Active, standby 192.168.1.3, virtual IP 192.168.1.1.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC1, Desktop > Command Prompt: `tracert 172.16.0.10`. The first hop is 192.168.1.2 (R1).

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `interface g0/1` then `shutdown`. On PC1: `ping 172.16.0.10`. On R2: `show standby brief`. Then `no shutdown` on R1 G0/1. The first pings time out (six in our check, so run `ping` twice), then replies return, and R2 is Active. With preempt, R1 takes back the active role within about 40 seconds of `no shutdown`.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

   ![In Packet Tracer: Check your work 3](images/check-3c.png)

## Common exam traps

- HSRP's default priority is 100. On a tie the higher interface IP wins, here R2.
- A group number mismatch gives two active routers, one per group.

<details>
<summary>Hints</summary>

- Both routers need the same group number and virtual IP.
- The PCs use the virtual IP as the gateway, never a router's own address.
- Without preempt, a router with a higher priority does not take back the active role.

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
 ip address 10.0.13.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.2 255.255.255.0
 standby version 1
 standby 1 ip 192.168.1.1
 standby 1 priority 110
 standby 1 preempt
 no shutdown
!
router ospf 1
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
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
 ip address 10.0.23.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.3 255.255.255.0
 ip ospf cost 10
 standby version 1
 standby 1 ip 192.168.1.1
 standby 1 priority 100
 standby 1 preempt
 no shutdown
!
router ospf 1
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
!
end
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
!
interface GigabitEthernet0/0
 ip address 10.0.13.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 172.16.0.1 255.255.255.0
 no shutdown
!
router ospf 1
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 172.16.0.0 0.0.0.255 area 0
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
interface FastEthernet0/5
 switchport mode access
interface FastEthernet0/6
 switchport mode access
interface FastEthernet0/7
 switchport mode access
interface FastEthernet0/8
 switchport mode access
interface FastEthernet0/9
 switchport mode access
interface FastEthernet0/10
 switchport mode access
interface FastEthernet0/11
 switchport mode access
interface FastEthernet0/12
 switchport mode access
interface FastEthernet0/13
 switchport mode access
interface FastEthernet0/14
 switchport mode access
interface FastEthernet0/15
 switchport mode access
interface FastEthernet0/16
 switchport mode access
interface FastEthernet0/17
 switchport mode access
interface FastEthernet0/18
 switchport mode access
interface FastEthernet0/19
 switchport mode access
interface FastEthernet0/20
 switchport mode access
interface FastEthernet0/21
 switchport mode access
interface FastEthernet0/22
 switchport mode access
interface FastEthernet0/23
 switchport mode access
interface FastEthernet0/24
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
interface FastEthernet0/2
 switchport mode access
interface FastEthernet0/3
 switchport mode access
interface FastEthernet0/4
 switchport mode access
interface FastEthernet0/5
 switchport mode access
interface FastEthernet0/6
 switchport mode access
interface FastEthernet0/7
 switchport mode access
interface FastEthernet0/8
 switchport mode access
interface FastEthernet0/9
 switchport mode access
interface FastEthernet0/10
 switchport mode access
interface FastEthernet0/11
 switchport mode access
interface FastEthernet0/12
 switchport mode access
interface FastEthernet0/13
 switchport mode access
interface FastEthernet0/14
 switchport mode access
interface FastEthernet0/15
 switchport mode access
interface FastEthernet0/16
 switchport mode access
interface FastEthernet0/17
 switchport mode access
interface FastEthernet0/18
 switchport mode access
interface FastEthernet0/19
 switchport mode access
interface FastEthernet0/20
 switchport mode access
interface FastEthernet0/21
 switchport mode access
interface FastEthernet0/22
 switchport mode access
interface FastEthernet0/23
 switchport mode access
interface FastEthernet0/24
 switchport mode access
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `show standby brief` on R2 shows group 2, state Active, while R1 shows group 1 Active with no standby router. **Fix:** On R2 G0/1, `no standby 2` and `standby 1 ip 192.168.1.1` with `standby 1 preempt`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** On PC2, `ipconfig` shows the gateway 192.168.1.2. Shut down R1 G0/1 and PC2 loses SRV1 while PC1 does not (once fault 1 is fixed). **Fix:** On PC2, set the default gateway to 192.168.1.1.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/52-ospfv3-single-area-ipv6/) · [All CCNA labs](../../README.md) · [Next →](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20first%20hop%20redundancy%20with%20HSRP.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F1%20to%202960%20switch%20SW1%20G0%2F1%20and%20R2%20G0%2F1%20to%20SW1%20G0%2F2%2C%20LAN%20192.168.1.0%2F24%20with%20R1%20at%20.2%20and%20R2%20at%20.3.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20PC2%20on%20SW1%20F0%2F2%20at%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20HSRP%20group%201%20on%20R1%20G0%2F1%20and%20R2%20G0%2F1%20with%20the%20virtual%20address%20192.168.1.1%3A%20R1%20priority%20110%20with%20preempt%20is%20active%2C%20R2%20keeps%20the%20default%20priority%20100%20with%20preempt.%20R1%20G0%2F0%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F0%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20server%20SRV1%20on%20SW2%20F0%2F1%20at%20172.16.0.10%2C%20gateway%20172.16.0.1%20%28R3%29%2C%20running%20a%20web%20page.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20every%20interface%20with%20network%20statements.%20R2%20G0%2F1%20has%20OSPF%20cost%2010%2C%20so%20R3%20sends%20the%20return%20traffic%20through%20R1.%20The%20PCs%20must%20reach%20SRV1%20through%20R1%2C%20and%20through%20R2%20when%20R1%20G0%2F1%20is%20shut%20down.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=28-hsrp-first-hop-redundancy-bottom).
