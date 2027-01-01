# Lesson 10: Client troubleshooting: IP settings, gateway, DNS and Wi-Fi

[Free CCNA course](../../README.md) · Part 1. Network Infrastructure and Connectivity · CCNA 200-301 v2.0: 1.6

**Video:** [Cisco Packet Tracer Troubleshooting: 3 Clients, 4 Faults (DHCP, DNS, Wi-Fi)](https://www.youtube.com/watch?v=Mr89X3hzNe0)

Three clients that cannot open one web page, and four faults behind it. Find each one from the client side first.

## What you learn

- Check a client's IP settings on Windows, macOS and Linux
- Tell a gateway problem from a DNS problem
- Check the wireless security settings on a client

## Lab

- [Lab 56. Client troubleshooting: IP settings, gateway, DNS and Wi-Fi](../../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/)

## Do this lesson

1. Watch the lesson video (the link above).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 10 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which Windows command shows the address, mask, gateway and DNS servers?
   - A) `ipconfig /all`
   - B) `netstat`
   - C) `arp -a`
   - D) `route print -4` only
2. A client can ping 8.8.8.8 but not open www.example.com. What is the likely cause?
   - A) The gateway
   - B) DNS
   - C) The cable
   - D) The subnet mask
3. Which command shows IP addresses on a Linux client?
   - A) `ipconfig`
   - B) `ip addr`
   - C) `show ip interface brief`
   - D) `getmac`
4. A laptop sees the SSID but fails to join after you changed the WLAN to WPA2. What do you check on the laptop?
   - A) Its gateway
   - B) The security type and passphrase saved for that SSID
   - C) Its DNS server
   - D) Its MAC address table
5. A client can ping its gateway but nothing beyond it. Where do you look next?
   - A) The client's NIC
   - B) The router: its routes or its upstream link
   - C) The client's DNS
   - D) The switch port VLAN

<details>
<summary>Answers</summary>

1. **A.** `ipconfig /all` lists every IP setting of each adapter.
2. **B.** Reaching an IP but not a name points to DNS.
3. **B.** `ip addr` (or the older `ifconfig`) shows Linux interface addresses.
4. **B.** A saved profile with the old security type or key fails to join.
5. **B.** Reaching the gateway proves the LAN works. The problem is past the gateway.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [11. Hypervisors, virtual machines and containers](../../1-network-infrastructure-and-connectivity/11-hypervisors-vms-containers/)
