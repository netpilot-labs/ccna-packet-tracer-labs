# Lesson 43: SNMP and syslog: what the network tells you

[Free CCNA course](../../README.md) · Part 5. AI, and Network Operations and Management · CCNA 200-301 v2.0: 5.4, 5.6

**Video:** coming

Send device messages to a syslog server, poll a device with SNMP, and read what each message means.

## What you learn

- Read a syslog message: facility, severity and mnemonic
- Send logs to a server at a chosen level
- Compare SNMP polling and traps

## Lab

- [Lab 36. SNMP and syslog: what the network tells you](../../../5-ai-and-network-operations/36-snmp-and-syslog/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 43 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What severity is level 3?
   - A) Warning
   - B) Error
   - C) Critical
   - D) Notification
2. `logging trap 4` sends which levels to the server?
   - A) Only 4
   - B) 0 to 4
   - C) 4 to 7
   - D) All
3. In `%LINEPROTO-5-UPDOWN`, what is LINEPROTO?
   - A) The severity
   - B) The facility
   - C) The mnemonic
   - D) The host
4. Which port does an SNMP manager poll an agent on?
   - A) UDP 161
   - B) UDP 162
   - C) UDP 514
   - D) TCP 22
5. Which SNMP version adds authentication and encryption?
   - A) v1
   - B) v2c
   - C) v3
   - D) All of them

<details>
<summary>Answers</summary>

1. **B.** 0 emergency, 1 alert, 2 critical, 3 error, 4 warning, 5 notification, 6 informational, 7 debugging.
2. **B.** It sends that level and every more severe one.
3. **B.** Facility, then severity, then mnemonic.
4. **A.** Polls go to UDP 161. Traps go to the manager on UDP 162.
5. **C.** v1 and v2c send community strings in clear text.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [44. AI in network operations: agents and the prompts you send](../../5-ai-and-network-operations/44-ai-in-network-operations/)
