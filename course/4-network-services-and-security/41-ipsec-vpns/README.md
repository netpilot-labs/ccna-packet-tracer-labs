# Lesson 41: IPsec VPNs: site-to-site and remote access

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.5

**Video:** coming

Join two sites over an untrusted network with a site-to-site IPsec VPN, and see how remote access VPNs differ.

## What you learn

- Name IKE, ESP and AH and their jobs
- Compare tunnel and transport mode
- Compare site-to-site and remote access VPNs

## Lab

- [Lab 47. A site-to-site IPsec VPN between two routers](../../../4-network-services-and-security/47-site-to-site-ipsec-vpn/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 41 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which IPsec protocol gives encryption?
   - A) AH
   - B) ESP
   - C) IKE
   - D) GRE
2. Which mode wraps the whole original packet in a new IP header?
   - A) Transport mode
   - B) Tunnel mode
   - C) Aggressive mode
   - D) Main mode
3. Which port does IKE use?
   - A) UDP 500
   - B) TCP 500
   - C) UDP 1701
   - D) TCP 443
4. How does a remote access VPN usually differ from site-to-site?
   - A) A user's device runs a client and connects alone
   - B) It needs two routers
   - C) It cannot be encrypted
   - D) It uses only AH
5. In a site-to-site IPsec VPN on IOS, what decides which traffic is encrypted?
   - A) An ACL in the crypto map
   - B) The routing table alone
   - C) NAT
   - D) The VLAN

<details>
<summary>Answers</summary>

1. **B.** ESP encrypts and checks integrity. AH checks integrity only.
2. **B.** Tunnel mode is what site-to-site VPNs use.
3. **A.** IKE is UDP 500, and UDP 4500 when NAT traversal is used.
4. **A.** Remote access connects one user. Site-to-site joins whole networks through gateways.
5. **A.** The crypto map's ACL defines the interesting traffic.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [42. Network management approaches: device, controller, cloud and code](../../5-ai-and-network-operations/42-network-management-approaches/)
