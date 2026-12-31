# 54. SCP: copy a configuration between routers securely: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/54-respaldo-de-configuracion-con-scp/) · [Português](../../pt/54-backup-de-configuracao-com-scp/)

![Packet Tracer workspace of the lab: R1, R2, SW1, PC-ADMIN](images/topology.png)

One router keeps a copy of another's configuration over SCP, the encrypted replacement for TFTP and FTP backups.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 4.1 (Local usernames and AAA (TACACS+ and RADIUS)), 4.2 (Secure file transfer (SFTP and SCP)).

**v1.1, last test day 2 February 2027:** 4.8 (SSH remote access).

## What you learn

- Turn a router into an SCP server: SSH, a local user with privilege 15 and `ip scp server enable`
- Send a configuration with `copy running-config scp:`
- Tell an SSH problem from an SCP problem

## Download

| File | What it is |
|---|---|
| [`scp-config-backup-ios-start.pkt`](scp-config-backup-ios-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`scp-config-backup-ios-solution.pkt`](scp-config-backup-ios-solution.pkt) | The finished lab |
| [`scp-config-backup-ios-broken.pkt`](scp-config-backup-ios-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20a%20router%20configuration%20with%20SCP.%20Two%202911%20routers%2C%20one%202960%20switch%20and%20one%20PC%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC-ADMIN%20on%20SW1%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20the%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20with%20R1%20on%20.1%20and%20R2%20on%20.2%2C%20and%20PC-ADMIN%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1.%20R2%20has%20a%20static%20route%20to%20192.168.1.0%2F24%20through%2010.0.12.1.%20R2%20is%20the%20SCP%20server%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20aaa%20new-model%20with%20aaa%20authentication%20login%20default%20local%20and%20aaa%20authorization%20exec%20default%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20with%20login%20authentication%20CONSOLE%20on%20the%20console%20line%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20backup%20with%20privilege%2015%20and%20secret%20Backup123%2C%20ip%20scp%20server%20enable%2C%20and%20VTY%20lines%200%20to%204%20with%20transport%20input%20ssh.%20R1%20copies%20its%20running%20configuration%20to%20R2%20with%20copy%20running-config%20scp%3A.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=54-scp-config-backup-ios-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-16: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC-ADMIN | PC-PT | PC |

## Tasks

Open the start file and:

1. On R1, G0/0 192.168.1.1/24 and G0/1 10.0.12.1/30, both up. On R2, G0/1 10.0.12.2/30, up, with a static route to 192.168.1.0/24 through 10.0.12.1.
2. Give PC-ADMIN 192.168.1.10/24 with the gateway 192.168.1.1.
3. On R2, set the domain netlab.local, create 1024-bit RSA keys and use SSH version 2.
4. On R2, turn on `aaa new-model` with local login authentication and local exec authorization, and add the user backup with privilege 15 and the secret Backup123. Give the console its own list, `aaa authentication login CONSOLE none` with `login authentication CONSOLE` on `line console 0`, so you never lock yourself out of R2.
5. On R2, allow SSH only on VTY lines 0 to 4 and turn on `ip scp server enable`.
6. On R1, `copy running-config scp:` to 10.0.12.2 as the user backup, with the file name R1-config. Then look for the file on R2 with `dir flash:`.

## Check your work

1. On R2: `show ip ssh`. SSH Enabled, version 2.0.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R2: `show running-config | include scp`. The line `ip scp server enable`.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `copy running-config scp:`. Answer the address 10.0.12.2, the user backup and the file name R1-config (Packet Tracer offers R1-confg). R2 answers and asks for the password.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- TFTP sends a configuration with no login and no encryption. FTP has a login but sends it in clear text. SCP encrypts both.
- SFTP and SCP both run over SSH on TCP port 22, and they are two different protocols.

<details>
<summary>Hints</summary>

- SCP runs inside SSH: get `ssh -l backup 10.0.12.2` working from R1 first.
- The SCP user needs privilege 15, or the copy is refused after a good password.
- `ip scp server enable` goes on the router that receives the file, not the one that sends it.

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
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
ip domain-name netlab.local
ip ssh version 2
ip scp server enable
!
aaa new-model
aaa authentication login default local
aaa authentication login CONSOLE none
aaa authorization exec default local
!
username backup privilege 15 secret Backup123
!
interface GigabitEthernet0/1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
!
line con 0
 login authentication CONSOLE
!
line vty 0 4
 transport input ssh
!
end
```

**SW1**

```
hostname SW1
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** On R1, `ssh -l backup 10.0.12.2` is closed at once, and the SCP copy fails before any password prompt. **Fix:** On R2, `line vty 0 4`, then `transport input ssh`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** After that fix R2 asks for a password again, and it is still no SCP server: on R2, `show running-config | include scp` prints nothing. **Fix:** On R2, `ip scp server enable`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/46-aaa-radius-server-login/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/30-static-nat-and-nat-pool/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20a%20router%20configuration%20with%20SCP.%20Two%202911%20routers%2C%20one%202960%20switch%20and%20one%20PC%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC-ADMIN%20on%20SW1%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20the%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20with%20R1%20on%20.1%20and%20R2%20on%20.2%2C%20and%20PC-ADMIN%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1.%20R2%20has%20a%20static%20route%20to%20192.168.1.0%2F24%20through%2010.0.12.1.%20R2%20is%20the%20SCP%20server%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20aaa%20new-model%20with%20aaa%20authentication%20login%20default%20local%20and%20aaa%20authorization%20exec%20default%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20with%20login%20authentication%20CONSOLE%20on%20the%20console%20line%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20backup%20with%20privilege%2015%20and%20secret%20Backup123%2C%20ip%20scp%20server%20enable%2C%20and%20VTY%20lines%200%20to%204%20with%20transport%20input%20ssh.%20R1%20copies%20its%20running%20configuration%20to%20R2%20with%20copy%20running-config%20scp%3A.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=54-scp-config-backup-ios-bottom).
