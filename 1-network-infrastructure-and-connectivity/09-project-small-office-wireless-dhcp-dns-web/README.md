# 9. Project: a small office with wireless, DHCP, DNS and a web server: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/09-proyecto-oficina-pequena-wifi-dhcp-dns-web/) · [Português](../../pt/09-projeto-pequeno-escritorio-wifi-dhcp-dns-web/)

![Packet Tracer workspace of the lab: R1, SW1, SRV1, PC1, PC2, AP1, LAP1, LAP2, LAP3, PHONE1](images/topology.png)

The section 1 project: a router, a switch, a server for DHCP, DNS and the web, an access point with WPA2-PSK, three laptops, a phone and two wired PCs.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐⭐ · **Time:** about 60 minutes

**CCNA 200-301 v2.0:** 1.5 (Wireless principles), 1.6 (Wired and wireless client connectivity).

**v1.1, last test day 2 February 2027:** 1.1 (Network components), 1.2 (Network topology architectures), 1.11 (Wireless principles), 4.3 (DHCP and DNS), 5.10 (WLAN with WPA2 PSK).

## What you learn

- Put a server's DHCP, DNS and web services to work for a whole office
- Join wired and wireless clients to one LAN
- Find a fault from what a client sees: no address, no gateway, no Wi-Fi

## Download

| File | What it is |
|---|---|
| [`project-small-office-wireless-dhcp-dns-web-start.pkt`](project-small-office-wireless-dhcp-dns-web-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`project-small-office-wireless-dhcp-dns-web-solution.pkt`](project-small-office-wireless-dhcp-dns-web-solution.pkt) | The finished lab |
| [`project-small-office-wireless-dhcp-dns-web-broken.pkt`](project-small-office-wireless-dhcp-dns-web-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20small%20office%20network.%20One%201941%20router%20R1%20with%20G0%2F0%20192.168.1.1%2F24%20cabled%20to%202960%20switch%20SW1%20G0%2F1.%20Server%20SRV1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20runs%20DHCP%20for%20192.168.1.100%20to%20192.168.1.150%20with%20gateway%20192.168.1.1%20and%20DNS%20192.168.1.10%2C%20DNS%20with%20an%20A%20record%20for%20www.office.lab%20to%20192.168.1.10%2C%20and%20a%20web%20page.%20An%20AccessPoint-PT%20AP1%20on%20SW1%20F0%2F2%20with%20SSID%20OFFICE%20and%20WPA2-PSK%20key%20Office2026.%20Three%20wireless%20laptops%20LAP1%20to%20LAP3%20and%20one%20smartphone%20PHONE1%20on%20that%20SSID%2C%20and%20two%20wired%20PCs%20PC1%20and%20PC2%20on%20SW1%20F0%2F3%20and%20F0%2F4%2C%20all%20by%20DHCP.%20Every%20client%20gets%20an%20address%20from%20SRV1%20and%20opens%20www.office.lab.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=09-project-small-office-wireless-dhcp-dns-web-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Access point |
| LAP1 | Laptop-PT | Laptop |
| LAP2 | Laptop-PT | Laptop |
| LAP3 | Laptop-PT | Laptop |
| PHONE1 | SMARTPHONE-PT | Smartphone |

## Tasks

Open the start file and:

1. On R1, set G0/0 to 192.168.1.1/24 and bring it up.
2. On SRV1, set 192.168.1.10/24, then turn on DHCP (192.168.1.100 to .150, gateway .1, DNS .10), DNS (www.office.lab to .10) and HTTP.
3. On AP1, set SSID OFFICE with WPA2-PSK key Office2026.
4. Join LAP1 to LAP3 and PHONE1 to OFFICE with DHCP, and set PC1 and PC2 to DHCP.
5. Open www.office.lab from a wireless and a wired client.

## Check your work

1. Look at the workspace. Wireless lines from AP1 to LAP1, LAP2, LAP3 and PHONE1.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On LAP1, Desktop > Command Prompt: `ipconfig /all`. An address from 192.168.1.100 to .150, gateway 192.168.1.1, DNS 192.168.1.10.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC2, Desktop > Web Browser: `www.office.lab`. SRV1's web page.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- The default gateway a client gets comes from the DHCP pool, not from the router.
- Clients that cannot join Wi-Fi never ask for an address: fix the key before the DHCP.

<details>
<summary>Hints</summary>

- Packet Tracer servers ship with DHCP and DNS off: turn each on.
- A DHCP pool needs its own gateway and DNS fields set, not only the range.
- An access point passes clients to the wired LAN, so the server's DHCP reaches them.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c1900 technology-package securityk9
!
hostname R1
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
interface FastEthernet0/1
 switchport mode access
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 spanning-tree portfast
interface FastEthernet0/3
 switchport mode access
 spanning-tree portfast
interface FastEthernet0/4
 switchport mode access
 spanning-tree portfast
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1 gets an address and `nslookup www.office.lab` answers, but `ipconfig` shows the gateway 192.168.1.254, so nothing off the LAN answers. **Fix:** On SRV1's DHCP pool, set the gateway to 192.168.1.1.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** No wireless client shows a line to AP1. **Fix:** On AP1, set the key to Office2026 (it was Office2025).

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** PC2 cannot open www.office.lab, and `ipconfig /all` shows 192.168.1.200 with the DNS server 8.8.8.8. **Fix:** Set PC2 back to DHCP.

   ![Symptom 3](images/fault-3.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/) · [All CCNA labs](../../README.md) · [Next →](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20small%20office%20network.%20One%201941%20router%20R1%20with%20G0%2F0%20192.168.1.1%2F24%20cabled%20to%202960%20switch%20SW1%20G0%2F1.%20Server%20SRV1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20runs%20DHCP%20for%20192.168.1.100%20to%20192.168.1.150%20with%20gateway%20192.168.1.1%20and%20DNS%20192.168.1.10%2C%20DNS%20with%20an%20A%20record%20for%20www.office.lab%20to%20192.168.1.10%2C%20and%20a%20web%20page.%20An%20AccessPoint-PT%20AP1%20on%20SW1%20F0%2F2%20with%20SSID%20OFFICE%20and%20WPA2-PSK%20key%20Office2026.%20Three%20wireless%20laptops%20LAP1%20to%20LAP3%20and%20one%20smartphone%20PHONE1%20on%20that%20SSID%2C%20and%20two%20wired%20PCs%20PC1%20and%20PC2%20on%20SW1%20F0%2F3%20and%20F0%2F4%2C%20all%20by%20DHCP.%20Every%20client%20gets%20an%20address%20from%20SRV1%20and%20opens%20www.office.lab.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=09-project-small-office-wireless-dhcp-dns-web-bottom).
