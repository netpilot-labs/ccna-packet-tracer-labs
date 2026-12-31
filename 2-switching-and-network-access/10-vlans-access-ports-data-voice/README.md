# 10. VLANs: access ports for data and voice: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/10-vlans-puertos-de-acceso-datos-y-voz/) · [Português](../../pt/10-vlans-portas-de-acesso-dados-e-voz/)

![Packet Tracer workspace of the lab: SW1, PC-S1, PC-S2, PC-E1, PC-E2](images/topology.png)

One 2960 switch splits four PCs into two VLANs, with a voice VLAN on every PC port ready for an IP phone.

**Section:** 2. Switching and Network Access · **Level:** ⭐ · **Time:** about 25 minutes

**CCNA 200-301 v2.0:** 2.2.a (Ports for desktops and printers), 2.2.c (Ports for IP phones).

**v1.1, last test day 2 February 2027:** 2.1 (VLANs).

## What you learn

- Create named VLANs and put access ports in them
- Add a voice VLAN to an access port beside its data VLAN
- Read `show vlan brief` and `show interfaces switchport` to find a port in the wrong place

## Download

| File | What it is |
|---|---|
| [`vlans-access-ports-data-voice-start.pkt`](vlans-access-ports-data-voice-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`vlans-access-ports-data-voice-solution.pkt`](vlans-access-ports-data-voice-solution.pkt) | The finished lab |
| [`vlans-access-ports-data-voice-broken.pkt`](vlans-access-ports-data-voice-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLAN%20lab%20with%20access%20ports%20for%20data%20and%20voice.%20One%202960%20switch%20SW1%20and%20four%20PCs.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2050%20VOICE.%20PC-S1%20and%20PC-S2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20192.168.10.11%20and%20.12%2C%20PC-E1%20and%20PC-E2%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20192.168.20.11%20and%20.12.%20F0%2F1%20to%20F0%2F4%20are%20static%20access%20ports%20with%20switchport%20voice%20vlan%2050.%20Every%20unused%20port%20from%20F0%2F5%20to%20F0%2F24%20and%20G0%2F1%20to%20G0%2F2%20is%20shut%20down.%20PCs%20in%20the%20same%20VLAN%20ping%20each%20other%2C%20and%20PCs%20in%20different%20VLANs%20cannot.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=10-vlans-access-ports-data-voice-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| PC-S1 | PC-PT | PC |
| PC-S2 | PC-PT | PC |
| PC-E1 | PC-PT | PC |
| PC-E2 | PC-PT | PC |

## Tasks

Open the start file and:

1. On SW1, create VLAN 10 SALES, VLAN 20 ENG and VLAN 50 VOICE.
2. Make F0/1 to F0/4 static access ports: F0/1 and F0/2 in VLAN 10, F0/3 and F0/4 in VLAN 20.
3. Add `switchport voice vlan 50` to F0/1 to F0/4.
4. Shut down every unused port: F0/5 to F0/24, G0/1 and G0/2.
5. Give PC-S1 and PC-S2 192.168.10.11 and .12, PC-E1 and PC-E2 192.168.20.11 and .12, all /24.
6. Ping inside each VLAN, then try a ping across VLANs.

## Check your work

1. On PC-S1, Desktop > Command Prompt: `ping 192.168.10.12`, then `ping 192.168.20.11`. Replies from PC-S2. The ping to PC-E1 fails: there is no router between the VLANs.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On SW1: `show vlan brief`. VLAN 10 SALES with Fa0/1 and Fa0/2, VLAN 20 ENG with Fa0/3 and Fa0/4, VLAN 50 VOICE listed.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On SW1: `show interfaces f0/1 switchport`. Administrative Mode: static access, Access Mode VLAN: 10 (SALES), Voice VLAN: 50.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- A port listed under VLAN 1 in `show vlan brief` was never moved, whatever its PC's address says.
- A shut down port does not show in `show vlan brief` as missing: check `show interfaces status` for disabled.

<details>
<summary>Hints</summary>

- `interface range f0/1 - 2` sets both ports at once.
- A voice VLAN line does not change the access VLAN: a port carries both.
- A PC in VLAN 10 never answers a PC in VLAN 20 without a router, even with the right addresses.

</details>

<details>
<summary>Full solution configs</summary>

**SW1**

```
hostname SW1
!
vlan 10
 name SALES
vlan 20
 name ENG
vlan 50
 name VOICE
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 50
 spanning-tree portfast
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 50
 spanning-tree portfast
!
interface FastEthernet0/5
 shutdown
interface FastEthernet0/6
 shutdown
interface FastEthernet0/7
 shutdown
interface FastEthernet0/8
 shutdown
interface FastEthernet0/9
 shutdown
interface FastEthernet0/10
 shutdown
interface FastEthernet0/11
 shutdown
interface FastEthernet0/12
 shutdown
interface FastEthernet0/13
 shutdown
interface FastEthernet0/14
 shutdown
interface FastEthernet0/15
 shutdown
interface FastEthernet0/16
 shutdown
interface FastEthernet0/17
 shutdown
interface FastEthernet0/18
 shutdown
interface FastEthernet0/19
 shutdown
interface FastEthernet0/20
 shutdown
interface FastEthernet0/21
 shutdown
interface FastEthernet0/22
 shutdown
interface FastEthernet0/23
 shutdown
interface FastEthernet0/24
 shutdown
!
interface GigabitEthernet0/1
 shutdown
interface GigabitEthernet0/2
 shutdown
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC-S1 cannot ping PC-S2, though both have 192.168.10.x addresses. **Fix:** On SW1 F0/2, `switchport access vlan 10` (it was in VLAN 20).

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** `show interfaces f0/3 switchport` shows Voice VLAN: none, so a phone on that port would land in the data VLAN. **Fix:** On SW1 F0/3, `switchport voice vlan 50`.

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** PC-E2 cannot ping PC-E1, and `show interfaces status` lists Fa0/4 disabled. **Fix:** On SW1 F0/4, `no shutdown`.

   ![Symptom 3](images/fault-3.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLAN%20lab%20with%20access%20ports%20for%20data%20and%20voice.%20One%202960%20switch%20SW1%20and%20four%20PCs.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2050%20VOICE.%20PC-S1%20and%20PC-S2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20192.168.10.11%20and%20.12%2C%20PC-E1%20and%20PC-E2%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20192.168.20.11%20and%20.12.%20F0%2F1%20to%20F0%2F4%20are%20static%20access%20ports%20with%20switchport%20voice%20vlan%2050.%20Every%20unused%20port%20from%20F0%2F5%20to%20F0%2F24%20and%20G0%2F1%20to%20G0%2F2%20is%20shut%20down.%20PCs%20in%20the%20same%20VLAN%20ping%20each%20other%2C%20and%20PCs%20in%20different%20VLANs%20cannot.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=10-vlans-access-ports-data-voice-bottom).
