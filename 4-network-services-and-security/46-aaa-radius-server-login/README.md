# 46. AAA: logins checked by a RADIUS server: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/46-aaa-login-servidor-radius/) · [Português](../../pt/46-aaa-login-servidor-radius/)

![Packet Tracer workspace of the lab: R1, R2, SW1, SRV-AAA, PC-ADMIN](images/topology.png)

Two 2911 routers ask one RADIUS server who may log in, and fall back to a local user only when the server does not answer.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 4.1 (Local usernames and AAA (TACACS+ and RADIUS)).

**v1.1, last test day 2 February 2027:** 2.8 (Device management access), 5.8 (AAA).

## What you learn

- Turn on AAA and point a router at a RADIUS server
- Build login method lists with a local fallback
- Compare RADIUS with TACACS+ for device logins

## Download

| File | What it is |
|---|---|
| [`aaa-radius-server-login-start.pkt`](aaa-radius-server-login-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`aaa-radius-server-login-solution.pkt`](aaa-radius-server-login-solution.pkt) | The finished lab |
| [`aaa-radius-server-login-broken.pkt`](aaa-radius-server-login-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20AAA%20logins%20checked%20by%20a%20RADIUS%20server.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20one%20server%20SRV-AAA%20and%20one%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW1%20G0%2F2%2C%20SRV-AAA%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20.1%2C%20R2%20G0%2F0%20is%20.2%2C%20SRV-AAA%20is%20.10%20and%20PC-ADMIN%20is%20.11%2C%20both%20hosts%20with%20the%20gateway%20192.168.1.1.%20SRV-AAA%20runs%20the%20AAA%20RADIUS%20service%20on%20port%201645%20with%20two%20clients%2C%20each%20given%20as%20IP%20address%2C%20key%20and%20name%20in%20that%20order%3A%20192.168.1.1%20Radius123%20R1%20and%20192.168.1.2%20Radius123%20R2.%20Its%20one%20user%20is%20netadmin%20with%20password%20Net12345.%20On%20R1%20and%20R2%3A%20aaa%20new-model%2C%20radius-server%20host%20192.168.1.10%20auth-port%201645%20key%20Radius123%2C%20aaa%20authentication%20login%20default%20group%20radius%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20localadmin%20with%20secret%20Local123%2C%20domain%20lab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20the%20console%20line%20with%20login%20authentication%20CONSOLE%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20authentication%20default%20and%20transport%20input%20ssh.%20PC-ADMIN%20logs%20in%20to%20R1%20and%20R2%20by%20SSH%20as%20netadmin.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=46-aaa-radius-server-login-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-16: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV-AAA | Server-PT | Server |
| PC-ADMIN | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the LAN 192.168.1.0/24: R1 G0/0 .1, R2 G0/0 .2, SRV-AAA .10 and PC-ADMIN .11, both hosts with the gateway 192.168.1.1.
2. On SRV-AAA, Services > AAA: turn it On, port 1645. Add the clients R1 (192.168.1.1) and R2 (192.168.1.2), type Radius, key Radius123, and the user netadmin with password Net12345.
3. On R1 and R2: `username localadmin secret Local123`, `ip domain-name lab.local`, `crypto key generate rsa` with 1024 bits and `ip ssh version 2`.
4. On R1 and R2: `aaa new-model` and `radius-server host 192.168.1.10 auth-port 1645 key Radius123`.
5. On R1 and R2: `aaa authentication login default group radius local` and `aaa authentication login CONSOLE none`.
6. On R1 and R2: `login authentication CONSOLE` on `line console 0`. On `line vty 0 4`, `login authentication default` and `transport input ssh`.
7. Log in from PC-ADMIN with `ssh -l netadmin 192.168.1.1` and Net12345. Then turn SRV-AAA's AAA service Off and log in as localadmin with Local123: the local list answers only now. Turn AAA back On.

## Check your work

1. On R1: `show running-config | include radius`. The default login list reads `group radius local`, and the server is 192.168.1.10. `show running-config | begin radius server` adds its port 1645 and the key Radius123.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC-ADMIN, Desktop > Command Prompt: `ssh -l netadmin 192.168.1.1`. R1 asks for the password, though it has no local user netadmin.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. In Simulation mode with only RADIUS shown, press Enter at that password prompt with nothing typed. R1 sends a RADIUS packet to SRV-AAA, and one comes back. Click it at R1: Layer 7 on the OSI Model tab says access reject, because the password was empty.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- `local` after `group radius` is used only when no server answers, never when the server says no.
- RADIUS runs on UDP and encrypts only the password. TACACS+ runs on TCP 49, encrypts the whole packet and separates authentication from authorization.

<details>
<summary>Hints</summary>

- Create the local user before `aaa new-model`, so you cannot lock yourself out.
- The key must match on the router and in its client line on the server.
- The server knows each router by its IP address.
- The console list here is `none` so the lab stays easy to open. A real router asks for a login on its console too.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
ip domain-name lab.local
username localadmin secret Local123
aaa new-model
radius-server host 192.168.1.10 auth-port 1645 key Radius123
aaa authentication login default group radius local
aaa authentication login CONSOLE none
ip ssh version 2
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
line con 0
 login authentication CONSOLE
line vty 0 4
 login authentication default
 transport input ssh
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
ip domain-name lab.local
username localadmin secret Local123
aaa new-model
radius-server host 192.168.1.10 auth-port 1645 key Radius123
aaa authentication login default group radius local
aaa authentication login CONSOLE none
ip ssh version 2
interface GigabitEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
line con 0
 login authentication CONSOLE
line vty 0 4
 login authentication default
 transport input ssh
```

**SW1**

```
hostname SW1
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `show running-config | begin radius server` on R1 has the key Radius321, while SRV-AAA has Radius123 for R1. With two different keys, netadmin cannot log in to R1. A try with an empty password does not show this fault: it is rejected with the right key too. **Fix:** On R1, `no radius-server host 192.168.1.10`, then `radius-server host 192.168.1.10 auth-port 1645 key Radius123`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** `show running-config | include radius` on R2 points at 192.168.1.100, and `ping 192.168.1.100` fails. No server answers there, so R2 has only its local list, and netadmin is not in it. **Fix:** On R2, `no radius-server host 192.168.1.100`, then `radius-server host 192.168.1.10 auth-port 1645 key Radius123`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/40-local-passwords-enable-secret/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/54-scp-config-backup-ios/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20AAA%20logins%20checked%20by%20a%20RADIUS%20server.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20one%20server%20SRV-AAA%20and%20one%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW1%20G0%2F2%2C%20SRV-AAA%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20.1%2C%20R2%20G0%2F0%20is%20.2%2C%20SRV-AAA%20is%20.10%20and%20PC-ADMIN%20is%20.11%2C%20both%20hosts%20with%20the%20gateway%20192.168.1.1.%20SRV-AAA%20runs%20the%20AAA%20RADIUS%20service%20on%20port%201645%20with%20two%20clients%2C%20each%20given%20as%20IP%20address%2C%20key%20and%20name%20in%20that%20order%3A%20192.168.1.1%20Radius123%20R1%20and%20192.168.1.2%20Radius123%20R2.%20Its%20one%20user%20is%20netadmin%20with%20password%20Net12345.%20On%20R1%20and%20R2%3A%20aaa%20new-model%2C%20radius-server%20host%20192.168.1.10%20auth-port%201645%20key%20Radius123%2C%20aaa%20authentication%20login%20default%20group%20radius%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20localadmin%20with%20secret%20Local123%2C%20domain%20lab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20the%20console%20line%20with%20login%20authentication%20CONSOLE%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20authentication%20default%20and%20transport%20input%20ssh.%20PC-ADMIN%20logs%20in%20to%20R1%20and%20R2%20by%20SSH%20as%20netadmin.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=46-aaa-radius-server-login-bottom).
