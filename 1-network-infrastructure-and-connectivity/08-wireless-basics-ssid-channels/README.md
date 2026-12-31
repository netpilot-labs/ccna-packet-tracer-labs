# 8. Wireless basics: SSID, channels and a home router: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/08-redes-inalambricas-wifi-ssid-canales/) · [Português](../../pt/08-redes-sem-fio-wifi-ssid-canais/)

![Packet Tracer workspace of the lab: PC1, HOME-RTR, Laptop1, Phone1](images/topology.png)

A home router with one SSID and WPA2-PSK, a laptop and a phone on Wi-Fi, and one wired PC. You set channel 6 yourself.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐ · **Time:** about 20 minutes

**CCNA 200-301 v2.0:** 1.5 (Wireless principles), 1.6 (Wired and wireless client connectivity).

**v1.1, last test day 2 February 2027:** 1.11 (Wireless principles).

## What you learn

- What an SSID, a channel and a pre-shared key do
- Why 2.4 GHz channels 1, 6 and 11 do not overlap
- Join wireless clients and check they got an address

## Download

| File | What it is |
|---|---|
| [`wireless-basics-ssid-channels-start.pkt`](wireless-basics-ssid-channels-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`wireless-basics-ssid-channels-solution.pkt`](wireless-basics-ssid-channels-solution.pkt) | The finished lab |
| [`wireless-basics-ssid-channels-broken.pkt`](wireless-basics-ssid-channels-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20basics%20lab.%20One%20HomeRouter-PT-AC%20named%20HOME-RTR%20with%20LAN%20192.168.0.1%2F24%20handing%20out%20addresses%20by%20DHCP%2C%20wireless%20SSID%20HOME-LAB%20on%202.4%20GHz%20channel%206%20with%20WPA2-PSK%20key%20Practice2026.%20Two%20wireless%20clients%2C%20Laptop1%20and%20Phone1%2C%20join%20HOME-LAB%20and%20get%20addresses%20by%20DHCP.%20One%20wired%20PC%2C%20PC1%2C%20on%20the%20home%20router%27s%20Ethernet%201%20port%2C%20also%20by%20DHCP.%20Every%20client%20must%20ping%20192.168.0.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=08-wireless-basics-ssid-channels-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| PC1 | PC-PT | PC |
| HOME-RTR | HomeRouter-PT-AC | WirelessRouterNewGeneration |
| Laptop1 | Laptop-PT | Laptop |
| Phone1 | SMARTPHONE-PT | Smartphone |

## Tasks

Open the start file and:

1. On HOME-RTR, GUI > Wireless > Basic Wireless Settings: set the 2.4 GHz SSID HOME-LAB and Standard Channel 6, then save.
2. Under wireless security, choose WPA2 Personal with the key Practice2026.
3. Check the LAN is 192.168.0.1/24 with the DHCP server on.
4. On Laptop1 and Phone1, Config > Wireless0: replace the SSID there with HOME-LAB, then set WPA2-PSK and the key, with DHCP.
5. Set PC1 to DHCP and ping 192.168.0.1 from each client.

## Check your work

1. Look at the workspace. Wireless signal lines from HOME-RTR to Laptop1 and Phone1.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On Laptop1, Desktop > Command Prompt: `ipconfig`, then `ping 192.168.0.1`. A 192.168.0.x address and replies from the router.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On HOME-RTR, GUI > Status > Wireless Network. Then Status > Local Network > DHCP Client Table. Under Wireless 2.4G, the SSID HOME-LAB and WPA2 Personal. The client table lists three addresses, without device names. The solution file opens on channel 1, as in these pictures. In your own lab, Standard Channel is the 6 you set in task 1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

   ![In Packet Tracer: Check your work 3](images/check-3c.png)

## Common exam traps

- Hiding the SSID is not security: WPA2 with a strong key is.
- On 2.4 GHz only channels 1, 6 and 11 do not overlap in the 20 MHz plan.

<details>
<summary>Hints</summary>

- The SSID and the key must match on the router and on the client, letter for letter.
- In Packet Tracer the wireless line appears only once the client has joined.
- A client that joined but shows 169.254.x did not get DHCP.

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** Laptop1 shows no wireless line to HOME-RTR. **Fix:** On Laptop1, set the key to Practice2026 (it was Practice2025).

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** Phone1 shows no wireless line to HOME-RTR. **Fix:** On Phone1, set the SSID to HOME-LAB (it was HOME-LAB2).

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/) · [All CCNA labs](../../README.md) · [Next →](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20basics%20lab.%20One%20HomeRouter-PT-AC%20named%20HOME-RTR%20with%20LAN%20192.168.0.1%2F24%20handing%20out%20addresses%20by%20DHCP%2C%20wireless%20SSID%20HOME-LAB%20on%202.4%20GHz%20channel%206%20with%20WPA2-PSK%20key%20Practice2026.%20Two%20wireless%20clients%2C%20Laptop1%20and%20Phone1%2C%20join%20HOME-LAB%20and%20get%20addresses%20by%20DHCP.%20One%20wired%20PC%2C%20PC1%2C%20on%20the%20home%20router%27s%20Ethernet%201%20port%2C%20also%20by%20DHCP.%20Every%20client%20must%20ping%20192.168.0.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=08-wireless-basics-ssid-channels-bottom).
