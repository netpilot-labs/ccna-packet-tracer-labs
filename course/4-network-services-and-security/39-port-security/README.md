# Lesson 39: Port security

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.7.e

**Video:** coming

Limit which devices may use a switch port, choose what happens on a violation, and bring a port back after one.

## What you learn

- Turn on port security with sticky MACs
- Pick a violation mode
- Recover an err-disabled port

## Lab

- [Lab 43. Port security](../../../4-network-services-and-security/43-port-security/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 39 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What is the default port security violation mode?
   - A) Protect
   - B) Restrict
   - C) Shutdown
   - D) Log
2. Which mode drops the frames, logs and counts them, but keeps the port up?
   - A) Protect
   - B) Restrict
   - C) Shutdown
   - D) Sticky
3. What does `switchport port-security mac-address sticky` do?
   - A) Learns MACs and writes them into the running config
   - B) Locks the port to VLAN 1
   - C) Disables learning
   - D) Allows any MAC
4. What is the default maximum number of secure MACs on a port?
   - A) 1
   - B) 2
   - C) 10
   - D) Unlimited
5. How do you bring back a port err-disabled by port security?
   - A) `shutdown` then `no shutdown`
   - B) `clear mac address-table`
   - C) `reload` only
   - D) `no switchport`

<details>
<summary>Answers</summary>

1. **C.** Shutdown err-disables the port.
2. **B.** Restrict drops and logs. Protect drops silently.
3. **A.** Learned addresses are added to the running config as secure MACs.
4. **A.** One unless `switchport port-security maximum` raises it.
5. **A.** Fix the cause, then bounce the port, or set errdisable recovery.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [40. DHCP snooping against a rogue DHCP server](../../4-network-services-and-security/40-dhcp-snooping/)
