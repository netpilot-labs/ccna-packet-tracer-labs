# Lesson 31: Managing devices: console, Telnet and SSH

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.1

**Video:** coming

Reach devices over the console, then remotely, and replace Telnet with SSH.

## What you learn

- List what SSH needs on a Cisco device
- Allow only SSH on the VTY lines
- Tell why Telnet is not safe

## Lab

- [Lab 17. Managing devices: console, Telnet and SSH](../../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 31 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which is NOT needed to turn on SSH on IOS?
   - A) A hostname
   - B) A domain name
   - C) An RSA key pair
   - D) An enable password set with `enable password`
2. Which command allows only SSH on the VTY lines?
   - A) `transport input ssh`
   - B) `ip ssh only`
   - C) `login ssh`
   - D) `ssh enable`
3. Why is Telnet a risk?
   - A) It is slow
   - B) It sends everything, passwords included, in clear text
   - C) It needs a console cable
   - D) It uses UDP
4. Which TCP ports do SSH and Telnet use?
   - A) 22 and 23
   - B) 23 and 22
   - C) 21 and 22
   - D) 443 and 80
5. On classic IOS, what RSA key size is the minimum for SSH version 2?
   - A) 512
   - B) 768
   - C) 1024
   - D) 4096

<details>
<summary>Answers</summary>

1. **D.** SSH needs a hostname, a domain name, RSA keys and a way to log in, such as local users.
2. **A.** `transport input ssh` under `line vty 0 15` refuses Telnet.
3. **B.** Anyone capturing the traffic can read the session.
4. **A.** SSH is TCP 22, Telnet TCP 23.
5. **B.** SSHv2 needs at least 768 bits. Use 2048 in practice.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [32. AAA: logins checked by a RADIUS server](../../4-network-services-and-security/32-aaa-radius/)
