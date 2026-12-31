# 39. Project: a server farm with DHCP, DNS, web, FTP and email: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/39-proyecto-granja-de-servidores-dhcp-dns-web-ftp-correo/) · [Português](../../pt/39-projeto-farm-de-servidores-dhcp-dns-web-ftp-email/)

![Packet Tracer workspace of the lab: R1, SW-A, SW-B, SW-SRV, SRV-DHCP, SRV-DNS, SRV-FTP, SRV-MAIL, SRV-WEB, PC-A1, PC-A2, PC-B1, PC-B2](images/topology.png)

Two user LANs get everything from a third: five servers for DHCP, DNS, web, FTP and email, joined by one router that relays DHCP and backs itself up by FTP.

**Section:** 4. Network Services and Security · **Level:** ⭐⭐ · **Time:** about 60 minutes

**CCNA 200-301 v2.0:** 1.7 (DHCPv4 client, server and relay), 4.4 (DNS record issues).

**v1.1, last test day 2 February 2027:** 4.3 (DHCP and DNS), 4.6 (DHCP client and relay), 4.9 (TFTP and FTP).

## What you learn

- Join the section's services in one network
- Serve DHCP to two LANs through a relay
- Trace a fault to the right service: address, name, route or server

## Download

| File | What it is |
|---|---|
| [`project-server-farm-dhcp-dns-web-ftp-email-start.pkt`](project-server-farm-dhcp-dns-web-ftp-email-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`project-server-farm-dhcp-dns-web-ftp-email-solution.pkt`](project-server-farm-dhcp-dns-web-ftp-email-solution.pkt) | The finished lab |
| [`project-server-farm-dhcp-dns-web-ftp-email-broken.pkt`](project-server-farm-dhcp-dns-web-ftp-email-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20server%20farm%20project%20with%20DHCP%2C%20DNS%2C%20web%2C%20FTP%20and%20email.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW-A%2C%20SW-B%20and%20SW-SRV%2C%20four%20PCs%20and%20five%20servers.%20R1%20G0%2F0%20to%20SW-A%20G0%2F1%2C%20with%20PC-A1%20on%20SW-A%20F0%2F1%20and%20PC-A2%20on%20F0%2F2.%20R1%20G0%2F1%20to%20SW-B%20G0%2F1%2C%20with%20PC-B1%20on%20SW-B%20F0%2F1%20and%20PC-B2%20on%20F0%2F2.%20R1%20G0%2F2%20to%20SW-SRV%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW-SRV%20F0%2F1%2C%20SRV-DNS%20on%20F0%2F2%2C%20SRV-WEB%20on%20F0%2F3%2C%20SRV-FTP%20on%20F0%2F4%20and%20SRV-MAIL%20on%20F0%2F5.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%2C%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20R1%20G0%2F2%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%2C%20SRV-DNS%20192.168.100.11%2C%20SRV-WEB%20192.168.100.12%2C%20SRV-FTP%20192.168.100.13%20and%20SRV-MAIL%20192.168.100.14%2C%20each%20with%20the%20gateway%20192.168.100.1%20and%20the%20DNS%20server%20192.168.100.11.%20SRV-DHCP%20has%20pool%20LANA%20for%20192.168.10.0%2F24%20%28gateway%20192.168.10.1%2C%20first%20address%20192.168.10.11%2C%2050%20users%29%20and%20pool%20LANB%20for%20192.168.20.0%2F24%20%28gateway%20192.168.20.1%2C%20first%20address%20192.168.20.11%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%20192.168.100.11.%20R1%20G0%2F0%20and%20G0%2F1%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20four%20PCs%20use%20DHCP.%20SRV-DNS%20has%20the%20A%20records%20www.farm.lab%20for%20192.168.100.12%2C%20ftp.farm.lab%20for%20192.168.100.13%20and%20mail.farm.lab%20for%20192.168.100.14.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20the%20server%20farm.%20SRV-FTP%20has%20the%20user%20student%2C%20password%20student123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20student%20and%20ip%20ftp%20password%20student123.%20SRV-MAIL%20has%20the%20mail%20domain%20farm.lab%20with%20the%20users%20alice%20%28password%20alice123%29%20and%20bob%20%28password%20bob123%29.%20Email%20is%20set%20up%20for%20alice%20on%20PC-A1%20and%20for%20bob%20on%20PC-B1%2C%20both%20on%20the%20mail%20server%20192.168.100.14.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=39-project-server-farm-dhcp-dns-web-ftp-email-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| SW-SRV | 2960-24TT | Switch |
| SRV-DHCP | Server-PT | Server |
| SRV-DNS | Server-PT | Server |
| SRV-FTP | Server-PT | Server |
| SRV-MAIL | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address R1: G0/0 192.168.10.1/24, G0/1 192.168.20.1/24 and G0/2 192.168.100.1/24. Address the servers: SRV-DHCP 192.168.100.10, SRV-DNS .11, SRV-WEB .12, SRV-FTP .13 and SRV-MAIL .14, each with the gateway 192.168.100.1 and the DNS server 192.168.100.11.
2. On SRV-DHCP, turn DHCP On and add pool LANA (gateway 192.168.10.1, start 192.168.10.11) and pool LANB (gateway 192.168.20.1, start 192.168.20.11), both with the mask 255.255.255.0, the DNS server 192.168.100.11 and 50 users. On R1 G0/0 and G0/1, `ip helper-address 192.168.100.10`. Set the four PCs to DHCP.
3. On SRV-DNS, turn DNS On and add the A records www.farm.lab for 192.168.100.12, ftp.farm.lab for 192.168.100.13 and mail.farm.lab for 192.168.100.14. On SRV-WEB, make index.html say Welcome to the server farm.
4. On SRV-FTP, add the user student with the password student123 and all five permissions. On R1, `ip ftp username student` and `ip ftp password student123`.
5. On SRV-MAIL, set the domain farm.lab and add alice (password alice123) and bob (password bob123). Set up email for alice on PC-A1 and for bob on PC-B1, with 192.168.100.14 as both servers.

## Check your work

1. On PC-B1, Desktop > Command Prompt: `ipconfig /all`. Then Desktop > Web Browser: `www.farm.lab`. A 192.168.20.x address from .11 up with the DNS server 192.168.100.11, and the page Welcome to the server farm.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On R1: `copy running-config ftp:`, host 192.168.100.13, file name R1-confg. On SRV-FTP, Services > FTP. The copy ends with OK, and R1-confg is in SRV-FTP's file list.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

   ![In Packet Tracer: Check your work 2](images/check-2b.png)

3. On PC-A1, Desktop > Email, Compose: send a message to bob in the domain farm.lab. On PC-B1, Desktop > Email, Receive. The message from alice is in bob's inbox on PC-B1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- The DNS server a PC uses comes from its DHCP pool, so a wrong pool breaks names for a whole LAN.
- A server with a wrong gateway still answers its own LAN. Test it from another one.

<details>
<summary>Hints</summary>

- Build it in the order a PC needs it: address, then name, then service.
- Both user LANs need the helper. The server LAN does not.
- Test each server by IP address first, then by name.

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
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.100.10
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.100.10
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.100.1 255.255.255.0
 no shutdown
!
ip ftp username student
ip ftp password student123
!
end
```

**SW-A**

```
hostname SW-A
!
end
```

**SW-B**

```
hostname SW-B
!
end
```

**SW-SRV**

```
hostname SW-SRV
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC-B1 and PC-B2 get no 192.168.20.x address, while PC-A1 and PC-A2 have theirs. `show ip interface g0/1` on R1 says Helper address is 192.168.100.11. **Fix:** On R1 G0/1, `no ip helper-address 192.168.100.11` and `ip helper-address 192.168.100.10`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** On PC-A1, `www.farm.lab` does not open, but `http://192.168.100.12` does. `nslookup www.farm.lab` answers 192.168.100.21. **Fix:** On SRV-DNS, change the A record of www.farm.lab to 192.168.100.12.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

   ![Symptom 2](images/fault-2c.png)

3. **Symptom:** PC-A1 cannot ping 192.168.100.13, while R1 can. SRV-FTP's `ipconfig` shows the gateway 192.168.100.254. **Fix:** On SRV-FTP, set the default gateway to 192.168.100.1.

   ![Symptom 3](images/fault-3.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/) · [All CCNA labs](../../README.md) · [Next →](../../4-network-services-and-security/49-project-bank-head-office-branches/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20server%20farm%20project%20with%20DHCP%2C%20DNS%2C%20web%2C%20FTP%20and%20email.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW-A%2C%20SW-B%20and%20SW-SRV%2C%20four%20PCs%20and%20five%20servers.%20R1%20G0%2F0%20to%20SW-A%20G0%2F1%2C%20with%20PC-A1%20on%20SW-A%20F0%2F1%20and%20PC-A2%20on%20F0%2F2.%20R1%20G0%2F1%20to%20SW-B%20G0%2F1%2C%20with%20PC-B1%20on%20SW-B%20F0%2F1%20and%20PC-B2%20on%20F0%2F2.%20R1%20G0%2F2%20to%20SW-SRV%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW-SRV%20F0%2F1%2C%20SRV-DNS%20on%20F0%2F2%2C%20SRV-WEB%20on%20F0%2F3%2C%20SRV-FTP%20on%20F0%2F4%20and%20SRV-MAIL%20on%20F0%2F5.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%2C%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20R1%20G0%2F2%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%2C%20SRV-DNS%20192.168.100.11%2C%20SRV-WEB%20192.168.100.12%2C%20SRV-FTP%20192.168.100.13%20and%20SRV-MAIL%20192.168.100.14%2C%20each%20with%20the%20gateway%20192.168.100.1%20and%20the%20DNS%20server%20192.168.100.11.%20SRV-DHCP%20has%20pool%20LANA%20for%20192.168.10.0%2F24%20%28gateway%20192.168.10.1%2C%20first%20address%20192.168.10.11%2C%2050%20users%29%20and%20pool%20LANB%20for%20192.168.20.0%2F24%20%28gateway%20192.168.20.1%2C%20first%20address%20192.168.20.11%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%20192.168.100.11.%20R1%20G0%2F0%20and%20G0%2F1%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20four%20PCs%20use%20DHCP.%20SRV-DNS%20has%20the%20A%20records%20www.farm.lab%20for%20192.168.100.12%2C%20ftp.farm.lab%20for%20192.168.100.13%20and%20mail.farm.lab%20for%20192.168.100.14.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20the%20server%20farm.%20SRV-FTP%20has%20the%20user%20student%2C%20password%20student123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20student%20and%20ip%20ftp%20password%20student123.%20SRV-MAIL%20has%20the%20mail%20domain%20farm.lab%20with%20the%20users%20alice%20%28password%20alice123%29%20and%20bob%20%28password%20bob123%29.%20Email%20is%20set%20up%20for%20alice%20on%20PC-A1%20and%20for%20bob%20on%20PC-B1%2C%20both%20on%20the%20mail%20server%20192.168.100.14.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=39-project-server-farm-dhcp-dns-web-ftp-email-bottom).
