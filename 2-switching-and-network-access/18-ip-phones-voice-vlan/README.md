# 18. IP phones on a voice VLAN: Cisco Packet Tracer lab for CCNA 2.0 (.pkt)

English · [Español](../../es/18-telefonos-ip-vlan-de-voz/) · [Português](../../pt/18-telefones-ip-vlan-de-voz/)

![Packet Tracer workspace of the lab: R1, SW1, PC1, PHONE1, PHONE2](images/topology.png)

Two 7960 IP phones on a 3560-24PS get their addresses and extensions from a 2811 router, on a voice VLAN beside the data VLAN.

**Section:** 2. Switching and Network Access · **Level:** ⭐⭐ · **Time:** about 40 minutes

**CCNA 200-301 v2.0:** 1.7 (DHCPv4 client, server and relay), 2.2.c (Ports for IP phones).

**v1.1, last test day 2 February 2027:** 1.1 (Network components), 2.1 (VLANs).

## What you learn

- Put phones and PCs on the same access ports with a data and a voice VLAN
- Hand out phone addresses with DHCP option 150 pointing at the call server
- Register phones to the router's telephony service and place a call

## Download

| File | What it is |
|---|---|
| [`ip-phones-voice-vlan-start.pkt`](ip-phones-voice-vlan-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ip-phones-voice-vlan-solution.pkt`](ip-phones-voice-vlan-solution.pkt) | The finished lab |
| [`ip-phones-voice-vlan-broken.pkt`](ip-phones-voice-vlan-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IP%20phones%20on%20a%20voice%20VLAN.%20One%202811%20router%20R1%20running%20the%20IP%20phone%20service%2C%20one%203560-24PS%20switch%20SW1%2C%20two%207960%20IP%20phones%20PHONE1%20and%20PHONE2%20and%20one%20PC%20PC1.%20R1%20Fa0%2F0%20to%20SW1%20G0%2F1%2C%20an%20802.1Q%20trunk%20with%20sub-interfaces%20Fa0%2F0.10%20%28data%20VLAN%2010%2C%2010.1.10.1%2F24%29%20and%20Fa0%2F0.20%20%28voice%20VLAN%2020%2C%2010.1.20.1%2F24%29.%20PHONE1%20on%20SW1%20F0%2F1%2C%20PHONE2%20on%20SW1%20F0%2F2%2C%20PC1%20on%20SW1%20F0%2F3.%20F0%2F1%20to%20F0%2F3%20are%20access%20ports%20in%20VLAN%2010%20with%20switchport%20voice%20vlan%2020.%20R1%20is%20the%20DHCP%20server%3A%20pool%20DATA%20for%2010.1.10.0%2F24%20with%20gateway%2010.1.10.1%2C%20pool%20VOICE%20for%2010.1.20.0%2F24%20with%20gateway%2010.1.20.1%20and%20option%20150%20ip%2010.1.20.1.%20telephony-service%20with%20max-ephones%202%2C%20max-dn%202%2C%20ip%20source-address%2010.1.20.1%20port%202000%20and%20auto%20assign%201%20to%202%2C%20ephone-dn%201%20number%201001%20and%20ephone-dn%202%20number%201002.%20Both%20phones%20register%20and%20call%20each%20other%2C%20PC1%20gets%20a%2010.1.10.x%20address.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=18-ip-phones-voice-vlan-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2811 | Router |
| SW1 | 3560-24PS | Layer 3 switch |
| PC1 | PC-PT | PC |
| PHONE1 | 7960 | IP phone |
| PHONE2 | 7960 | IP phone |

## Tasks

Open the start file and:

1. On SW1, create VLAN 10 and VLAN 20. Make F0/1 to F0/3 access ports in VLAN 10 with `switchport voice vlan 20`, and G0/1 a trunk.
2. On R1, add Fa0/0.10 (10.1.10.1/24) and Fa0/0.20 (10.1.20.1/24) with `encapsulation dot1Q` and bring up Fa0/0.
3. On R1, add DHCP pool DATA for 10.1.10.0/24 and pool VOICE for 10.1.20.0/24 with `option 150 ip 10.1.20.1`.
4. On R1, `telephony-service` with max-ephones 2, max-dn 2, `ip source-address 10.1.20.1 port 2000` and `auto assign 1 to 2`.
5. Add `ephone-dn 1` with number 1001 and `ephone-dn 2` with number 1002.
6. Wait for both phones to show their number, then call one from the other.

## Check your work

1. Click PHONE1, then PHONE2, GUI tab. One shows extension 1001 and the other 1002 (the order follows the order they register).

   ![In Packet Tracer: Check your work 1](images/check-1.png)

   ![In Packet Tracer: Check your work 1](images/check-1b.png)

2. On one phone, lift the handset and dial the other phone's extension. The other phone rings. Answer it and the call connects.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On SW1: `show interfaces f0/1 switchport`. On PC1, Desktop > Command Prompt: `ipconfig`. Access Mode VLAN: 10, Voice VLAN: 20. PC1 has a 10.1.10.x address with gateway 10.1.10.1.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

## Common exam traps

- A phone sends voice tagged in the voice VLAN and passes the PC behind it untagged in the access VLAN.
- `switchport voice vlan` on a trunk port does nothing: it belongs on access ports.

<details>
<summary>Hints</summary>

- The phones take power from the 3560-24PS port. A switch without PoE needs a power adapter on each phone.
- Option 150 tells the phone where its call server is. Without it the phone gets an address but no number.
- A phone can take a minute or two to register after a change.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
hostname R1
!
ip dhcp excluded-address 10.1.10.1
ip dhcp excluded-address 10.1.20.1
!
ip dhcp pool DATA
 network 10.1.10.0 255.255.255.0
 default-router 10.1.10.1
!
ip dhcp pool VOICE
 network 10.1.20.0 255.255.255.0
 default-router 10.1.20.1
 option 150 ip 10.1.20.1
!
interface FastEthernet0/0
 no ip address
 no shutdown
!
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.1.10.1 255.255.255.0
!
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.1.20.1 255.255.255.0
!
telephony-service
 max-ephones 2
 max-dn 2
 ip source-address 10.1.20.1 port 2000
 auto assign 1 to 2
!
ephone-dn 1
 number 1001
!
ephone-dn 2
 number 1002
!
end
```

**SW1**

```
hostname SW1
!
no ip routing
mls qos
!
vlan 10
 name DATA
vlan 20
 name VOICE
!
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust device cisco-phone
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust device cisco-phone
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust device cisco-phone
 spanning-tree portfast
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** Neither phone shows an extension. PHONE1 stops at Configuring CM List, though `show ip dhcp binding` on R1 has a 10.1.20.x lease. **Fix:** On R1's pool VOICE, `option 150 ip 10.1.20.1`.

   ![Symptom 1](images/fault-1.png)

   ![Symptom 1](images/fault-1b.png)

2. **Symptom:** PHONE2 stays at Configuring Vlan and shows no extension. **Fix:** On SW1 F0/2, `switchport voice vlan 20`.

   ![Symptom 2](images/fault-2.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/) · [All CCNA labs](../../README.md) · [Next →](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IP%20phones%20on%20a%20voice%20VLAN.%20One%202811%20router%20R1%20running%20the%20IP%20phone%20service%2C%20one%203560-24PS%20switch%20SW1%2C%20two%207960%20IP%20phones%20PHONE1%20and%20PHONE2%20and%20one%20PC%20PC1.%20R1%20Fa0%2F0%20to%20SW1%20G0%2F1%2C%20an%20802.1Q%20trunk%20with%20sub-interfaces%20Fa0%2F0.10%20%28data%20VLAN%2010%2C%2010.1.10.1%2F24%29%20and%20Fa0%2F0.20%20%28voice%20VLAN%2020%2C%2010.1.20.1%2F24%29.%20PHONE1%20on%20SW1%20F0%2F1%2C%20PHONE2%20on%20SW1%20F0%2F2%2C%20PC1%20on%20SW1%20F0%2F3.%20F0%2F1%20to%20F0%2F3%20are%20access%20ports%20in%20VLAN%2010%20with%20switchport%20voice%20vlan%2020.%20R1%20is%20the%20DHCP%20server%3A%20pool%20DATA%20for%2010.1.10.0%2F24%20with%20gateway%2010.1.10.1%2C%20pool%20VOICE%20for%2010.1.20.0%2F24%20with%20gateway%2010.1.20.1%20and%20option%20150%20ip%2010.1.20.1.%20telephony-service%20with%20max-ephones%202%2C%20max-dn%202%2C%20ip%20source-address%2010.1.20.1%20port%202000%20and%20auto%20assign%201%20to%202%2C%20ephone-dn%201%20number%201001%20and%20ephone-dn%202%20number%201002.%20Both%20phones%20register%20and%20call%20each%20other%2C%20PC1%20gets%20a%2010.1.10.x%20address.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=18-ip-phones-voice-vlan-bottom).
