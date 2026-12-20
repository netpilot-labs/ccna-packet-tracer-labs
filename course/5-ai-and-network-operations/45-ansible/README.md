# Lesson 45: Configuration management with Ansible

[Free CCNA course](../../README.md) · Part 5. AI, and Network Operations and Management · CCNA 200-301 v2.0: 5.5

**Video:** coming

Run the same command on many devices at once with Ansible: an inventory, a playbook and a module.

## What you learn

- Read an inventory and a playbook
- Run show commands on many devices
- Compare Ansible with agent-based tools

## Lab

- Lab: coming. Ansible does not run inside Packet Tracer, so this lesson's lab will use another tool.

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Take the quiz below without looking at the answers.
3. Tick lesson 45 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. How does Ansible usually reach network devices?
   - A) An agent on each device
   - B) SSH, with no agent
   - C) SNMP traps
   - D) TFTP
2. Which format are Ansible playbooks written in?
   - A) JSON only
   - B) YAML
   - C) XML
   - D) Python only
3. Which file lists the devices Ansible manages?
   - A) The playbook
   - B) The inventory
   - C) The module
   - D) The role
4. Ansible pushes changes to devices. Which of these tools pulls changes with an agent?
   - A) Terraform
   - B) Puppet
   - C) Ansible
   - D) Netmiko
5. Running the same playbook twice leaves the device unchanged the second time. What is this property called?
   - A) Idempotence
   - B) Redundancy
   - C) Recursion
   - D) Persistence

<details>
<summary>Answers</summary>

1. **B.** Ansible is agentless and connects over SSH (or an API).
2. **B.** Playbooks are YAML.
3. **B.** The inventory holds hosts and groups.
4. **B.** Puppet and Chef use agents that pull from a server.
5. **A.** An idempotent task changes only what is not already in the desired state.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next:** you finished the course. Go back to your [progress checklist](../../../PROGRESS.md) and redo any lesson you left unticked, then build your [portfolio](../../../PORTFOLIO.md).
