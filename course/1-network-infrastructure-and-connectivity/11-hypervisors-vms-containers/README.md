# Lesson 11: Hypervisors, virtual machines and containers

[Free CCNA course](../../README.md) · Part 1. Network Infrastructure and Connectivity · CCNA 200-301 v2.0: 1.2

**Video:** coming

What a hypervisor does, how a virtual machine differs from a container, and how they connect to the network.

## What you learn

- Tell type 1 from type 2 hypervisors
- Compare virtual machines and containers
- See where a virtual switch sits

## Lab

- Lab: coming. Packet Tracer has no hypervisor or containers, so this lesson's lab will use another tool.

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Take the quiz below without looking at the answers.
3. Tick lesson 11 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which hypervisor runs directly on the hardware?
   - A) Type 1
   - B) Type 2
   - C) Both
   - D) Neither
2. What does each container share with the other containers on the same host?
   - A) Nothing
   - B) The host's kernel
   - C) A full guest operating system
   - D) A hypervisor per container
3. Which of these usually starts faster?
   - A) A virtual machine
   - B) A container
   - C) They are the same
   - D) A physical server
4. What connects virtual machines on one host to each other and to the physical NIC?
   - A) A virtual switch
   - B) A router
   - C) A patch panel
   - D) A WLC
5. Which is an example of a type 2 hypervisor?
   - A) VMware ESXi
   - B) Microsoft Hyper-V Server
   - C) Oracle VirtualBox
   - D) KVM on bare metal

<details>
<summary>Answers</summary>

1. **A.** Type 1 (bare-metal) runs on the hardware. Type 2 runs on top of a host operating system.
2. **B.** Containers share the host kernel, which makes them lighter than virtual machines.
3. **B.** A container skips booting a whole guest operating system.
4. **A.** The hypervisor's virtual switch links VM interfaces to each other and to the uplink.
5. **C.** VirtualBox runs as an application on a desktop operating system.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [12. VLANs: access ports for data and voice](../../2-switching-and-network-access/12-vlans-access-ports/)
