# 6. TCP and UDP in simulation mode: a web page and a DNS lookup: Cisco Packet Tracer lab (.pkt)

English · [Español](../../es/06-tcp-udp-modo-simulacion-web-dns/) · [Português](../../pt/06-tcp-udp-modo-simulacao-web-dns/)

![Packet Tracer workspace of the lab: SW1, SRV1, PC1](images/topology.png)

A PC and a server on one switch: open a web page by name and watch the DNS query ride UDP and the page ride TCP in simulation mode.

**Section:** Foundations · **Level:** ⭐ · **Time:** about 25 minutes

**CCNA 200-301 v2.0:** Not named in the v2.0 topics: still the base under them.

**v1.1, last test day 2 February 2027:** 1.5 (TCP and UDP).

## What you learn

- DNS on UDP port 53 and HTTP on TCP port 80
- The TCP three-way handshake before the HTTP request
- Read each packet's layers in Packet Tracer simulation mode

## Download

| File | What it is |
|---|---|
| [`tcp-udp-web-dns-simulation-start.pkt`](tcp-udp-web-dns-simulation-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`tcp-udp-web-dns-simulation-solution.pkt`](tcp-udp-web-dns-simulation-solution.pkt) | The finished lab |
| [`tcp-udp-web-dns-simulation-broken.pkt`](tcp-udp-web-dns-simulation-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20TCP%20and%20UDP%20with%20a%20web%20page%20and%20a%20DNS%20lookup.%20One%202960%20switch%20SW1.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20server%20SRV1%20on%20SW1%20F0%2F2%20at%20192.168.1.100%2C%20mask%20255.255.255.0.%20SRV1%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Hello%20from%20SRV1%20and%20DNS%20with%20an%20A%20record%20for%20www.lab.local%20pointing%20to%20192.168.1.100.%20PC1%20uses%20192.168.1.100%20as%20its%20DNS%20server.%20PC1%20must%20open%20www.lab.local%20in%20its%20web%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=06-tcp-udp-web-dns-simulation-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |

## Tasks

Open the start file and:

1. Give PC1 192.168.1.10/24 and SRV1 192.168.1.100/24, with SRV1 as PC1's DNS server.
2. On SRV1, Services > DNS: turn it on and add an A record www.lab.local to 192.168.1.100.
3. On SRV1, Services > HTTP: edit index.html to say Hello from SRV1.
4. Switch to simulation mode, filter on DNS, TCP and HTTP, and open http://www.lab.local from PC1's web browser.

## Check your work

1. On PC1, Desktop > Web Browser: `http://www.lab.local`. The page Hello from SRV1.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC1, Desktop > Command Prompt: `nslookup www.lab.local`. Address 192.168.1.100 from server 192.168.1.100.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. In simulation mode, open the first DNS event, then read the event list. The DNS query is UDP to port 53. TCP events go from PC1 to SRV1 and back before the first HTTP event.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- DNS answers ride UDP, but a large answer or a zone transfer uses TCP port 53.
- TCP is connection-oriented with sequence numbers and acknowledgments. UDP has neither.

<details>
<summary>Hints</summary>

- Turn DNS on in SRV1's Services tab: Packet Tracer ships it off.
- In simulation mode, Edit Filters to show only DNS, TCP and HTTP.
- Click an event's colored box to see its OSI layers.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
!
interface FastEthernet0/2
 switchport mode access
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `nslookup www.lab.local` times out on PC1, and `ipconfig /all` shows the DNS server 192.168.1.1. **Fix:** Set PC1's DNS server to 192.168.1.100 (it was 192.168.1.1, which does not exist).

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** SRV1's Services > DNS lists www.lab.local as 192.168.1.101, an address no device has, so the page stays closed after the first fix. **Fix:** On SRV1's DNS service, point the A record to 192.168.1.100.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../foundations/03-switching-mac-address-table/) · [All CCNA labs](../../README.md) · [Next →](../../foundations/32-ntp-client-server/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20TCP%20and%20UDP%20with%20a%20web%20page%20and%20a%20DNS%20lookup.%20One%202960%20switch%20SW1.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20server%20SRV1%20on%20SW1%20F0%2F2%20at%20192.168.1.100%2C%20mask%20255.255.255.0.%20SRV1%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Hello%20from%20SRV1%20and%20DNS%20with%20an%20A%20record%20for%20www.lab.local%20pointing%20to%20192.168.1.100.%20PC1%20uses%20192.168.1.100%20as%20its%20DNS%20server.%20PC1%20must%20open%20www.lab.local%20in%20its%20web%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=06-tcp-udp-web-dns-simulation-bottom).
