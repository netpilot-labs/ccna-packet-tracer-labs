# 56. Client troubleshooting: IP settings, gateway, DNS and Wi-Fi: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/56-diagnostico-de-conectividad-de-clientes/) · [Português](../../pt/56-diagnostico-de-conectividade-de-clientes/)

![Packet Tracer workspace of the lab: R1, SW1, SW2, SRV1, PC1, PC2, AP1, LAPTOP1](images/topology.png)

Three clients that should all open one web page by name: a PC on DHCP, a PC with a static address and a laptop on Wi-Fi. The broken file stops each one for a different reason.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐⭐ · **Time:** about 40 minutes

**CCNA 200-301 v2.0:** 1.6 (Wired and wireless client connectivity), 1.7 (DHCPv4 client, server and relay).

**v1.1, last test day 2 February 2027:** 1.10 (Client IP settings), 4.6 (DHCP client and relay).

## What you learn

- Work a client problem in order: link, address, gateway, name, page
- Read `ipconfig /all` and know which line is wrong
- Tell a wrong Wi-Fi key from a DHCP problem

## Download

| File | What it is |
|---|---|
| [`client-connectivity-troubleshooting-start.pkt`](client-connectivity-troubleshooting-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`client-connectivity-troubleshooting-solution.pkt`](client-connectivity-troubleshooting-solution.pkt) | The finished lab |
| [`client-connectivity-troubleshooting-broken.pkt`](client-connectivity-troubleshooting-broken.pkt) | The finished lab with 4 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20client%20connectivity%20lab%20with%20wired%20and%20wireless%20clients.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20AccessPoint-PT%20AP1%2C%20one%20server%20SRV1%2C%20two%20PCs%20and%20one%20laptop.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20AP1%20on%20SW1%20F0%2F3%2C%20SRV1%20on%20SW2%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.2.1%2F24.%20R1%20is%20the%20DHCP%20server%20for%20192.168.1.0%2F24%3A%20pool%20CLIENTS%20with%20the%20default%20router%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10%2C%20with%20192.168.1.1%20to%20192.168.1.50%20excluded.%20SRV1%20is%20192.168.2.10%20with%20the%20gateway%20192.168.2.1%2C%20runs%20DNS%20with%20the%20A%20record%20intranet.netlab.com%20for%20192.168.2.10%2C%20and%20serves%20the%20web%20page%20Welcome%20to%20the%20intranet.%20PC1%20uses%20DHCP.%20PC2%20has%20the%20static%20address%20192.168.1.20%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10.%20AP1%20has%20the%20SSID%20OFFICE%20with%20WPA2-PSK%20and%20the%20key%20Client2026.%20LAPTOP1%20is%20wireless%20on%20the%20SSID%20OFFICE%20with%20the%20same%20key%20and%20uses%20DHCP.%20Every%20client%20opens%20intranet.netlab.com%20in%20its%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=56-client-connectivity-troubleshooting-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Video

