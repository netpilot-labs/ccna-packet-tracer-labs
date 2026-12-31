# 16. EtherChannel with LACP, layer 2 and layer 3: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/16-etherchannel-lacp-capa-2-y-capa-3/) · [Português](../../pt/16-etherchannel-lacp-camada-2-e-camada-3/)

![Packet Tracer workspace of the lab: SW1, MLS1, MLS2, PC1, PC2](images/topology.png)

A layer 2 LACP EtherChannel trunk joins a 2960 to a 3560, and a layer 3 LACP EtherChannel with its own address joins two 3560s.

**Section:** 2. Switching and Network Access · **Level:** ⭐⭐ · **Time:** about 35 minutes

**CCNA 200-301 v2.0:** 2.1.c (LACP EtherChannel).

**v1.1, last test day 2 February 2027:** 2.4 (EtherChannel (LACP)).

## What you learn

- Bundle two links into a layer 2 EtherChannel with LACP
- Build a routed (layer 3) port-channel with an IP address
- Read `show etherchannel summary` and match the LACP modes on both ends

## Download

| File | What it is |
|---|---|
| [`etherchannel-lacp-layer-2-layer-3-start.pkt`](etherchannel-lacp-layer-2-layer-3-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`etherchannel-lacp-layer-2-layer-3-solution.pkt`](etherchannel-lacp-layer-2-layer-3-solution.pkt) | The finished lab |
| [`etherchannel-lacp-layer-2-layer-3-broken.pkt`](etherchannel-lacp-layer-2-layer-3-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20LACP%20EtherChannel%20lab%2C%20layer%202%20and%20layer%203.%20One%202960%20switch%20SW1%20and%20two%203560-24PS%20multilayer%20switches%20MLS1%20and%20MLS2.%20Layer%202%3A%20SW1%20G0%2F1%20and%20G0%2F2%20to%20MLS1%20G0%2F1%20and%20G0%2F2%20bundled%20as%20Port-channel%201%20with%20channel-group%201%20mode%20active%20on%20both%20sides%2C%20an%20802.1Q%20trunk.%20Layer%203%3A%20MLS1%20F0%2F23%20and%20F0%2F24%20to%20MLS2%20F0%2F23%20and%20F0%2F24%20bundled%20as%20Port-channel%202%20with%20no%20switchport%2C%2010.0.0.1%2F30%20on%20MLS1%20and%2010.0.0.2%2F30%20on%20MLS2%2C%20channel-group%202%20mode%20active%20on%20MLS1%20and%20mode%20passive%20on%20MLS2.%20VLAN%2010%20on%20SW1%20and%20MLS1%2C%20MLS1%20SVI%20Vlan10%20192.168.10.1%2F24%2C%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11.%20VLAN%2020%20on%20MLS2%2C%20MLS2%20SVI%20Vlan20%20192.168.20.1%2F24%2C%20PC2%20on%20MLS2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11.%20Both%20multilayer%20switches%20have%20ip%20routing%20and%20a%20static%20route%20to%20the%20other%27s%20LAN%20over%2010.0.0.0%2F30.%20PC1%20pings%20PC2.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=16-etherchannel-lacp-layer-2-layer-3-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-16: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| MLS1 | 3560-24PS | Layer 3 switch |
| MLS2 | 3560-24PS | Layer 3 switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tasks

Open the start file and:

1. On SW1 G0/1 and G0/2 and MLS1 G0/1 and G0/2: `channel-group 1 mode active`, then make Port-channel 1 a trunk.
2. Create VLAN 10 on SW1 and MLS1, put SW1 F0/1 in it, and give MLS1 interface Vlan10 192.168.10.1/24.
3. On MLS1 and MLS2 F0/23 and F0/24: `no switchport`, then `channel-group 2 mode active` on MLS1 and `mode passive` on MLS2.
4. Give Port-channel 2 `no switchport` and 10.0.0.1/30 on MLS1, 10.0.0.2/30 on MLS2.
5. On MLS2, create VLAN 20, put F0/1 in it and give interface Vlan20 192.168.20.1/24.
6. Turn on `ip routing` on both and add a static route to the other LAN. Give PC1 192.168.10.11/24 with gateway 192.168.10.1 and PC2 192.168.20.11/24 with gateway 192.168.20.1, then ping PC2 from PC1.

## Check your work

1. On SW1: `show etherchannel summary`. Po1(SU) with protocol LACP and Gig0/1(P), Gig0/2(P).

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On MLS1: `show etherchannel summary`. Po1(SU) with Gig0/1(P) and Gig0/2(P), Po2(RU) with Fa0/23(P) and Fa0/24(P).

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On PC1, Desktop > Command Prompt: `ping 192.168.20.11`. Replies from PC2. The first one or two can time out.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- `mode on` forces a bundle with no LACP at all, so it never forms with a side running LACP.
- A port in (s) suspended or (I) stand-alone in `show etherchannel summary` carries no traffic in the bundle.

<details>
<summary>Hints</summary>

- S in (SU) means layer 2, R in (RU) means layer 3, U means in use.
- Set `no switchport` on the member ports before the channel-group for a layer 3 bundle.
- active with active or active with passive forms a bundle. On real switches passive with passive never does.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
!
vlan 10
 name USERS10
interface Port-channel1
 switchport mode trunk
interface GigabitEthernet0/1
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface GigabitEthernet0/2
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
!
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
!
end
```

**MLS1**

```
hostname MLS1
!
ip routing
!
vlan 10
 name USERS10
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Port-channel2
 no switchport
 ip address 10.0.0.1 255.255.255.252
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface GigabitEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface FastEthernet0/23
 no switchport
 no ip address
 channel-group 2 mode active
 no shutdown
interface FastEthernet0/24
 no switchport
 no ip address
 channel-group 2 mode active
 no shutdown
!
!
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
ip route 192.168.20.0 255.255.255.0 10.0.0.2
!
end
```

**MLS2**

```
hostname MLS2
!
ip routing
!
vlan 20
 name USERS20
interface Port-channel2
 no switchport
 ip address 10.0.0.2 255.255.255.252
interface FastEthernet0/23
 no switchport
 no ip address
 channel-group 2 mode passive
 no shutdown
interface FastEthernet0/24
 no switchport
 no ip address
 channel-group 2 mode passive
 no shutdown
!
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 20
 no shutdown
!
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
ip route 192.168.10.0 255.255.255.0 10.0.0.1
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `show etherchannel summary` on SW1 lists Gig0/1(P) but not Gig0/2. On MLS1, Gig0/2 is (I), stand-alone. **Fix:** On SW1 G0/2, `channel-group 1 mode active` (it was mode on).

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** PC1 cannot ping PC2. `show etherchannel summary` on MLS1 still shows Po2(RU), but MLS1 cannot ping 10.0.0.2. **Fix:** On MLS2 interface Port-channel 2, `ip address 10.0.0.2 255.255.255.252` (it was 10.0.0.6, in another subnet).

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/53-root-guard-storm-control/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/18-ip-phones-voice-vlan/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20LACP%20EtherChannel%20lab%2C%20layer%202%20and%20layer%203.%20One%202960%20switch%20SW1%20and%20two%203560-24PS%20multilayer%20switches%20MLS1%20and%20MLS2.%20Layer%202%3A%20SW1%20G0%2F1%20and%20G0%2F2%20to%20MLS1%20G0%2F1%20and%20G0%2F2%20bundled%20as%20Port-channel%201%20with%20channel-group%201%20mode%20active%20on%20both%20sides%2C%20an%20802.1Q%20trunk.%20Layer%203%3A%20MLS1%20F0%2F23%20and%20F0%2F24%20to%20MLS2%20F0%2F23%20and%20F0%2F24%20bundled%20as%20Port-channel%202%20with%20no%20switchport%2C%2010.0.0.1%2F30%20on%20MLS1%20and%2010.0.0.2%2F30%20on%20MLS2%2C%20channel-group%202%20mode%20active%20on%20MLS1%20and%20mode%20passive%20on%20MLS2.%20VLAN%2010%20on%20SW1%20and%20MLS1%2C%20MLS1%20SVI%20Vlan10%20192.168.10.1%2F24%2C%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11.%20VLAN%2020%20on%20MLS2%2C%20MLS2%20SVI%20Vlan20%20192.168.20.1%2F24%2C%20PC2%20on%20MLS2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11.%20Both%20multilayer%20switches%20have%20ip%20routing%20and%20a%20static%20route%20to%20the%20other%27s%20LAN%20over%2010.0.0.0%2F30.%20PC1%20pings%20PC2.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=16-etherchannel-lacp-layer-2-layer-3-bottom).
