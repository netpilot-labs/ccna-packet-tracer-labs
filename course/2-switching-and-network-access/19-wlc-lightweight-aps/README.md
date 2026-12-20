# Lesson 19: A wireless LAN controller, lightweight APs and WLANs in the GUI

[Free CCNA course](../../README.md) · Part 2. Switching and Network Access · CCNA 200-301 v2.0: 2.2.b, 1.5

**Video:** coming

Join lightweight access points to a controller, build WLANs in the GUI, and secure one with WPA2.

## What you learn

- Connect lightweight APs and a WLC to the switch
- Create a WLAN and map it to a VLAN
- Set WPA2-PSK on a WLAN

## Lab

- [Lab 19. A wireless LAN controller, lightweight APs and the WLAN GUI](../../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/)
- [Lab 48. A WLAN with WPA2 PSK in the GUI](../../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 19 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which protocol carries traffic between a lightweight AP and its WLC?
   - A) CAPWAP
   - B) LACP
   - C) HSRP
   - D) SNMP
2. Which UDP ports does CAPWAP use?
   - A) 5246 and 5247
   - B) 161 and 162
   - C) 67 and 68
   - D) 1812 and 1813
3. A lightweight AP in local mode connects to which kind of switch port?
   - A) A trunk with every VLAN
   - B) An access port
   - C) A routed port
   - D) An EtherChannel
4. On the WLC, a WLAN is tied to which object to reach the wired network?
   - A) A dynamic interface (a VLAN)
   - B) An SSID group
   - C) A RADIUS server
   - D) A CAPWAP tunnel
5. What is the split in a split-MAC design?
   - A) The AP does real-time radio work, the WLC does management and policy
   - B) Two WLCs share each AP
   - C) The AP and the switch share a MAC
   - D) The WLC handles radio, the AP handles policy

<details>
<summary>Answers</summary>

1. **A.** CAPWAP tunnels control and data between AP and controller.
2. **A.** 5246 for control, 5247 for data.
3. **B.** Client traffic is tunneled to the WLC, so the AP needs only an access port. The WLC connects on a trunk.
4. **A.** Each WLAN maps to an interface, which is a VLAN on the WLC's trunk.
5. **A.** Time-sensitive tasks stay on the AP. Authentication, roaming and policy sit on the WLC.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [20. Troubleshoot layer 2 and layer 3 with show, ping and traceroute](../../2-switching-and-network-access/20-troubleshoot-layer-2-layer-3/)
