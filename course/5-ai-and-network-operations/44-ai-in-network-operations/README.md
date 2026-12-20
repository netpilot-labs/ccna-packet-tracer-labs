# Lesson 44: AI in network operations: agents and the prompts you send

[Free CCNA course](../../README.md) · Part 5. AI, and Network Operations and Management · CCNA 200-301 v2.0: 5.1, 5.2

**Video:** coming

What agentic AI does in network operations, how to write a prompt that gets a usable answer, and how to check what comes back.

## What you learn

- Tell an agent from a chat assistant
- Build a prompt from persona, instructions, data classification and output format
- Check AI output before you act on it

## Lab

- [AI prompts for network operations (guide)](../../../5-ai-and-network-operations/ai-prompts-for-network-operations/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Work through the guide and try its prompts.
3. Take the quiz below without looking at the answers.
4. Tick lesson 44 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What makes an AI system agentic?
   - A) It answers one question
   - B) It plans steps and takes actions with tools towards a goal
   - C) It runs offline
   - D) It only writes code
2. Which prompt part sets who the AI should answer as?
   - A) Persona
   - B) Output format
   - C) Data classification
   - D) Temperature
3. Before pasting a running config into a public AI tool, what should you check?
   - A) Its length
   - B) Its data classification: remove passwords, keys and anything confidential
   - C) Its line numbers
   - D) Nothing
4. Which output format request makes an answer easiest to feed into a script?
   - A) A paragraph
   - B) JSON with named fields
   - C) A poem
   - D) Bullet points with emoji
5. An AI suggests a configuration change. What is the right next step?
   - A) Paste it into production
   - B) Check it against the device output and test it before applying
   - C) Ask the AI if it is sure
   - D) Ignore it

<details>
<summary>Answers</summary>

1. **B.** An agent works through steps and can act, such as running show commands, not just answer.
2. **A.** The persona, for example a network engineer reviewing a change.
3. **B.** Data classification decides what may leave your organization.
4. **B.** Structured output can be parsed and checked.
5. **B.** The v2.0 exam asks you to evaluate AI output, not accept it.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [45. Configuration management with Ansible](../../5-ai-and-network-operations/45-ansible/)
