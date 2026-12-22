# Lesson 01: Your first network: cabling, CLI basics and ping

[Free CCNA course](../../README.md) · Part 0. Start here · CCNA 200-301 v2.0: 1.3, 2.4

**Video:** [CCNA v2.0 Lesson 1: Your First Network in Cisco Packet Tracer](https://www.youtube.com/watch?v=GuphW3SNTno)

One router, one switch and two PCs. You cable them, give the router a name and an address, and prove it works with ping.

## What you learn

- Move between user EXEC, privileged EXEC and global configuration mode
- Give a router interface an IPv4 address and bring it up
- Save the running configuration so it survives a reload
- Read the result of a ping

## Lab

- [Lab 1. Your first network: cabling, CLI basics and ping](../../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 01 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which prompt shows privileged EXEC mode?
   - A) `R1>`
   - B) `R1#`
   - C) `R1(config)#`
   - D) `R1(config-if)#`
2. A router interface has an address but `show ip interface brief` says `administratively down`. What is missing?
   - A) A default route
   - B) The `no shutdown` command
   - C) A crossover cable
   - D) The `enable secret`
3. Which command saves the configuration so it survives a reload?
   - A) `write terminal`
   - B) `copy startup-config running-config`
   - C) `copy running-config startup-config`
   - D) `show running-config`
4. The first ping from a PC to its gateway shows `.!!!!`. Why did the first packet fail?
   - A) The cable was loose
   - B) ARP had to resolve the gateway's MAC address first
   - C) The gateway blocks the first packet
   - D) The switch was still booting
5. Which command enters global configuration mode from privileged EXEC?
   - A) `enable`
   - B) `configure terminal`
   - C) `interface g0/0`
   - D) `config-register`

<details>
<summary>Answers</summary>

1. **B.** `#` with no `(config)` is privileged EXEC. `>` is user EXEC.
2. **B.** Router interfaces are shut down by default. `no shutdown` brings them up.
3. **C.** The running configuration lives in RAM. Copying it to the startup configuration stores it in NVRAM.
4. **B.** The first echo waits for ARP and times out. Once the MAC is known the rest succeed.
5. **B.** `configure terminal` moves you from `R1#` to `R1(config)#`.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [02. How a switch learns: the MAC address table, flooding and aging](../../0-start-here/02-how-a-switch-learns/)
