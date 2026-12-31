# 38. TFTP and FTP: back up and restore a configuration: Cisco Packet Tracer lab (.pkt)

English · [Español](../../es/38-copia-de-configuracion-tftp-ftp/) · [Português](../../pt/38-backup-de-configuracao-tftp-ftp/)

![Packet Tracer workspace of the lab: R1, SW1, SRV1, PC1](images/topology.png)

Copy a router's and a switch's configuration to a server with TFTP and FTP, then bring one back.

**Section:** Foundations · **Level:** ⭐ · **Time:** about 25 minutes

**CCNA 200-301 v2.0:** Not named in the v2.0 topics: still the base under them.

**v1.1, last test day 2 February 2027:** 4.9 (TFTP and FTP).

## What you learn

- Back up a running configuration with TFTP
- Do the same with FTP, which asks for a user and password
- Restore a configuration and know what it merges with

## Download

| File | What it is |
|---|---|
| [`tftp-ftp-config-backup-start.pkt`](tftp-ftp-config-backup-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`tftp-ftp-config-backup-solution.pkt`](tftp-ftp-config-backup-solution.pkt) | The finished lab |
| [`tftp-ftp-config-backup-broken.pkt`](tftp-ftp-config-backup-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20configurations%20with%20TFTP%20and%20FTP.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%2C%20up%2C%20with%20the%20default%20gateway%20192.168.1.1.%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV1%20runs%20the%20TFTP%20service%20and%20the%20FTP%20service%20with%20the%20FTP%20user%20backup%2C%20password%20Backup123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20backup%20and%20ip%20ftp%20password%20Backup123.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=38-tftp-ftp-config-backup-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the LAN 192.168.1.0/24: R1 G0/0 .1, SW1 interface Vlan1 .2, up, with `ip default-gateway 192.168.1.1`, SRV1 .10 and PC1 .11, both hosts with the gateway 192.168.1.1.
2. On SRV1, Services > TFTP, check that the service is On. Services > FTP: On, and add the user backup with the password Backup123 and all five permissions.
3. On R1, `ip ftp username backup` and `ip ftp password Backup123`.
4. Save R1 and SW1 to the server with `copy running-config tftp:`.
5. Save R1 again with `copy running-config ftp:`, under another file name.

## Check your work

1. On R1: `copy running-config tftp:`, host 192.168.1.10, file name R1-confg. On SRV1, Services > TFTP. R1 says OK with the number of bytes, and R1-confg is in SRV1's file list.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R1: `copy running-config ftp:`, host 192.168.1.10, file name R1-ftp. On SRV1, Services > FTP. The copy ends with OK, and R1-ftp is in the FTP file list.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `hostname TEST`, then `copy tftp: running-config`, host 192.168.1.10, file R1-confg. The prompt goes from TEST back to R1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- TFTP uses UDP port 69. FTP uses TCP ports 20 and 21.
- Copying to running-config merges with what is there. Copying to startup-config replaces the file.

<details>
<summary>Hints</summary>

- Ping the server before you copy: a timeout is a reachability fault, not a TFTP one.
- TFTP has no login. FTP needs the user on the server and the same one on the router.
- A switch needs an address on interface Vlan1, and the interface up.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip ftp username backup
ip ftp password Backup123
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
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

1. **Symptom:** On R1, `copy running-config tftp:` works but `copy running-config ftp:` ends with No such Account. `show running-config` has `ip ftp password Backup321`. **Fix:** On R1, `ip ftp password Backup123`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** On SW1, `copy running-config tftp:` to 192.168.1.10 times out. `show ip interface brief` lists Vlan1 administratively down. **Fix:** On SW1 interface Vlan1, `no shutdown`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../foundations/37-qos-classification-marking/) · [All CCNA labs](../../README.md) · [Next →](../../foundations/51-rest-api-json-network-controller/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20configurations%20with%20TFTP%20and%20FTP.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%2C%20up%2C%20with%20the%20default%20gateway%20192.168.1.1.%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV1%20runs%20the%20TFTP%20service%20and%20the%20FTP%20service%20with%20the%20FTP%20user%20backup%2C%20password%20Backup123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20backup%20and%20ip%20ftp%20password%20Backup123.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=38-tftp-ftp-config-backup-bottom).
