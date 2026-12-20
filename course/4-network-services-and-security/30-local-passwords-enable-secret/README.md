# Lesson 30: Device access with local passwords and enable secret

[Free CCNA course](../../README.md) · Part 4. Network Services and Security · CCNA 200-301 v2.0: 4.1

**Video:** coming

Lock the console, the remote lines and privileged mode with passwords that are not stored in clear text.

## What you learn

- Set the enable secret
- Protect console and VTY lines
- Create local users and use them to log in

## Lab

- [Lab 40. Device access with local passwords and enable secret](../../../4-network-services-and-security/40-local-passwords-enable-secret/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 30 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which is stored as a hash?
   - A) `enable password`
   - B) `enable secret`
   - C) `password` on a line
   - D) `banner motd`
2. What does `service password-encryption` do?
   - A) Hashes every password strongly
   - B) Hides clear-text passwords with weak type 7 encryption
   - C) Encrypts the whole configuration
   - D) Turns on SSH
3. On a line, what does `login local` do?
   - A) Uses the line password
   - B) Asks for a username and password from the local user list
   - C) Turns login off
   - D) Uses RADIUS
4. A console line has `password cisco` but no `login`. What happens?
   - A) It asks for the password
   - B) It does not ask for any password
   - C) It rejects everyone
   - D) It uses the enable secret
5. Which command creates a local user with a hashed password?
   - A) `username admin secret Str0ng!`
   - B) `user admin password Str0ng!`
   - C) `enable username admin`
   - D) `aaa user admin`

<details>
<summary>Answers</summary>

1. **B.** `enable secret` is hashed. If both are set, it is used instead of `enable password`.
2. **B.** Type 7 only hides passwords from a glance. It can be reversed easily.
3. **B.** `login local` checks users made with `username ... secret ...`.
4. **B.** Without `login` the line password is never checked.
5. **A.** `username ... secret` stores a hash.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [31. Managing devices: console, Telnet and SSH](../../4-network-services-and-security/31-console-telnet-ssh/)
