# 37. QoS: classify and mark voice traffic: Cisco Packet Tracer lab (.pkt)

English · [Español](../../es/37-qos-clasificacion-y-marcado/) · [Português](../../pt/37-qos-classificacao-e-marcacao/)

![Packet Tracer workspace of the lab: R1, R2, SW1, SW2, SRV1, PC-DATA, PC-VOICE](images/topology.png)

R1 sorts traffic into voice and web, marks each with its own DSCP value and gives voice the priority queue on the link to R2. PC-VOICE stands in for an IP phone, so you can send voice-class traffic with a ping.

**Section:** Foundations · **Level:** ⭐⭐⭐ · **Time:** about 40 minutes

**CCNA 200-301 v2.0:** Not named in the v2.0 topics: still the base under them.

**v1.1, last test day 2 February 2027:** 4.7 (QoS per-hop behavior).

## What you learn

- Classify traffic with an access list and with `match protocol`
- Mark it with DSCP in a policy map
- Read the counters in `show policy-map interface`

## Download

| File | What it is |
|---|---|
| [`qos-classification-marking-start.pkt`](qos-classification-marking-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`qos-classification-marking-solution.pkt`](qos-classification-marking-solution.pkt) | The finished lab |
| [`qos-classification-marking-broken.pkt`](qos-classification-marking-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20QoS%20classification%20and%20marking.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20two%20PCs%20PC-DATA%20and%20PC-VOICE%2C%20and%20a%20server%20SRV1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC-DATA%20on%20SW1%20F0%2F1.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC-VOICE%20on%20SW2%20F0%2F1.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SRV1.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20PC-DATA%20is%20192.168.10.11%20with%20the%20gateway%20192.168.10.1.%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20PC-VOICE%20is%20192.168.20.11%20with%20the%20gateway%20192.168.20.1.%20R1%20G0%2F2%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20G0%2F1%20is%20192.168.30.1%2F24%20and%20SRV1%20is%20192.168.30.10%20with%20the%20gateway%20192.168.30.1%20and%20its%20web%20service%20on.%20R1%20has%20a%20default%20route%20to%2010.0.12.2%20and%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20On%20R1%2C%20extended%20access%20list%20101%20permits%20ip%20from%20192.168.20.0%200.0.0.255%20to%20any.%20Class%20map%20VOICE%20%28match-all%29%20matches%20access%20group%20101%2C%20and%20class%20map%20WEB%20%28match-all%29%20matches%20protocol%20http.%20Policy%20map%20MARK-OUT%20sets%20ip%20dscp%20ef%20and%20priority%201000%20in%20class%20VOICE%2C%20and%20sets%20ip%20dscp%20af31%20and%20bandwidth%202000%20in%20class%20WEB.%20The%20service%20policy%20MARK-OUT%20is%20applied%20outbound%20on%20R1%20G0%2F2.%20No%20other%20QoS.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=37-qos-classification-marking-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC-DATA | PC-PT | PC |
| PC-VOICE | PC-PT | PC |

## Tasks

Open the start file and:

1. Address R1: G0/0 192.168.10.1/24, G0/1 192.168.20.1/24 and G0/2 10.0.12.1/30. Address R2: G0/0 10.0.12.2/30 and G0/1 192.168.30.1/24. PC-DATA is 192.168.10.11, PC-VOICE 192.168.20.11 and SRV1 192.168.30.10, each with the .1 of its network as the gateway.
2. On R1, `ip route 0.0.0.0 0.0.0.0 10.0.12.2`. On R2, `ip route 0.0.0.0 0.0.0.0 10.0.12.1`.
3. On R1, `access-list 101 permit ip 192.168.20.0 0.0.0.255 any`. Then `class-map match-all VOICE` with `match access-group 101`, and `class-map match-all WEB` with `match protocol http`.
4. On R1, `policy-map MARK-OUT`: class VOICE with `set ip dscp ef` and `priority 1000`, class WEB with `set ip dscp af31` and `bandwidth 2000`.
5. On R1 G0/2, `service-policy output MARK-OUT`.

## Check your work

1. On PC-VOICE, Desktop > Command Prompt: `ping 192.168.30.10`. Then on R1: `show policy-map interface g0/2`. Class VOICE counts packets and sets dscp ef. The first one or two pings can time out.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On PC-DATA, Desktop > Web Browser: `http://192.168.30.10`. Then `show policy-map interface g0/2` again on R1. Class WEB counts packets and sets dscp af31.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

   ![In Packet Tracer: Check your work 2](images/check-2b.png)

3. In Simulation mode, ping SRV1 from PC-VOICE again and open the packet at R2, Inbound PDU Details. The IP header shows DSCP:0x2e. That is 46 in decimal, the value called EF.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- EF is DSCP 46 and is for voice. In AF31, the 3 is the class and the 1 is the drop preference.
- `priority` gives a class low delay and a limit. `bandwidth` gives it a guaranteed share.

<details>
<summary>Hints</summary>

- The order is class map, policy map, service policy: sort, act, apply.
- Traffic no class matches lands in class-default, unmarked.
- A counter at zero means the class never matched: look at the access list first.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
access-list 101 permit ip 192.168.20.0 0.0.0.255 any
!
class-map match-all VOICE
 match access-group 101
class-map match-all WEB
 match protocol http
!
policy-map MARK-OUT
 class VOICE
  set ip dscp ef
  priority 1000
 class WEB
  set ip dscp af31
  bandwidth 2000
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.12.1 255.255.255.252
 service-policy output MARK-OUT
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.2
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
 ip address 192.168.30.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.1
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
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
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** Pings from PC-VOICE work, but class VOICE stays at 0 packets and class-default counts them. `show access-lists` on R1 permits 192.168.200.0. **Fix:** On R1, `no access-list 101` and `access-list 101 permit ip 192.168.20.0 0.0.0.255 any`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** Open SRV1's web page from PC-DATA: `show policy-map interface g0/2` on R1 shows class WEB setting dscp af11. **Fix:** On R1, `policy-map MARK-OUT`, `class WEB`, `no set ip dscp af11` and `set ip dscp af31`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../foundations/32-ntp-client-server/) · [All CCNA labs](../../README.md) · [Next →](../../foundations/38-tftp-ftp-config-backup/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20QoS%20classification%20and%20marking.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20two%20PCs%20PC-DATA%20and%20PC-VOICE%2C%20and%20a%20server%20SRV1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC-DATA%20on%20SW1%20F0%2F1.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC-VOICE%20on%20SW2%20F0%2F1.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SRV1.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20PC-DATA%20is%20192.168.10.11%20with%20the%20gateway%20192.168.10.1.%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20PC-VOICE%20is%20192.168.20.11%20with%20the%20gateway%20192.168.20.1.%20R1%20G0%2F2%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20G0%2F1%20is%20192.168.30.1%2F24%20and%20SRV1%20is%20192.168.30.10%20with%20the%20gateway%20192.168.30.1%20and%20its%20web%20service%20on.%20R1%20has%20a%20default%20route%20to%2010.0.12.2%20and%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20On%20R1%2C%20extended%20access%20list%20101%20permits%20ip%20from%20192.168.20.0%200.0.0.255%20to%20any.%20Class%20map%20VOICE%20%28match-all%29%20matches%20access%20group%20101%2C%20and%20class%20map%20WEB%20%28match-all%29%20matches%20protocol%20http.%20Policy%20map%20MARK-OUT%20sets%20ip%20dscp%20ef%20and%20priority%201000%20in%20class%20VOICE%2C%20and%20sets%20ip%20dscp%20af31%20and%20bandwidth%202000%20in%20class%20WEB.%20The%20service%20policy%20MARK-OUT%20is%20applied%20outbound%20on%20R1%20G0%2F2.%20No%20other%20QoS.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=37-qos-classification-marking-bottom).
