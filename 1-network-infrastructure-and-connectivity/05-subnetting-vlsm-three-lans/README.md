# 5. Subnetting with VLSM: one block split across three LANs: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/05-subneteo-vlsm-tres-lans/) · [Português](../../pt/05-sub-redes-vlsm-tres-lans/)

![Packet Tracer workspace of the lab: R1, SW-A, SW-B, SW-C, PC-A, PC-B, PC-C](images/topology.png)

One /24 split three ways with VLSM, biggest LAN first: 100, 50 and 20 hosts on one router.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 1.3 (IPv4 addressing and subnetting).

**v1.1, last test day 2 February 2027:** 1.6 (IPv4 addressing and subnetting).

## What you learn

- Size a subnet from a host count and give the biggest LAN the first block
- Find the first usable, last usable and broadcast address of /25, /26 and /27
- Prove the plan with pings across the router

## Download

| File | What it is |
|---|---|
| [`subnetting-vlsm-three-lans-start.pkt`](subnetting-vlsm-three-lans-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`subnetting-vlsm-three-lans-solution.pkt`](subnetting-vlsm-three-lans-solution.pkt) | The finished lab |
| [`subnetting-vlsm-three-lans-broken.pkt`](subnetting-vlsm-three-lans-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLSM%20subnetting%20lab.%20Split%20192.168.10.0%2F24%20for%20three%20LANs%20on%20one%202911%20router%20R1%3A%20LAN-A%20for%20100%20hosts%20is%20192.168.10.0%2F25%20on%20R1%20G0%2F0%2C%20LAN-B%20for%2050%20hosts%20is%20192.168.10.128%2F26%20on%20R1%20G0%2F1%2C%20LAN-C%20for%2020%20hosts%20is%20192.168.10.192%2F27%20on%20R1%20G0%2F2.%20R1%20takes%20the%20first%20usable%20address%20of%20each%20subnet.%20Each%20LAN%20has%20a%202960%20switch%20%28SW-A%2C%20SW-B%2C%20SW-C%29%20cabled%20from%20its%20R1%20port%20to%20the%20switch%20G0%2F1%2C%20and%20one%20PC%20on%20the%20switch%20F0%2F1%20%28PC-A%2C%20PC-B%2C%20PC-C%29%20with%20the%20last%20usable%20address%20of%20its%20subnet%20and%20R1%20as%20the%20default%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=05-subnetting-vlsm-three-lans-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| SW-C | 2960-24TT | Switch |
| PC-A | PC-PT | PC |
| PC-B | PC-PT | PC |
| PC-C | PC-PT | PC |

## Tasks

Open the start file and:

1. Work out the plan: LAN-A /25, LAN-B /26, LAN-C /27, in that order from 192.168.10.0.
2. On R1, give G0/0, G0/1 and G0/2 the first usable address of LAN-A, LAN-B and LAN-C and bring them up.
3. Give PC-A 192.168.10.126/25, PC-B 192.168.10.190/26 and PC-C 192.168.10.222/27, each with R1's address in its LAN as the gateway.
4. Ping between all three PCs.

## Check your work

1. On PC-A, Desktop > Command Prompt: `ping 192.168.10.190` and `ping 192.168.10.222`. Replies from PC-B and PC-C.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R1: `show ip interface brief`. G0/0 192.168.10.1, G0/1 192.168.10.129, G0/2 192.168.10.193, all up/up.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show ip route connected`. 192.168.10.0/25, 192.168.10.128/26 and 192.168.10.192/27 directly connected.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- Assign the biggest subnet first, or the blocks overlap.
- The mask must match on the router and on the host: a host with a smaller subnet than its router can lose its gateway.

<details>
<summary>Hints</summary>

- 100 hosts need 7 host bits (126 usable), 50 need 6 (62), 20 need 5 (30).
- A /26 starting at .128 ends at .191, so its last usable host is .190.
- A /27 starting at .192 ends at .223.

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
 description LAN-A 192.168.10.0/25
 ip address 192.168.10.1 255.255.255.128
 no shutdown
!
interface GigabitEthernet0/1
 description LAN-B 192.168.10.128/26
 ip address 192.168.10.129 255.255.255.192
 no shutdown
!
interface GigabitEthernet0/2
 description LAN-C 192.168.10.192/27
 ip address 192.168.10.193 255.255.255.224
 no shutdown
!
end
```

**SW-A**

```
hostname SW-A
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW-B**

```
hostname SW-B
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW-C**

```
hostname SW-C
!
interface FastEthernet0/1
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

1. **Symptom:** PC-B cannot ping PC-A or PC-C, but R1 can ping PC-B. **Fix:** Set PC-B's gateway to 192.168.10.129 (it was 192.168.10.190, its own address).

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC-C cannot ping anything outside its LAN. **Fix:** Set PC-C's mask to 255.255.255.224 (it was /28, which leaves the gateway .193 outside its subnet).

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/) · [All CCNA labs](../../README.md) · [Next →](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLSM%20subnetting%20lab.%20Split%20192.168.10.0%2F24%20for%20three%20LANs%20on%20one%202911%20router%20R1%3A%20LAN-A%20for%20100%20hosts%20is%20192.168.10.0%2F25%20on%20R1%20G0%2F0%2C%20LAN-B%20for%2050%20hosts%20is%20192.168.10.128%2F26%20on%20R1%20G0%2F1%2C%20LAN-C%20for%2020%20hosts%20is%20192.168.10.192%2F27%20on%20R1%20G0%2F2.%20R1%20takes%20the%20first%20usable%20address%20of%20each%20subnet.%20Each%20LAN%20has%20a%202960%20switch%20%28SW-A%2C%20SW-B%2C%20SW-C%29%20cabled%20from%20its%20R1%20port%20to%20the%20switch%20G0%2F1%2C%20and%20one%20PC%20on%20the%20switch%20F0%2F1%20%28PC-A%2C%20PC-B%2C%20PC-C%29%20with%20the%20last%20usable%20address%20of%20its%20subnet%20and%20R1%20as%20the%20default%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=05-subnetting-vlsm-three-lans-bottom).
