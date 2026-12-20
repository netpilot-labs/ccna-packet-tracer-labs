# Lesson 18: IP phones on a voice VLAN

[Free CCNA course](../../README.md) · Part 2. Switching and Network Access · CCNA 200-301 v2.0: 2.2.c

**Video:** coming

Connect IP phones with a PC behind each one, split voice and data into their own VLANs, and get the phones registered.

## What you learn

- Configure access and voice VLANs on one port
- Power phones with PoE
- Give phones their settings with DHCP

## Lab

- [Lab 18. IP phones on a voice VLAN](../../../2-switching-and-network-access/18-ip-phones-voice-vlan/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 18 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. How does an IP phone learn its voice VLAN from a Cisco switch?
   - A) DHCP option 150
   - B) CDP
   - C) STP
   - D) ARP
2. What powers an IP phone over the Ethernet cable?
   - A) PoE
   - B) LACP
   - C) DTP
   - D) QoS
3. Why put voice on its own VLAN?
   - A) To give it a separate subnet and let QoS treat it first
   - B) Phones cannot use VLAN 1
   - C) To save addresses
   - D) It is required by DHCP
4. A PC is plugged into the phone's PC port. In which VLAN is the PC's traffic?
   - A) The voice VLAN
   - B) The access (data) VLAN
   - C) VLAN 1 always
   - D) The native VLAN of a trunk
5. Which DHCP option commonly gives Cisco phones their TFTP server?
   - A) Option 3
   - B) Option 6
   - C) Option 150
   - D) Option 82

<details>
<summary>Answers</summary>

1. **B.** The switch tells the phone its voice VLAN in CDP messages.
2. **A.** Power over Ethernet delivers power on the data cable.
3. **A.** Separate VLANs make QoS and security simpler for voice traffic.
4. **B.** The PC's frames go untagged into the port's access VLAN.
5. **C.** Option 150 carries the TFTP server address for Cisco phones.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [19. A wireless LAN controller, lightweight APs and WLANs in the GUI](../../2-switching-and-network-access/19-wlc-lightweight-aps/)
