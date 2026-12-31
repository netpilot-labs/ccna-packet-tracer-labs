# 7. IPv6 addressing: global, link-local, unique local and EUI-64: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/07-direccionamiento-ipv6-link-local-eui-64/) · [Português](../../pt/07-enderecamento-ipv6-link-local-eui-64/)

![Packet Tracer workspace of the lab: R1, SW1, SW2, PC1, PC2](images/topology.png)

One router, two IPv6 LANs: a global, a unique local and a link-local address on one interface, and an EUI-64 address on the other.

**Section:** 1. Network Infrastructure and Connectivity · **Level:** ⭐⭐ · **Time:** about 30 minutes

**CCNA 200-301 v2.0:** 1.4 (IPv6 addressing and prefixes).

**v1.1, last test day 2 February 2027:** 1.8 (IPv6 addressing and prefix), 1.9 (IPv6 address types).

## What you learn

- Global unicast, unique local and link-local addresses side by side
- How EUI-64 builds the interface ID from the MAC address
- Why a link-local gateway works for every host on a LAN

## Download

| File | What it is |
|---|---|
| [`ipv6-addressing-link-local-eui64-start.pkt`](ipv6-addressing-link-local-eui64-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ipv6-addressing-link-local-eui64-solution.pkt`](ipv6-addressing-link-local-eui64-solution.pkt) | The finished lab |
| [`ipv6-addressing-link-local-eui64-broken.pkt`](ipv6-addressing-link-local-eui64-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20IPv6%20addressing%20lab.%20One%202911%20router%20R1%20with%20ipv6%20unicast-routing.%20R1%20G0%2F0%20to%202960%20switch%20SW1%20G0%2F1%3A%20global%202001%3Adb8%3Aacad%3A1%3A%3A1%2F64%2C%20unique%20local%20fd00%3Aacad%3A1%3A%3A1%2F64%20and%20link-local%20fe80%3A%3A1.%20R1%20G0%2F1%20to%202960%20switch%20SW2%20G0%2F1%3A%20global%20from%202001%3Adb8%3Aacad%3A2%3A%3A%2F64%20with%20eui-64%20and%20link-local%20fe80%3A%3A1.%20PC1%20on%20SW1%20F0%2F1%20has%20the%20static%20address%202001%3Adb8%3Aacad%3A1%3A%3A10%2F64%20and%20PC2%20on%20SW2%20F0%2F1%20has%202001%3Adb8%3Aacad%3A2%3A%3A10%2F64%2C%20both%20with%20the%20gateway%20fe80%3A%3A1.%20PC1%20must%20ping%20PC2%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=07-ipv6-addressing-link-local-eui64-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. On R1, turn on `ipv6 unicast-routing`.
2. On R1 G0/0, add 2001:db8:acad:1::1/64, fd00:acad:1::1/64 and `ipv6 address fe80::1 link-local`. Bring the interface up with `no shutdown`.
3. On R1 G0/1, add `ipv6 address 2001:db8:acad:2::/64 eui-64` and the link-local fe80::1. Bring the interface up with `no shutdown`.
4. Give PC1 2001:db8:acad:1::10/64 and PC2 2001:db8:acad:2::10/64, both with the gateway fe80::1.
5. Ping PC2 from PC1.

## Check your work

1. On PC1, Desktop > Command Prompt: `ping 2001:db8:acad:2::10`. Replies from PC2.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R1: `show ipv6 interface brief`. G0/0 with FE80::1, 2001:DB8:ACAD:1::1 and FD00:ACAD:1::1. G0/1 with FE80::1 and 2001:DB8:ACAD:2::1: Packet Tracer builds this EUI-64 address from the link-local you set by hand, not from the MAC.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC2: `ipconfig`. IPv6 address 2001:db8:acad:2::10 and default gateway FE80::1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- fe80::/10 never leaves the link, fd00::/8 is the unique local range, 2000::/3 is global.
- `::` can stand in for one run of zero groups only once in an address.

<details>
<summary>Hints</summary>

- EUI-64 splits the 48-bit MAC, inserts FFFE in the middle and flips the seventh bit.
- The same link-local fe80::1 can sit on every interface: it only has to be unique on its own link.
- Without `ipv6 unicast-routing` the router answers pings but forwards nothing.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 description to SW1
 no shutdown
 ipv6 address 2001:db8:acad:1::1/64
 ipv6 address fd00:acad:1::1/64
 ipv6 address fe80::1 link-local
!
interface GigabitEthernet0/1
 description to SW2
 no shutdown
 ipv6 address 2001:db8:acad:2::/64 eui-64
 ipv6 address fe80::1 link-local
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
interface GigabitEthernet0/1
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
interface GigabitEthernet0/1
 switchport mode access
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC1 pings fe80::1 and 2001:db8:acad:1::1 but not PC2. **Fix:** On R1, `ipv6 unicast-routing`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** After that fix PC1 still cannot reach PC2, and `ipconfig` on PC2 shows the gateway FE80::2. **Fix:** Set PC2's IPv6 gateway to fe80::1 (it was fe80::2).

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/) · [All CCNA labs](../../README.md) · [Next →](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20IPv6%20addressing%20lab.%20One%202911%20router%20R1%20with%20ipv6%20unicast-routing.%20R1%20G0%2F0%20to%202960%20switch%20SW1%20G0%2F1%3A%20global%202001%3Adb8%3Aacad%3A1%3A%3A1%2F64%2C%20unique%20local%20fd00%3Aacad%3A1%3A%3A1%2F64%20and%20link-local%20fe80%3A%3A1.%20R1%20G0%2F1%20to%202960%20switch%20SW2%20G0%2F1%3A%20global%20from%202001%3Adb8%3Aacad%3A2%3A%3A%2F64%20with%20eui-64%20and%20link-local%20fe80%3A%3A1.%20PC1%20on%20SW1%20F0%2F1%20has%20the%20static%20address%202001%3Adb8%3Aacad%3A1%3A%3A10%2F64%20and%20PC2%20on%20SW2%20F0%2F1%20has%202001%3Adb8%3Aacad%3A2%3A%3A10%2F64%2C%20both%20with%20the%20gateway%20fe80%3A%3A1.%20PC1%20must%20ping%20PC2%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=07-ipv6-addressing-link-local-eui64-bottom).