[Cisco Packet Tracer Troubleshooting: 3 Clients, 4 Faults (DHCP, DNS, Wi-Fi)](https://www.youtube.com/watch?v=Mr89X3hzNe0) works through the broken file: all four faults, one client at a time, then a five-step check for any client that cannot connect.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Access point |
| LAPTOP1 | Laptop-PT | Laptop |

## Tasks

Open the start file and:

1. On R1, G0/0 192.168.1.1/24 and G0/1 192.168.2.1/24, both up.
2. On R1, exclude 192.168.1.1 to 192.168.1.50 and create the DHCP pool CLIENTS for 192.168.1.0/24 with the default router 192.168.1.1 and the DNS server 192.168.2.10.
3. Give SRV1 192.168.2.10/24 with the gateway 192.168.2.1. Turn on DNS with the A record intranet.netlab.com for 192.168.2.10, and edit the web page to say Welcome to the intranet.
4. Set PC1 to DHCP. Give PC2 192.168.1.20/24, the gateway 192.168.1.1 and the DNS server 192.168.2.10.
5. On AP1, set the SSID OFFICE with WPA2-PSK and the key Client2026. Join LAPTOP1 to it and set it to DHCP.
6. Open intranet.netlab.com in the browser of every client.

## Check your work

1. On PC1, Desktop > Command Prompt: `ipconfig /all`. An address from 192.168.1.51 up, the gateway 192.168.1.1 and the DNS server 192.168.2.10.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On LAPTOP1, Desktop > Web Browser: `intranet.netlab.com`. The page Welcome to the intranet.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC2, Command Prompt: `nslookup intranet.netlab.com`. The server 192.168.2.10 answers with 192.168.2.10. The first try can time out.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- A wrong default gateway never shows inside the LAN: the client still pings its neighbors.
- When the address works and the name does not, the fault is DNS, not routing.

<details>
<summary>Hints</summary>

- An address that starts with 169.254 means no DHCP server answered, and a PC whose link is down shows 0.0.0.0 in Packet Tracer: look at the link and the Wi-Fi before the pool.
- Ping the gateway, then the server's address, then its name. The first one that fails names the layer.
- After a pool is fixed, a client keeps the old answer until it asks again: `ipconfig /renew`.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip dhcp excluded-address 192.168.1.1 192.168.1.50
!
ip dhcp pool CLIENTS
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.2.10
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW2**

```
hostname SW2
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1's link light is red, and its `ipconfig` shows the address 0.0.0.0. **Fix:** On SW1 F0/1, `no shutdown`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PC2 pings 192.168.1.1 but not 192.168.2.10. Its `ipconfig` shows the gateway 192.168.1.254. **Fix:** On PC2, set the default gateway to 192.168.1.1.

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** LAPTOP1 has no wireless line to AP1 and a 169.254 address. **Fix:** On LAPTOP1, set the WPA2 key to Client2026.

   ![Symptom 3](images/fault-3.png)

4. **Symptom:** With PC1's link fixed and `ipconfig /renew` run, PC1 pings 192.168.2.10 but cannot open intranet.netlab.com. Its `ipconfig /all` shows the DNS server 192.168.2.100. LAPTOP1 takes its DNS server from the same pool. **Fix:** On R1, in the pool CLIENTS, `dns-server 192.168.2.10`, then `ipconfig /renew` on PC1 and LAPTOP1.

   ![Symptom 4](images/fault-4.png)

   ![Symptom 4](images/fault-4b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20client%20connectivity%20lab%20with%20wired%20and%20wireless%20clients.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20AccessPoint-PT%20AP1%2C%20one%20server%20SRV1%2C%20two%20PCs%20and%20one%20laptop.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20AP1%20on%20SW1%20F0%2F3%2C%20SRV1%20on%20SW2%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.2.1%2F24.%20R1%20is%20the%20DHCP%20server%20for%20192.168.1.0%2F24%3A%20pool%20CLIENTS%20with%20the%20default%20router%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10%2C%20with%20192.168.1.1%20to%20192.168.1.50%20excluded.%20SRV1%20is%20192.168.2.10%20with%20the%20gateway%20192.168.2.1%2C%20runs%20DNS%20with%20the%20A%20record%20intranet.netlab.com%20for%20192.168.2.10%2C%20and%20serves%20the%20web%20page%20Welcome%20to%20the%20intranet.%20PC1%20uses%20DHCP.%20PC2%20has%20the%20static%20address%20192.168.1.20%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10.%20AP1%20has%20the%20SSID%20OFFICE%20with%20WPA2-PSK%20and%20the%20key%20Client2026.%20LAPTOP1%20is%20wireless%20on%20the%20SSID%20OFFICE%20with%20the%20same%20key%20and%20uses%20DHCP.%20Every%20client%20opens%20intranet.netlab.com%20in%20its%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=56-client-connectivity-troubleshooting-bottom).
