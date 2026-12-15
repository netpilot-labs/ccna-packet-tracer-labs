# AI prompts for network operations: CCNA v2.0 topics 5.1 and 5.2

English · [Español](../../es/ai-prompts-for-network-operations/) · [Português](../../pt/ai-prompts-for-network-operations/)

CCNA 200-301 v2.0 asks you to choose a good prompt for a network task. This page has three prompts you can copy, the answers they got on real lab output, and five practice questions. Nothing to install.

## What the exam asks

- **5.1** Describe the role of agentic AI in network operations.
- **5.2** Select a prompt to send to a generative AI system, "considering prompt components such as data classification, output format, persona, and instructions".

Both are in domain 5, which is 10% of the exam ([Cisco's topic list](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)). The exam description adds that you may have to evaluate what an AI assistant recommends. The verb in 5.2 is "select": you pick the best prompt from a list.

## Topic 5.1: what agentic AI does

Generative AI answers a question with text. Agentic AI gets a goal, plans the steps, uses tools to carry them out, reads the results and decides what to do next.

| | Generative AI | Agentic AI |
|---|---|---|
| You give it | A question | A goal |
| It returns | Text: an explanation, a config, a summary | Actions and their results |
| Example | "Explain this `show interfaces trunk` output" | "Find out why VLAN 30 is down": it runs the show commands itself, finds the fault and proposes a fix |
| Your job | Check the text | Set its limits, approve changes, check the result |

In network operations an agent watches alerts, collects `show` output, finds a likely cause, opens a ticket or proposes a change. A person still decides what it may touch and approves the change.

## Topic 5.2: the four parts of a prompt

| Part | The question it answers | Good | Bad |
|---|---|---|---|
| Data classification | May this data go to this AI system? | "Lab output, sanitized. No passwords or keys." | A full running config with secrets, pasted in a public chatbot |
| Persona | Who should it answer as? | "You are a network operations engineer who reads Cisco IOS output." | No role, or one that does not fit the task |
| Instructions | What exactly should it do, and not do? | "Find the cause. Use only this output. Do not suggest a reload." | "Fix my network." |
| Output format | What should the answer look like? | "A table: cause, proof, command." | Nothing, so you get an essay |

Data classification comes first. A prompt that leaks an SNMP community, a VPN key or a customer's name is the wrong answer, however well the rest is written. Before you paste a config, take out passwords, secrets, keys, community strings, public addresses and names.

## Prompt 1: find a fault

The output comes from the broken file of [lab 12, router-on-a-stick](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/).

```text
You are a network operations engineer who reads Cisco IOS output.

Data: lab output, sanitized. No passwords, keys, public addresses or customer names are included.

Task: PCs in VLAN 30 cannot reach their gateway. VLANs 10 and 20 work. The router is on SW1 G0/1 and serves VLANs 10, 20 and 30. Find the most likely cause from the output below. Use only this output. If it is not enough, say which show command you need next. Do not suggest a reload or any command that interrupts VLANs 10 and 20.

Output format: a table with three columns: cause, the line that proves it, the command that fixes it. Then one show command that verifies the fix.

SW1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      10,20

Port        Vlans allowed and active in management domain
Gig0/1      10,20

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      10,20
```

**What came back:** VLAN 30 is missing from the allowed list on the G0/1 trunk, proved by the line `Gig0/1 10,20`, fixed with `switchport trunk allowed vlan add 30`, verified with `show interfaces trunk`. That is the fault planted in the file.

**Why it works:** "Use only this output" stops it from inventing a cause. "Say which show command you need next" gives it a way out when the output is not enough. The third column gives you a command you can check before you type it.

## Prompt 2: review a change before you make it

```text
You are a senior network engineer who reviews changes before a maintenance window.

Data: lab configuration, no secrets.

Task: review this change. SW1 G0/1 is a trunk that carries VLANs 10 and 20 today. The goal is to add VLAN 30 and keep 10 and 20 up. Say if the command is safe, what it does to VLANs 10 and 20, and give a safer command if there is one. Do not add steps I did not ask for.

Command:
interface g0/1
 switchport trunk allowed vlan 30

Output format: one line with SAFE or NOT SAFE, then at most three bullet points, then the command to use.
```

**What came back:** NOT SAFE. The command replaces the list, so VLANs 10 and 20 lose the trunk. The safer command is `switchport trunk allowed vlan add 30`.

**Why it works:** the prompt says what must stay up, so the answer is measured against it. Try both commands in lab 12 and watch the pings.

## Prompt 3: sort syslog messages

```text
You are a network operations engineer on a night shift.

Data: lab messages, sanitized. The addresses are from a lab.

Task: sort these syslog messages by what needs action first. Explain each severity number. Do not guess a cause the messages do not show.

Output format: a table with the columns order, message, severity, meaning, next show command.

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/3, changed state to up
%LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down
%SYS-5-CONFIG_I: Configured from console by console
%OSPF-5-ADJCHG: Process 1, Nbr 10.0.12.2 on GigabitEthernet0/0 from FULL to DOWN, Neighbor Down: Dead timer expired
```

**What came back:** the OSPF neighbor loss first, although it is severity 5, then the severity 3 link down, then the config change, then the port that came up. It also said the messages do not show whether the first two are related.

**Why it works:** "Do not guess a cause the messages do not show" keeps the answer honest. It is practice for topic 5.6 too: the number after the first dash is the severity, from 0 (emergency) to 7 (debug).

## Check the answer

An AI answer is a suggestion until the device agrees. Every time:

1. Find the line of output it names as proof. If it names none, ask for it.
2. Read each command and say what it changes. `switchport trunk allowed vlan 30` and `switchport trunk allowed vlan add 30` differ by one word and one outage.
3. Try it in a lab file first, then verify with a `show` command.

## Practice questions

**1.** You need help with an OSPF neighbor that stays in EXSTART. Which prompt is best?

- A. "OSPF is broken, what do I do?"
- B. "You are a network engineer. Here is my full running config with all passwords. Fix OSPF."
- C. "You are a network engineer. From this sanitized `show ip ospf neighbor` and `show ip interface` output, list the likely causes in a table with the line that supports each."
- D. "Write a long article about OSPF states."

**2.** A prompt says "Return JSON with the keys interface, status and vlan". Which component is that?

**3.** A prompt says "Confidential: do not include customer names in the answer". Which component is that?

**4.** An AI system notices a down link, runs `show` commands, opens a ticket and asks you to approve a fix. Generative or agentic?

**5.** The assistant suggests `reload` to fix one VLAN. What do you do?

<details>
<summary>Answers</summary>

1. C. It has a persona, safe data, a clear instruction and an output format. B leaks secrets.
2. Output format.
3. Data classification.
4. Agentic: it acts with tools toward a goal, and a person approves.
5. Do not run it. Ask for the line that proves the cause, and for a fix that leaves the other VLANs up.

</details>

## Practice on a real fault

Open the broken file of any lab, copy one `show` output into prompt 1, and see if the answer matches the fault list at the bottom of the lab's page.

Want an agent that builds the lab and runs the commands itself? [Try it in NetPilot](https://app.netpilot.io/sign-in?utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=ai-prompts).

---

[All CCNA labs](../../README.md)
