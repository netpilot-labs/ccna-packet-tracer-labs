# Lesson 03: TCP and UDP: a web page and a DNS lookup in simulation mode

[Free CCNA course](../../README.md) · Part 0. Start here · CCNA 200-301 v2.0: groundwork

**Video:** coming

Step through a DNS lookup and a web page load in simulation mode and see which one uses TCP, which one uses UDP, and why.

## What you learn

- See the TCP three-way handshake before the web page
- See a DNS query go out over UDP with no handshake
- Match common services to their ports

## Lab

- [Lab 6. TCP and UDP in simulation mode: a web page and a DNS lookup](../../../foundations/06-tcp-udp-web-dns-simulation/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 03 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What is the order of the TCP three-way handshake?
   - A) SYN, ACK, FIN
   - B) SYN, SYN-ACK, ACK
   - C) ACK, SYN, SYN-ACK
   - D) SYN, FIN, ACK
2. Which transport does a normal DNS query use, and which port?
   - A) TCP 80
   - B) UDP 53
   - C) TCP 23
   - D) UDP 69
3. Which feature does TCP have that UDP does not?
   - A) Port numbers
   - B) A checksum
   - C) Acknowledgments and retransmission
   - D) Source and destination addresses
4. Which port does HTTPS use by default?
   - A) 80
   - B) 443
   - C) 8080
   - D) 22
5. Why does voice traffic usually ride on UDP?
   - A) UDP encrypts it
   - B) A late packet is useless, so resending it only adds delay
   - C) UDP guarantees order
   - D) TCP cannot carry audio

<details>
<summary>Answers</summary>

1. **B.** The client sends SYN, the server answers SYN-ACK, the client sends ACK.
2. **B.** A DNS query is a single UDP 53 request and reply. TCP 53 is used for large answers and zone transfers.
3. **C.** Both have ports and checksums. Only TCP acknowledges data and resends what is lost.
4. **B.** HTTP is TCP 80, HTTPS is TCP 443.
5. **B.** Real-time traffic prefers low delay over retransmission.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [04. Cables and interfaces: speed, duplex and interface errors](../../1-network-infrastructure-and-connectivity/04-cables-interfaces-speed-duplex/)
