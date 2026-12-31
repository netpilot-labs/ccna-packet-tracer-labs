# 43. Port security: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/43-port-security-seguridad-de-puertos/) · [Português](../../pt/43-port-security-seguranca-de-portas/)

![Packet Tracer workspace of the lab: SW1, SRV1, PC1, PC2, PC3, PC4, HUB1](images/topology.png)

One 2960 switch limits who can plug in: sticky MAC addresses on three ports, each with a different violation mode, one of them behind a hub.

**Section:** 4. Network Services and Security · **Level:** ⭐ · **Time:** about 25 minutes

**CCNA 200-301 v2.0:** 4.7.e (Port security).

**v1.1, last test day 2 February 2027:** 5.7 (Layer 2 security).

## What you learn

- Turn on port security and set the maximum number of MAC addresses
- Learn addresses with sticky and find them in the running config
- Tell the violation modes shutdown, restrict and protect apart

## Download

| File | What it is |
|---|---|
| [`port-security-start.pkt`](port-security-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`port-security-solution.pkt`](port-security-solution.pkt) | The finished lab |
| [`port-security-broken.pkt`](port-security-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20switch%20port%20security.%20One%202960%20switch%20SW1%2C%20one%20hub%20HUB1%2C%20one%20server%20SRV1%20and%20four%20PCs%20PC1%2C%20PC2%2C%20PC3%20and%20PC4.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20HUB1%20port%200%20to%20SW1%20F0%2F3%2C%20PC3%20on%20HUB1%20port%201%2C%20PC4%20on%20HUB1%20port%202%20and%20SRV1%20on%20SW1%20F0%2F24.%20One%20LAN%20in%20VLAN%201%2C%20192.168.1.0%2F24%3A%20PC1%20is%20.11%2C%20PC2%20.12%2C%20PC3%20.13%2C%20PC4%20.14%20and%20SRV1%20.10%2C%20with%20no%20gateway.%20SW1%20F0%2F1%2C%20F0%2F2%20and%20F0%2F3%20are%20access%20ports%20with%20port%20security%20on%20and%20sticky%20MAC%20learning%3A%20F0%2F1%20maximum%201%20with%20violation%20shutdown%2C%20F0%2F2%20maximum%201%20with%20violation%20restrict%2C%20F0%2F3%20maximum%202%20with%20violation%20protect.%20Leave%20every%20sticky%20MAC%20address%20to%20be%20learned%2C%20write%20none%20in%20the%20config.%20F0%2F24%20is%20an%20access%20port%20without%20port%20security.%20Every%20PC%20pings%20SRV1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=43-port-security-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| HUB1 | Hub-PT | Hub |

## Tasks

Open the start file and:

1. Address the LAN 192.168.1.0/24, no gateway needed: SRV1 .10, PC1 .11, PC2 .12, PC3 .13 and PC4 .14.
2. On SW1 F0/1, F0/2 and F0/3, `switchport mode access`, then `switchport port-security` and `switchport port-security mac-address sticky`.
3. F0/1: `switchport port-security maximum 1` and `switchport port-security violation shutdown`.
4. F0/2: `switchport port-security maximum 1` and `switchport port-security violation restrict`.
5. F0/3 leads to HUB1 with two PCs: `switchport port-security maximum 2` and `switchport port-security violation protect`.
6. Ping SRV1 from every PC so SW1 learns the four addresses.

## Check your work

1. On each PC, Desktop > Command Prompt: `ping 192.168.1.10`. Then on SW1: `show port-security`. Replies on all four PCs. Fa0/1 1 of 1 with Shutdown, Fa0/2 1 of 1 with Restrict, Fa0/3 2 of 2 with Protect.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On SW1: `show port-security address`. Four SecureSticky addresses: one on Fa0/1, one on Fa0/2 and two on Fa0/3.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1, Config > FastEthernet0, change the last digit of the MAC address and ping 192.168.1.10. On SW1: `show port-security interface f0/1`. The ping fails and Fa0/1 is Secure-shutdown with a violation count of 1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- The other `switchport port-security` lines do nothing until the plain `switchport port-security` is there.
- Shutdown disables the port. Restrict drops the frames and counts them. Protect drops them and counts nothing.

<details>
<summary>Hints</summary>

- The port must be an access port before SW1 accepts port security.
- A hub passes every MAC address behind it to one switch port.
- To bring Fa0/1 back, restore the MAC address, then `shutdown` and `no shutdown` on the port.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
!
interface FastEthernet0/3
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect
 switchport port-security mac-address sticky
!
interface FastEthernet0/24
 switchport mode access
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `show port-security` on SW1 does not list Fa0/1, though its sticky and maximum lines are in the running config. **Fix:** On SW1 F0/1, `switchport port-security`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC2 cannot ping SRV1, and the violation count in `show port-security interface f0/2` goes up with each try. **Fix:** On SW1 F0/2, `no switchport port-security mac-address 0001.0001.0001` and `switchport port-security mac-address sticky`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

3. **Symptom:** Only one of PC3 and PC4 can ping SRV1. `show port-security` gives Fa0/3 a maximum of 1. **Fix:** On SW1 F0/3, `switchport port-security maximum 2`.

   ![Symptom 3](images/fault-3.png)

   ![Symptom 3](images/fault-3b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/42-extended-acl/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/44-dhcp-snooping/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20switch%20port%20security.%20One%202960%20switch%20SW1%2C%20one%20hub%20HUB1%2C%20one%20server%20SRV1%20and%20four%20PCs%20PC1%2C%20PC2%2C%20PC3%20and%20PC4.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20HUB1%20port%200%20to%20SW1%20F0%2F3%2C%20PC3%20on%20HUB1%20port%201%2C%20PC4%20on%20HUB1%20port%202%20and%20SRV1%20on%20SW1%20F0%2F24.%20One%20LAN%20in%20VLAN%201%2C%20192.168.1.0%2F24%3A%20PC1%20is%20.11%2C%20PC2%20.12%2C%20PC3%20.13%2C%20PC4%20.14%20and%20SRV1%20.10%2C%20with%20no%20gateway.%20SW1%20F0%2F1%2C%20F0%2F2%20and%20F0%2F3%20are%20access%20ports%20with%20port%20security%20on%20and%20sticky%20MAC%20learning%3A%20F0%2F1%20maximum%201%20with%20violation%20shutdown%2C%20F0%2F2%20maximum%201%20with%20violation%20restrict%2C%20F0%2F3%20maximum%202%20with%20violation%20protect.%20Leave%20every%20sticky%20MAC%20address%20to%20be%20learned%2C%20write%20none%20in%20the%20config.%20F0%2F24%20is%20an%20access%20port%20without%20port%20security.%20Every%20PC%20pings%20SRV1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=43-port-security-bottom).
