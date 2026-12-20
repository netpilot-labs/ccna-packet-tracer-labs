# Lesson 33: SCP: copy a configuration between routers securely

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.2

**Video:** coming

Back up a configuration from one router to another over SCP instead of TFTP.

## What you learn

- Turn on the SCP server on IOS
- Copy a file with SCP
- Compare SCP, SFTP, TFTP and FTP

## Lab

- [Lab 54. SCP: copy a configuration between routers securely](../../../4-network-services-and-security/54-scp-config-backup-ios/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 33 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. What does SCP run over?
   - A) Telnet
   - B) SSH
   - C) TFTP
   - D) HTTP
2. Which command lets a router accept SCP copies?
   - A) `ip scp server enable`
   - B) `scp enable`
   - C) `ip ssh scp`
   - D) `service scp`
3. Which of these sends files in clear text with no login?
   - A) SCP
   - B) SFTP
   - C) TFTP
   - D) SSH
4. Which port does TFTP use?
   - A) TCP 21
   - B) UDP 69
   - C) TCP 22
   - D) UDP 161
5. Which is the IOS command form to copy the running config to a remote host by SCP?
   - A) `copy running-config scp:`
   - B) `scp running-config`
   - C) `copy scp: flash:` only
   - D) `archive scp`

<details>
<summary>Answers</summary>

1. **B.** SCP uses an SSH session, so it needs SSH working first.
2. **A.** `ip scp server enable`, together with SSH and AAA authorization.
3. **C.** TFTP has no authentication and no encryption.
4. **B.** TFTP is UDP 69. FTP is TCP 21 for control.
5. **A.** `copy running-config scp:` prompts for the host, user and file name.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [34. Inside source NAT: static and with a pool](../../4-network-services-and-security/34-static-nat-nat-pool/)
