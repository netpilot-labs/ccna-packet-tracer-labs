# Lesson 42: Network management approaches: device, controller, cloud and code

[Free CCNA course](../../README.md) · Part 5. AI, and Network Operations and Management · CCNA 200-301 v2.0: 5.3

**Video:** coming

Manage a network from a controller instead of box by box, and call its REST API to read the devices.

## What you learn

- Compare device-based, controller-based, cloud-based and automation-based management
- Name the northbound and southbound sides of a controller
- Read a REST call and its JSON reply

## Lab

- [Lab 50. Controller-based networking with the Packet Tracer network controller](../../../5-ai-and-network-operations/50-network-controller-sdn/)
- [Lab 51. REST API calls and JSON from a PC to the network controller](../../../foundations/51-rest-api-json-network-controller/)

## Do this lesson

1. Watch the lesson video (the link above, once it is out).
2. Open the lab's **start** file in Packet Tracer and do the tasks on its page, then run its checks.
3. Open the **broken** file and find the planted faults with `show` commands and ping, then compare with the fault list on the lab page.
4. Take the quiz below without looking at the answers.
5. Tick lesson 42 in your copy of [PROGRESS.md](../../../PROGRESS.md).

## Quiz

1. Which approach keeps the network's configuration in files under version control?
   - A) Device-based
   - B) Infrastructure as code
   - C) Cloud-based
   - D) Console-based
2. A controller talks to applications through which API side?
   - A) Southbound
   - B) Northbound
   - C) Eastbound
   - D) Westbound
3. Which HTTP method reads data in a REST API?
   - A) GET
   - B) POST
   - C) PUT
   - D) DELETE
4. In controller-based networking, which plane moves to the controller?
   - A) Data plane
   - B) Control plane (the decisions)
   - C) Power plane
   - D) Nothing moves
5. What does this JSON hold: `{"hostname": "R1", "interfaces": ["G0/0", "G0/1"]}`?
   - A) An object with a string and an array
   - B) Two arrays
   - C) A list of objects
   - D) Invalid JSON

<details>
<summary>Answers</summary>

1. **B.** Infrastructure as code stores the desired configuration as code, usually in Git.
2. **B.** Northbound faces applications, often REST. Southbound faces devices.
3. **A.** GET reads, POST creates, PUT replaces, DELETE removes.
4. **B.** The devices keep forwarding while the controller centralizes the decisions and policy.
5. **A.** Curly braces make an object. Square brackets make an array.

</details>

## Questions?

Ask in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions).

**Next lesson:** [43. SNMP and syslog: what the network tells you](../../5-ai-and-network-operations/43-snmp-and-syslog/)
