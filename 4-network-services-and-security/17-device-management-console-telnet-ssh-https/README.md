# 17. Managing devices: console, Telnet and SSH: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/17-gestion-de-equipos-consola-telnet-ssh/) · [Português](../../pt/17-gerencia-de-equipamentos-console-telnet-ssh/)

![Packet Tracer workspace of the lab: R1, S1, PC-ADMIN](images/topology.png)

A 1941 router and a 2960 switch managed from an admin PC: a console password, SSH only on the router, Telnet and SSH on the switch.

**Section:** 4. Network Services and Security · **Level:** ⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 4.1 (Local usernames and AAA (TACACS+ and RADIUS)).

**v1.1, last test day 2 February 2027:** 2.8 (Device management access), 4.8 (SSH remote access).

## What you learn

- Protect the console line with a password and a timeout
- Set up SSH version 2 with a local user and RSA keys
- Choose which remote protocols each device accepts with `transport input`

## Download

| File | What it is |
|---|---|
| [`device-management-console-telnet-ssh-https-start.pkt`](device-management-console-telnet-ssh-https-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`device-management-console-telnet-ssh-https-solution.pkt`](device-management-console-telnet-ssh-https-solution.pkt) | The finished lab |
| [`device-management-console-telnet-ssh-https-broken.pkt`](device-management-console-telnet-ssh-https-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20device%20management%20lab%20with%20console%2C%20Telnet%20and%20SSH.%20One%201941%20router%20R1%2C%20one%202960%20switch%20S1%20and%20one%20admin%20PC%20PC-ADMIN.%20R1%20G0%2F0%20%28192.168.99.1%2F24%29%20to%20S1%20G0%2F1%2C%20PC-ADMIN%20%28192.168.99.10%2C%20gateway%20192.168.99.1%29%20on%20S1%20F0%2F1%2C%20S1%20G0%2F1%20and%20F0%2F1%20in%20VLAN%2099%20MGMT%2C%20S1%20interface%20Vlan99%20192.168.99.2%20with%20ip%20default-gateway%20192.168.99.1.%20On%20both%20devices%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20local%20user%20admin%20secret%20Admin123%2C%20enable%20secret%20Enable123%2C%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20R1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20ssh%20only.%20S1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20telnet%20ssh.%20PC-ADMIN%20reaches%20R1%20by%20SSH%20and%20S1%20by%20Telnet%20and%20SSH.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=17-device-management-console-telnet-ssh-https-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 1941 | Router |
| S1 | 2960-24TT | Switch |
| PC-ADMIN | PC-PT | PC |

## Tasks

Open the start file and:

1. Put S1 G0/1 and F0/1 in VLAN 99 MGMT. Give S1 interface Vlan99 192.168.99.2 and `ip default-gateway 192.168.99.1`, R1 G0/0 192.168.99.1, PC-ADMIN 192.168.99.10/24 with gateway 192.168.99.1.
2. On both devices: `ip domain-name netlab.local`, `crypto key generate rsa` with 1024 bits, `ip ssh version 2`.
3. On both devices: `username admin secret Admin123` and `enable secret Enable123`.
4. On the console line: `password Console123`, `login` and `exec-timeout 5 0`.
5. On R1's VTY lines: `login local` and `transport input ssh`. On S1's: `login local` and `transport input telnet ssh`.
6. From PC-ADMIN, log in to R1 by SSH and to S1 by Telnet and by SSH.

## Check your work

1. On PC-ADMIN, Desktop > Command Prompt: `telnet 192.168.99.1`, then `telnet 192.168.99.2`. R1 closes the Telnet connection. S1 asks for a username.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC-ADMIN: `ssh -l admin 192.168.99.1`. R1 answers SSH and asks for the password.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

## Common exam traps

- `login` uses the line password, `login local` uses the usernames. A VTY line with `login` and no password refuses everyone.
- SSH version 2 needs a key of at least 768 bits.

<details>
<summary>Hints</summary>

- `crypto key generate rsa` needs a hostname and a domain name first.
- SSH from a PC in Packet Tracer is `ssh -l <user> <address>`.
- The switch needs its Vlan99 interface up and in the same VLAN as the PC to be reached at all.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c1900 technology-package securityk9
!
hostname R1
enable secret Enable123
ip domain-name netlab.local
username admin secret Admin123
ip ssh version 2
interface GigabitEthernet0/0
 ip address 192.168.99.1 255.255.255.0
 no shutdown
line con 0
 password Console123
 login
 exec-timeout 5 0
line vty 0 4
 login local
 transport input ssh
```

**S1**

```
hostname S1
enable secret Enable123
ip domain-name netlab.local
username admin secret Admin123
ip ssh version 2
vlan 99
 name MGMT
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 99
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 99
interface Vlan99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.99.1
line con 0
 password Console123
 login
 exec-timeout 5 0
line vty 0 4
 login local
 transport input telnet ssh
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `ssh -l admin 192.168.99.1` from PC-ADMIN is refused, while `telnet 192.168.99.1` asks for a username. **Fix:** On R1 `line vty 0 4`, `transport input ssh` (it was telnet).

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC-ADMIN cannot ping 192.168.99.2 or log in to S1, but it pings R1. **Fix:** On S1 interface Vlan99, `no shutdown`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/40-local-passwords-enable-secret/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20device%20management%20lab%20with%20console%2C%20Telnet%20and%20SSH.%20One%201941%20router%20R1%2C%20one%202960%20switch%20S1%20and%20one%20admin%20PC%20PC-ADMIN.%20R1%20G0%2F0%20%28192.168.99.1%2F24%29%20to%20S1%20G0%2F1%2C%20PC-ADMIN%20%28192.168.99.10%2C%20gateway%20192.168.99.1%29%20on%20S1%20F0%2F1%2C%20S1%20G0%2F1%20and%20F0%2F1%20in%20VLAN%2099%20MGMT%2C%20S1%20interface%20Vlan99%20192.168.99.2%20with%20ip%20default-gateway%20192.168.99.1.%20On%20both%20devices%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20local%20user%20admin%20secret%20Admin123%2C%20enable%20secret%20Enable123%2C%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20R1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20ssh%20only.%20S1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20telnet%20ssh.%20PC-ADMIN%20reaches%20R1%20by%20SSH%20and%20S1%20by%20Telnet%20and%20SSH.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=17-device-management-console-telnet-ssh-https-bottom).
