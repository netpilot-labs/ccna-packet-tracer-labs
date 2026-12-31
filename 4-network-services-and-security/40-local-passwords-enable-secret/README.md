# 40. Device access with local passwords and enable secret: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/40-contrasenas-locales-enable-secret/) · [Português](../../pt/40-senhas-locais-enable-secret/)

![Packet Tracer workspace of the lab: R1, SW1, PC1, PC2](images/topology.png)

A 2911 router and a 2960 switch get the passwords a device can hold by itself: the console, the remote lines, local users and the enable secret.

**Section:** 4. Network Services and Security · **Level:** ⭐ · **Time:** about 20 minutes

**CCNA 200-301 v2.0:** 4.1 (Local usernames and AAA (TACACS+ and RADIUS)).

**v1.1, last test day 2 February 2027:** 5.3 (Local passwords).

## What you learn

- Protect the console line and privileged mode
- Give each administrator a local user with `login local`
- Tell a hashed secret from a type 7 password in the running config

## Download

| File | What it is |
|---|---|
| [`local-passwords-enable-secret-start.pkt`](local-passwords-enable-secret-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`local-passwords-enable-secret-solution.pkt`](local-passwords-enable-secret-solution.pkt) | The finished lab |
| [`local-passwords-enable-secret-broken.pkt`](local-passwords-enable-secret-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20device%20access%20with%20local%20passwords.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20A%20console%20cable%20also%20runs%20from%20PC1%20RS%20232%20to%20R1%20Console.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20PC1%20192.168.1.11%20and%20PC2%20192.168.1.12%2C%20both%20with%20the%20gateway%20192.168.1.1.%20On%20R1%20and%20SW1%3A%20enable%20secret%20Enable123%2C%20service%20password-encryption%2C%20and%20a%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20On%20R1%20also%20two%20local%20users%2C%20admin%20with%20secret%20Admin123%20and%20helpdesk%20with%20secret%20Help123%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20local%20and%20transport%20input%20telnet.%20PC1%20opens%20R1%20over%20the%20console%20cable%20and%20PC2%20opens%20R1%20by%20Telnet.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=40-local-passwords-enable-secret-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-16: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the LAN 192.168.1.0/24: R1 G0/0 .1, PC1 .11 and PC2 .12, both PCs with the gateway 192.168.1.1.
2. On R1 and SW1: `enable secret Enable123` and `service password-encryption`.
3. On R1 and SW1, on `line console 0`: `password Console123`, `login` and `exec-timeout 5 0`.
4. On R1: `username admin secret Admin123` and `username helpdesk secret Help123`.
5. On R1, on `line vty 0 4`: `login local` and `transport input telnet`. Telnet keeps this lab short: a real network uses SSH, as in lab 17.
6. Try it: on PC1, Desktop > Terminal, log in with Console123, then `enable` with Enable123. On PC2, `telnet 192.168.1.1` as helpdesk with Help123. In `show running-config`, compare the `secret 5` hashes with the `password 7` line.

## Check your work

1. On PC1, Desktop > Terminal, OK, then press Enter. R1 shows User Access Verification and asks for the line password before any prompt.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC2, Desktop > Command Prompt: `telnet 192.168.1.1`. R1 asks for a username, so `login local` is at work.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

## Common exam traps

- With both `enable password` and `enable secret` set, the device takes only the secret.
- `service password-encryption` writes type 7, which is easy to reverse. The `secret` commands store a hash.

<details>
<summary>Hints</summary>

- A line password does nothing until the line also has `login`.
- `login` asks for the line's password. `login local` asks for a username from the device's own list.
- PC1's console cable carries no IP: it works before any address is set.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
service password-encryption
enable secret Enable123
username admin secret Admin123
username helpdesk secret Help123
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
line con 0
 password Console123
 login
 exec-timeout 5 0
line vty 0 4
 login local
 transport input telnet
end
```

**SW1**

```
hostname SW1
service password-encryption
enable secret Enable123
line con 0
 password Console123
 login
 exec-timeout 5 0
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** On PC1, Desktop > Terminal opens R1 at R1> with no password. **Fix:** On R1 `line console 0`, `login`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** In the same terminal, `enable` goes to R1# with no password. **Fix:** On R1, `enable secret Enable123`.

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** On PC2, `telnet 192.168.1.1` opens and R1 closes it at once, with no question: Connection to 192.168.1.1 closed by foreign host. **Fix:** On R1 `line vty 0 4`, `login local`.

   ![Symptom 3](images/fault-3.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/46-aaa-radius-server-login/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20device%20access%20with%20local%20passwords.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20A%20console%20cable%20also%20runs%20from%20PC1%20RS%20232%20to%20R1%20Console.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20PC1%20192.168.1.11%20and%20PC2%20192.168.1.12%2C%20both%20with%20the%20gateway%20192.168.1.1.%20On%20R1%20and%20SW1%3A%20enable%20secret%20Enable123%2C%20service%20password-encryption%2C%20and%20a%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20On%20R1%20also%20two%20local%20users%2C%20admin%20with%20secret%20Admin123%20and%20helpdesk%20with%20secret%20Help123%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20local%20and%20transport%20input%20telnet.%20PC1%20opens%20R1%20over%20the%20console%20cable%20and%20PC2%20opens%20R1%20by%20Telnet.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=40-local-passwords-enable-secret-bottom).
