# 3. How a switch learns: the MAC address table, flooding and aging: Cisco Packet Tracer lab (.pkt)

English · [Español](../../es/03-switch-tabla-de-direcciones-mac/) · [Português](../../pt/03-switch-tabela-de-enderecos-mac/)

![Packet Tracer workspace of the lab: SW1, SW2, PC1, PC2, PC3, PC4](images/topology.png)

Four PCs on two switches: watch the MAC address table fill as frames arrive, flood when an address is unknown, and age out.

**Section:** Foundations · **Level:** ⭐ · **Time:** about 20 minutes

**CCNA 200-301 v2.0:** Not named in the v2.0 topics: still the base under them.

**v1.1, last test day 2 February 2027:** 1.13 (Switching concepts).

## What you learn

- How a switch learns a source MAC address on the port a frame came in on
- When a switch floods a frame and when it forwards it out one port
- Read, clear and time the MAC address table

## Download

| File | What it is |
|---|---|
| [`switching-mac-address-table-start.pkt`](switching-mac-address-table-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`switching-mac-address-table-solution.pkt`](switching-mac-address-table-solution.pkt) | The finished lab |
| [`switching-mac-address-table-broken.pkt`](switching-mac-address-table-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20how%20a%20switch%20learns%20MAC%20addresses.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20addresses%20192.168.1.11%20to%20192.168.1.14%20in%20192.168.1.0%2F24.%20Both%20switches%20have%20mac%20address-table%20aging-time%20600.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=03-switching-mac-address-table-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Video

[Cisco Packet Tracer: How a Switch Learns MAC Addresses (CCNA v2.0 Lesson 2)](https://www.youtube.com/watch?v=xtElorRigVA) steps through this lab frame by frame in simulation mode, then finds both faults in the broken file.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tasks

Open the start file and:

1. Give PC1 to PC4 the addresses 192.168.1.11 to 192.168.1.14 with the mask 255.255.255.0.
2. On both switches, set `mac address-table aging-time 600`.
3. Run `show mac address-table` on SW1 before any traffic, then ping PC4 from PC1 and run it again.
4. Clear the table with `clear mac address-table dynamic` and watch it fill again in simulation mode.

## Check your work

1. On PC1, Desktop > Command Prompt: `ping 192.168.1.14`. Replies from PC4.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On SW1, right after the ping: `show mac address-table`. PC1's MAC on F0/1 and PC4's MAC on G0/1, all DYNAMIC.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

## Common exam traps

- A switch learns from the source address and forwards by the destination address.
- An unknown unicast is flooded out every port in the VLAN except the one it came in on.

<details>
<summary>Hints</summary>

- The table is empty until a PC sends a frame: ping first, then look.
- Every MAC learned through SW2 sits on SW1's G0/1 port.
- In simulation mode, filter on ARP and ICMP to watch the first frame flood.
- Packet Tracer can empty the table in less than a minute, even with 600 seconds set, and it has no `show mac address-table aging-time`. Read the setting in `show running-config`.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
mac address-table aging-time 600
```

**SW2**

```
hostname SW2
mac address-table aging-time 600
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1 and PC2 cannot reach PC3 or PC4, and SW1 learns no MAC address on G0/1. **Fix:** On SW2 G0/1, `no shutdown`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC3 cannot ping even PC4, on its own switch. **Fix:** Give PC3 192.168.1.13 with the mask 255.255.255.0 (it was 192.168.1.130/25, a different subnet).

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../5-ai-and-network-operations/50-network-controller-sdn/) · [All CCNA labs](../../README.md) · [Next →](../../foundations/06-tcp-udp-web-dns-simulation/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20how%20a%20switch%20learns%20MAC%20addresses.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20addresses%20192.168.1.11%20to%20192.168.1.14%20in%20192.168.1.0%2F24.%20Both%20switches%20have%20mac%20address-table%20aging-time%20600.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=03-switching-mac-address-table-bottom).
