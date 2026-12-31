# 32. NTP: a server, clients and checking the clock: Cisco Packet Tracer lab (.pkt)

English · [Español](../../es/32-ntp-cliente-servidor/) · [Português](../../pt/32-ntp-cliente-servidor/)

![Packet Tracer workspace of the lab: R1, R2, SW1, SRV1, PC1](images/topology.png)

A server gives the time to R1 and SW1, and R1 passes it on to R2, one stratum further from the source.

**Section:** Foundations · **Level:** ⭐ · **Time:** about 20 minutes

**CCNA 200-301 v2.0:** Not named in the v2.0 topics: still the base under them.

**v1.1, last test day 2 February 2027:** 4.2 (NTP).

## What you learn

- Point routers and switches at an NTP server
- See the stratum grow by one at each step
- Read `show ntp status`, `show ntp associations` and `show clock`

## Download

| File | What it is |
|---|---|
| [`ntp-client-server-start.pkt`](ntp-client-server-start.pkt) | Devices placed, named and cabled, nothing else configured: do the tasks here |
| [`ntp-client-server-solution.pkt`](ntp-client-server-solution.pkt) | The finished lab |
| [`ntp-client-server-broken.pkt`](ntp-client-server-broken.pkt) | The finished lab with 2 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20NTP%20with%20a%20time%20server%20and%20three%20clients.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1%2C%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20SRV1%20runs%20the%20NTP%20service.%20R1%20and%20SW1%20use%20SRV1%20%28192.168.1.10%29%20as%20their%20NTP%20server%2C%20and%20R2%20uses%20R1%20%2810.0.12.1%29%20as%20its%20NTP%20server.%20No%20NTP%20authentication.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=32-ntp-client-server-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-15: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |

## Tasks

Open the start file and:

1. Address the LAN 192.168.1.0/24: R1 G0/0 .1, SW1 interface Vlan1 .2 with `ip default-gateway 192.168.1.1`, SRV1 .10 and PC1 .11, both hosts with the gateway 192.168.1.1.
2. Address the link: R1 G0/1 10.0.12.1/30, R2 G0/0 10.0.12.2/30. On R2, `ip route 0.0.0.0 0.0.0.0 10.0.12.1`.
3. On SRV1, Services > NTP, check that the service is On.
4. On R1 and SW1, `ntp server 192.168.1.10`. On R2, `ntp server 10.0.12.1`.
5. Wait a few minutes, or press Fast Forward Time, then compare the clocks. R2 is last: give it about 10 minutes of simulated time.

## Check your work

1. On R1: `show ntp status`. Clock is synchronized, and the reference is 192.168.1.10.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. On R2: `show ntp associations`. 10.0.12.1 with `*` in front (the synchronized peer) and 192.168.1.10 as its reference clock.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

3. On R1, R2 and SW1: `show clock`. The same time on all three, and on SRV1's Services > NTP page.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

   ![In Packet Tracer: Check your work 3](images/check-3b.png)

   ![In Packet Tracer: Check your work 3](images/check-3c.png)

## Common exam traps

- A lower stratum is closer to the time source. Stratum 16 means not synchronized.
- `ntp server` makes the device a client of that address. `ntp master` makes the device itself a source.

<details>
<summary>Hints</summary>

- NTP is slow to settle: several minutes is normal.
- R2 can only get the time after R1 has it.
- `show ntp associations` shows which server a device asks, even before it answers.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
ntp server 192.168.1.10
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.1
!
ntp server 10.0.12.1
!
end
```

**SW1**

```
hostname SW1
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
ntp server 192.168.1.10
!
end
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** R1's clock stays wrong. `show ntp status` on R1 says unsynchronized, and `show ntp associations` lists 192.168.1.100. **Fix:** On R1, `no ntp server 192.168.1.100` and `ntp server 192.168.1.10`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** R2 stays unsynchronized after R1 is fixed. `show ntp associations` on R2 lists 10.0.21.1. **Fix:** On R2, `no ntp server 10.0.21.1` and `ntp server 10.0.12.1`.

   ![Symptom 2](images/fault-2.png)

   ![Symptom 2](images/fault-2b.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../foundations/06-tcp-udp-web-dns-simulation/) · [All CCNA labs](../../README.md) · [Next →](../../foundations/37-qos-classification-marking/)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20NTP%20with%20a%20time%20server%20and%20three%20clients.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1%2C%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20SRV1%20runs%20the%20NTP%20service.%20R1%20and%20SW1%20use%20SRV1%20%28192.168.1.10%29%20as%20their%20NTP%20server%2C%20and%20R2%20uses%20R1%20%2810.0.12.1%29%20as%20its%20NTP%20server.%20No%20NTP%20authentication.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=32-ntp-client-server-bottom).
