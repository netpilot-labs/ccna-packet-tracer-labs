# 4. IPv4 addressing, private ranges and checking a client's IP settings: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/04-direccionamiento-ipv4-direcciones-privadas/) · [Português](../../pt/04-enderecamento-ipv4-enderecos-privados/)

![Packet Tracer workspace of the lab: R1, SW1, SW2, PC-A1, PC-A2, PC-B1, Laptop-B2](images/topology.png)

One router joins two private networks, 10.1.1.0/24 and 172.16.1.0/24: address each host and read its settings the way you would on a real client.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐ · **Time:** about 25 minutes

**CCNA 200-301 v2.0:** 1.3 (IPv4 addressing and subnetting), 1.6 (Wired and wireless client connectivity).

**v1.1, last test day 2 February 2027:** 1.6 (IPv4 addressing and subnetting), 1.7 (Private IPv4 addressing), 1.10 (Client IP settings).

## What you learn

- The three private IPv4 ranges and where 10.x and 172.16.x fit
- Network, host and broadcast addresses of a /24
- Check a host's address, mask, gateway and DNS with `ipconfig /all`

## Download

| File | What it is |
|---|---|
| [`ipv4-addressing-private-ranges-client-ip-start.pkt`](ipv4-addressing-private-ranges-client-ip-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ipv4-addressing-private-ranges-client-ip-solution.pkt`](ipv4-addressing-private-ranges-client-ip-solution.pkt) | The finished lab |
| [`ipv4-addressing-private-ranges-client-ip-broken.pkt`](ipv4-addressing-private-ranges-client-ip-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20IPv4%20addressing%2C%20private%20ranges%20and%20client%20IP%20settings.%20One%202911%20router%20R1.%20R1%20G0%2F0%20to%20switch%20SW1%20G0%2F1%20with%20the%20LAN%2010.1.1.0%2F24%2C%20R1%20at%2010.1.1.1%2C%20PC-A1%20on%20SW1%20F0%2F1%20at%2010.1.1.10%20and%20PC-A2%20on%20SW1%20F0%2F2%20at%2010.1.1.11.%20R1%20G0%2F1%20to%20switch%20SW2%20G0%2F1%20with%20the%20LAN%20172.16.1.0%2F24%2C%20R1%20at%20172.16.1.1%2C%20PC-B1%20on%20SW2%20F0%2F1%20at%20172.16.1.10%20and%20Laptop-B2%20on%20SW2%20F0%2F2%20at%20172.16.1.11.%20SW1%20and%20SW2%20are%202960%20switches.%20Every%20host%20uses%20its%20LAN%27s%20.1%20as%20the%20default%20gateway%20and%2010.1.1.1%20as%20the%20DNS%20server.%20Every%20host%20must%20ping%20every%20other%20host.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=04-ipv4-addressing-private-ranges-client-ip-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| Laptop-B2 | Laptop-PT | Laptop |

## Tasks

Open the start file and:

1. On R1, address G0/0 10.1.1.1/24 and G0/1 172.16.1.1/24 and bring both up.
2. Give PC-A1 and PC-A2 10.1.1.10 and .11, PC-B1 and Laptop-B2 172.16.1.10 and .11, each with its LAN's .1 as the gateway and 10.1.1.1 as DNS.
3. On each host, run `ipconfig /all` and write down its address, mask and gateway.
4. Ping across the router from each LAN to the other.

## Check your work

1. On PC-A1, Desktop > Command Prompt: `ping 172.16.1.10` and `ping 172.16.1.11`. Replies from both hosts in the other LAN.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On PC-B1: `ipconfig /all`. IPv4 address 172.16.1.10, mask 255.255.255.0, default gateway 172.16.1.1, DNS 10.1.1.1.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1: `show ip interface brief`. G0/0 10.1.1.1 and G0/1 172.16.1.1, both up/up.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- 172.32.0.1 is not private: the 172 range ends at 172.31.255.255.
- In a /24 the first address is the network and the last the broadcast: neither goes on a host.

<details>
<summary>Hints</summary>

- The private ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16.
- A host with the right address but the wrong gateway still pings its own LAN.
- `ipconfig /all` on a Packet Tracer PC shows the same fields as on Windows.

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
 description LAN A 10.1.1.0/24
 ip address 10.1.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 description LAN B 172.16.1.0/24
 ip address 172.16.1.1 255.255.255.0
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
!
interface FastEthernet0/2
 switchport mode access
!
end
```

**SW2**

```
hostname SW2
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

1. **Symptom:** PC-A2 cannot ping anything, not even PC-A1. **Fix:** Give PC-A2 10.1.1.11 (it was 10.1.2.11, outside its LAN).

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC-B1 pings Laptop-B2 but nothing in 10.1.1.0/24. **Fix:** Set PC-B1's default gateway to 172.16.1.1 (it was 172.16.1.254).

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/) · [All CCNA labs](../../README.md) · [Next →](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20IPv4%20addressing%2C%20private%20ranges%20and%20client%20IP%20settings.%20One%202911%20router%20R1.%20R1%20G0%2F0%20to%20switch%20SW1%20G0%2F1%20with%20the%20LAN%2010.1.1.0%2F24%2C%20R1%20at%2010.1.1.1%2C%20PC-A1%20on%20SW1%20F0%2F1%20at%2010.1.1.10%20and%20PC-A2%20on%20SW1%20F0%2F2%20at%2010.1.1.11.%20R1%20G0%2F1%20to%20switch%20SW2%20G0%2F1%20with%20the%20LAN%20172.16.1.0%2F24%2C%20R1%20at%20172.16.1.1%2C%20PC-B1%20on%20SW2%20F0%2F1%20at%20172.16.1.10%20and%20Laptop-B2%20on%20SW2%20F0%2F2%20at%20172.16.1.11.%20SW1%20and%20SW2%20are%202960%20switches.%20Every%20host%20uses%20its%20LAN%27s%20.1%20as%20the%20default%20gateway%20and%2010.1.1.1%20as%20the%20DNS%20server.%20Every%20host%20must%20ping%20every%20other%20host.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=04-ipv4-addressing-private-ranges-client-ip-bottom).
