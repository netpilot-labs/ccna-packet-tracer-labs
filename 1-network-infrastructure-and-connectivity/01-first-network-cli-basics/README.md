# 1. Your first network: cabling, CLI basics and ping: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/01-primera-red-cableado-cli-basica-ping/) · [Português](../../pt/01-primeira-rede-cabeamento-cli-basica-ping/)

![Packet Tracer workspace of the lab: R1, SW1, PC1, PC2](images/topology.png)

A router, a switch and two PCs: the first network every CCNA learner builds, configured from the CLI.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐ · **Time:** about 20 minutes

**CCNA 200-301 v2.0:** 1.3 (IPv4 addressing and subnetting), 2.4 (Layer 2 and layer 3 connectivity with show, ping and traceroute).

**v1.1, last test day 2 February 2027:** 1.1 (Network components), 1.6 (IPv4 addressing and subnetting).

## What you learn

- Move between user, privileged and configuration modes on IOS
- Set a hostname, a banner and an interface address
- Give a switch a management address and prove the LAN with ping

## Download

| File | What it is |
|---|---|
| [`first-network-cli-basics-start.pkt`](first-network-cli-basics-start.pkt) | Devices placed and cabled, nothing configured: do the tasks here |
| [`first-network-cli-basics-solution.pkt`](first-network-cli-basics-solution.pkt) | The finished lab |
| [`first-network-cli-basics-broken.pkt`](first-network-cli-basics-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20first%20network%20with%20CLI%20basics.%20One%202911%20router%20R1%20and%20one%202960%20switch%20SW1%2C%20with%20R1%20G0%2F0%20cabled%20to%20SW1%20G0%2F1.%20Two%20PCs%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20The%20LAN%20is%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%20with%20the%20description%20LAN%2C%20PC1%20is%20192.168.1.10%20and%20PC2%20is%20192.168.1.11%2C%20both%20with%20the%20default%20gateway%20192.168.1.1.%20SW1%20has%20the%20management%20address%20192.168.1.2%20on%20VLAN%201%20and%20the%20default%20gateway%20192.168.1.1.%20Both%20devices%20have%20a%20hostname%2C%20a%20banner%20motd%20that%20says%20Authorized%20access%20only%2C%20and%20no%20ip%20domain-lookup.%20Every%20device%20must%20ping%20every%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=01-first-network-cli-basics-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Video

[CCNA v2.0 Lesson 1: Your First Network in Cisco Packet Tracer](https://www.youtube.com/watch?v=GuphW3SNTno) builds this lab step by step, from the start file to the saved configs.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. On R1 and SW1, set the hostname, `no ip domain-lookup` and a `banner motd` that says Authorized access only.
2. On R1 G0/0, set 192.168.1.1/24, the description LAN and `no shutdown`.
3. On SW1, give interface VLAN 1 the address 192.168.1.2/24, bring it up and set `ip default-gateway 192.168.1.1`.
4. Give PC1 192.168.1.10/24 and PC2 192.168.1.11/24, both with the gateway 192.168.1.1.
5. Ping every device from PC1, then save the configs with `copy running-config startup-config`.

## Check your work

1. On PC1, Desktop > Command Prompt: `ping 192.168.1.1` and `ping 192.168.1.11`. Replies from R1 and PC2.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On SW1: `ping 192.168.1.1`. Success rate 80 or 100 percent (the first packet can drop on ARP).

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show ip interface brief`. G0/0 up/up with 192.168.1.1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- `ip default-gateway` is for a switch that does not route. A router never needs it.
- `show ip interface brief` lists administratively down for a shut interface and down for a missing cable: two different fixes.

<details>
<summary>Hints</summary>

- Router interfaces are shut down until you type `no shutdown`. Switch ports are up by default.
- A switch's own address lives on interface VLAN 1, not on a port.
- `no ip domain-lookup` stops a mistyped command from hanging while IOS looks it up as a host name.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
no ip domain-lookup
banner motd ^Authorized access only^
!
interface GigabitEthernet0/0
 description LAN
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
no ip domain-lookup
banner motd ^Authorized access only^
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** No PC can ping 192.168.1.1, and R1 `show ip interface brief` lists G0/0 administratively down. **Fix:** On R1 G0/0, `no shutdown`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC2 cannot ping anything on the LAN. **Fix:** Give PC2 the address 192.168.1.11 (it was 192.168.2.11, another subnet).

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[All CCNA labs](../../README.md) · [Next →](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20first%20network%20with%20CLI%20basics.%20One%202911%20router%20R1%20and%20one%202960%20switch%20SW1%2C%20with%20R1%20G0%2F0%20cabled%20to%20SW1%20G0%2F1.%20Two%20PCs%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20The%20LAN%20is%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%20with%20the%20description%20LAN%2C%20PC1%20is%20192.168.1.10%20and%20PC2%20is%20192.168.1.11%2C%20both%20with%20the%20default%20gateway%20192.168.1.1.%20SW1%20has%20the%20management%20address%20192.168.1.2%20on%20VLAN%201%20and%20the%20default%20gateway%20192.168.1.1.%20Both%20devices%20have%20a%20hostname%2C%20a%20banner%20motd%20that%20says%20Authorized%20access%20only%2C%20and%20no%20ip%20domain-lookup.%20Every%20device%20must%20ping%20every%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=01-first-network-cli-basics-bottom).
