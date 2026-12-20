# Lesson 32: AAA: logins checked by a RADIUS server

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.1

**Video:** coming

Move device logins to a RADIUS server, keep a local fallback, and compare RADIUS with TACACS+.

## What you learn

- Turn on AAA and point it at a RADIUS server
- Keep a local user as a fallback
- Compare RADIUS and TACACS+

## Lab

- [Lab 46. AAA: logins checked by a RADIUS server](../../../4-network-services-and-security/46-aaa-radius-server-login/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 32 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which command starts AAA on IOS?
   - A) `aaa new-model`
   - B) `aaa enable`
   - C) `radius-server enable`
   - D) `login aaa`
2. Which transport and port does TACACS+ use?
   - A) UDP 1812
   - B) TCP 49
   - C) UDP 49
   - D) TCP 1812
3. Which encrypts the whole packet body?
   - A) RADIUS
   - B) TACACS+
   - C) Both
   - D) Neither
4. `aaa authentication login default group radius local`: when is the local user list used?
   - A) Always first
   - B) Only when no RADIUS server answers
   - C) When RADIUS rejects the password
   - D) Never
5. Which AAA part records what a user did?
   - A) Authentication
   - B) Authorization
   - C) Accounting
   - D) Auditing

<details>
<summary>Answers</summary>

1. **A.** `aaa new-model` turns on AAA and changes how lines authenticate.
2. **B.** TACACS+ is TCP 49. RADIUS is UDP 1812 and 1813.
3. **B.** TACACS+ encrypts the whole payload. RADIUS encrypts only the password.
4. **B.** The next method is tried only if the server is unreachable, not if it says no.
5. **C.** Accounting logs sessions and commands.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [33. SCP: copy a configuration between routers securely](../../4-network-services-and-security/33-scp-secure-file-transfer/)
