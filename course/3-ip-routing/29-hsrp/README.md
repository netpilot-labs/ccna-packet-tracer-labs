# Lesson 29: First hop redundancy with HSRP

[Free CCNA course](../../README.md) · Part 3. IP Routing · CCNA 200-301 v2.0: 3.4

**Video:** coming

Give hosts one gateway address shared by two routers, then fail the active router and watch the standby take over.

## What you learn

- Configure an HSRP group with a virtual IP
- Read active and standby state
- Use priority and preempt

## Lab

- [Lab 28. First hop redundancy with HSRP](../../../3-ip-routing/28-hsrp-first-hop-redundancy/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 29 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What is the default HSRP priority?
   - A) 0
   - B) 1
   - C) 100
   - D) 255
2. Is preempt on by default in HSRP?
   - A) Yes
   - B) No
   - C) Only in version 2
   - D) Only with priority above 100
3. What is the virtual MAC address of HSRP version 1 group 10?
   - A) 0000.0c07.ac0a
   - B) 0000.5e00.010a
   - C) 0000.0c9f.f00a
   - D) ffff.ffff.ffff
4. What gateway do the hosts use?
   - A) The active router's real address
   - B) The virtual IP address
   - C) Both routers' addresses
   - D) The standby router's address
5. Which command shows the HSRP state of each group?
   - A) `show standby brief`
   - B) `show hsrp`
   - C) `show vrrp`
   - D) `show ip interface brief`

<details>
<summary>Answers</summary>

1. **C.** Default is 100. Higher wins active.
2. **B.** HSRP needs `standby <group> preempt` for a higher-priority router to take back the active role. VRRP preempts by default.
3. **A.** HSRPv1 uses 0000.0c07.acXX with the group in hex. 0000.5e00.01XX is VRRP.
4. **B.** Hosts point at the virtual IP, so a failover needs no change on them.
5. **A.** `show standby brief` lists group, priority, preempt, state, active and standby.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [30. Device access with local passwords and enable secret](../../4-network-services-and-security/30-local-passwords-enable-secret/)
