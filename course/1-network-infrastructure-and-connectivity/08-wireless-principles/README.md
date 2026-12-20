# Lesson 08: Wireless principles: bands, channels, security and interference

[Free CCNA course](../../README.md) · Part 1. Network Infrastructure and Connectivity · CCNA 200-301 v2.0: 1.5

**Video:** coming

Set up a home wireless router and a WPA2 WLAN, and learn why channel choice and security settings decide whether clients connect.

## What you learn

- Pick non-overlapping channels in 2.4 GHz
- Compare 2.4 GHz and 5 GHz
- Name the WPA2 and WPA3 security options

## Lab

- [Lab 8. Wireless basics: SSID, channels and a home router](../../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/)
- [Lab 48. A WLAN with WPA2 PSK in the GUI](../../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 08 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which 2.4 GHz channels do not overlap in North America?
   - A) 1, 5, 9
   - B) 1, 6, 11
   - C) 2, 7, 12
   - D) 1, 7, 13
2. Compared with 2.4 GHz, 5 GHz usually gives...
   - A) Longer range and fewer channels
   - B) Shorter range and more channels
   - C) The same range and channels
   - D) Longer range and more channels
3. Which handshake does WPA3-Personal use instead of a plain pre-shared key exchange?
   - A) TKIP
   - B) SAE
   - C) WEP
   - D) LEAP
4. Which encryption does WPA2 use?
   - A) RC4
   - B) TKIP only
   - C) AES with CCMP
   - D) DES
5. Which of these is a common source of 2.4 GHz interference?
   - A) A fiber patch cable
   - B) A microwave oven
   - C) A PoE switch
   - D) A UPS

<details>
<summary>Answers</summary>

1. **B.** Channels 1, 6 and 11 are the classic non-overlapping set.
2. **B.** Higher frequencies fade faster but the band has many more non-overlapping channels.
3. **B.** WPA3-Personal uses Simultaneous Authentication of Equals (SAE).
4. **C.** WPA2 uses AES-CCMP. TKIP belongs to the older WPA.
5. **B.** Microwave ovens, Bluetooth and cordless phones all live near 2.4 GHz.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [09. DHCPv4: a server on a router, and relay with ip helper-address](../../1-network-infrastructure-and-connectivity/09-dhcpv4-server-and-relay/)
