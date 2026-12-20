# Lesson 17: Rapid PVST+: root bridge, port roles, PortFast and the guards

[Free CCNA course](../../README.md) · Part 2. Switching and Network Access · CCNA 200-301 v2.0: 2.5

**Video:** coming

Choose the root bridge yourself, read every port's role, and protect edge ports with PortFast, BPDU guard, root guard and storm control.

## What you learn

- Set the root bridge per VLAN
- Name port roles and states
- Use PortFast, BPDU guard and root guard

## Lab

- [Lab 15. Rapid PVST+: root bridge, port roles, PortFast and BPDU guard](../../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/)
- [Lab 53. Root guard and storm control on switch ports](../../../2-switching-and-network-access/53-root-guard-storm-control/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 17 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which switch becomes root bridge?
   - A) The highest bridge ID
   - B) The lowest bridge ID
   - C) The one with most ports
   - D) The oldest one
2. Spanning-tree priority must be set in steps of...
   - A) 1
   - B) 256
   - C) 1024
   - D) 4096
3. Which port role is a backup path to the root bridge in Rapid PVST+?
   - A) Designated
   - B) Root
   - C) Alternate
   - D) Disabled
4. A PortFast port with BPDU guard receives a BPDU. What happens?
   - A) It becomes root
   - B) It goes err-disabled
   - C) It moves to learning
   - D) Nothing
5. What does root guard do when a port receives a superior BPDU?
   - A) Makes that switch root
   - B) Puts the port in root-inconsistent state
   - C) Err-disables the whole switch
   - D) Changes the priority

<details>
<summary>Answers</summary>

1. **B.** Lowest priority wins, then lowest MAC address.
2. **D.** The extended system ID uses the low 12 bits, so priority moves in 4096 steps.
3. **C.** An alternate port is discarding and ready to take over from the root port.
4. **B.** BPDU guard shuts the port to protect the topology from an unexpected switch.
5. **B.** Root guard blocks the port until the superior BPDUs stop, so the root stays where you put it.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [18. IP phones on a voice VLAN](../../2-switching-and-network-access/18-ip-phones-voice-vlan/)
