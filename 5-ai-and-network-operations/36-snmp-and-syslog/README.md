# 36. SNMP and syslog: what the network tells you: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/36-snmp-y-syslog/) · [Português](../../pt/36-snmp-e-syslog/)

![Packet Tracer workspace of the lab: R1, SW1, SRV-LOG, PC-ADMIN](images/topology.png)

R1 and SW1 report every event to a syslog server, and a PC reads their details over SNMP.

**Section:** 5. AI, and Network Operations and Management · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 5.4 (SNMP), 5.6 (Syslog messages).

**v1.1, last test day 2 February 2027:** 4.4 (SNMP), 4.5 (Syslog).

## What you learn

- Send log messages to a server with a timestamp
- Open a device to SNMP with a read and a write community
- Know what each tool is for: syslog pushes events, SNMP answers questions

## Download

| File | What it is |
|---|---|
| [`snmp-and-syslog-start.pkt`](snmp-and-syslog-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`snmp-and-syslog-solution.pkt`](snmp-and-syslog-solution.pkt) | The finished lab |
| [`snmp-and-syslog-broken.pkt`](snmp-and-syslog-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20SNMP%20and%20syslog.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV-LOG%20and%20a%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV-LOG%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20Loopback0%20is%2010.1.1.1%2F32.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1.%20SRV-LOG%20is%20192.168.1.10%20and%20PC-ADMIN%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV-LOG%20runs%20the%20syslog%20service.%20R1%20and%20SW1%20send%20their%20log%20messages%20to%20192.168.1.10%20with%20logging%20trap%20debugging%2C%20and%20stamp%20them%20with%20service%20timestamps%20log%20datetime%20msec.%20R1%20and%20SW1%20have%20the%20SNMP%20read-only%20community%20NetRead%20and%20the%20read-write%20community%20NetWrite.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=36-snmp-and-syslog-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV-LOG | Server-PT | Server |
| PC-ADMIN | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the LAN 192.168.1.0/24: R1 G0/0 .1, SW1 interface Vlan1 .2 with `ip default-gateway 192.168.1.1`, SRV-LOG .10 and PC-ADMIN .11, both hosts with the gateway 192.168.1.1. Give R1 Loopback0 10.1.1.1/32.
2. On SRV-LOG, Services > SYSLOG, check that the service is On.
3. On R1 and SW1, `service timestamps log datetime msec`, `logging host 192.168.1.10` and `logging trap debugging`.
4. On R1 and SW1, `snmp-server community NetRead ro` and `snmp-server community NetWrite rw`.
5. On R1, shut Loopback0 and bring it back up, then look at SRV-LOG.
6. On PC-ADMIN, Desktop > MIB Browser, ask R1 for its name: address 192.168.1.1, Advanced with the read community NetRead, OID `.1.3.6.1.2.1.1.5.0`, operation Get, GO.

## Check your work

1. On R1: `interface loopback0`, `shutdown`, then `no shutdown`. On SRV-LOG, Services > SYSLOG. Messages from 192.168.1.1 that Loopback0 changed state, each with its time.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On R1: `show logging`. Trap logging at level debugging, sent to 192.168.1.10.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

## Common exam traps

- Syslog severity runs from 0 (emergency) to 7 (debugging). `logging trap` sends that level and every lower number.
- A read-only community can Get but not Set. SNMPv2c sends it in clear text.

<details>
<summary>Hints</summary>

- In the MIB Browser, the communities are behind the Advanced button.
- The OID ending in 1.5.0 is sysName, the hostname.
- Any interface change makes a syslog message, so Loopback0 is a safe one to test with.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
service timestamps log datetime msec
!
interface Loopback0
 ip address 10.1.1.1 255.255.255.255
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
logging host 192.168.1.10
logging trap debugging
!
snmp-server community NetRead RO
snmp-server community NetWrite RW
!
end
```

**SW1**

```
hostname SW1
service timestamps log datetime msec
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
logging host 192.168.1.10
logging trap debugging
!
snmp-server community NetRead RO
snmp-server community NetWrite RW
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** Shut and reopen R1's Loopback0: nothing from 192.168.1.1 reaches SRV-LOG. R1's console says Logging to host 192.168.1.100. **Fix:** On R1, `no logging host 192.168.1.100` and `logging host 192.168.1.10`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** SW1 does not have the read community NetRead. `show running-config | include snmp` on SW1 lists NetRaed. **Fix:** On SW1, `no snmp-server community NetRaed` and `snmp-server community NetRead ro`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/49-project-bank-head-office-branches/) · [All CCNA labs](../../README.md) · [Next →](../../5-ai-and-network-operations/50-network-controller-sdn/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20SNMP%20and%20syslog.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV-LOG%20and%20a%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV-LOG%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20Loopback0%20is%2010.1.1.1%2F32.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1.%20SRV-LOG%20is%20192.168.1.10%20and%20PC-ADMIN%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV-LOG%20runs%20the%20syslog%20service.%20R1%20and%20SW1%20send%20their%20log%20messages%20to%20192.168.1.10%20with%20logging%20trap%20debugging%2C%20and%20stamp%20them%20with%20service%20timestamps%20log%20datetime%20msec.%20R1%20and%20SW1%20have%20the%20SNMP%20read-only%20community%20NetRead%20and%20the%20read-write%20community%20NetWrite.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=36-snmp-and-syslog-bottom).
