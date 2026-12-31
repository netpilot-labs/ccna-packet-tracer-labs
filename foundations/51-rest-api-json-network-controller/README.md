# 51. REST API calls and JSON from a PC to the network controller: Cisco Packet Tracer lab (.pkt)

English · [Español](../../es/51-api-rest-y-json-con-network-controller/) · [Português](../../pt/51-api-rest-e-json-com-network-controller/)

![Packet Tracer workspace of the lab: R1, SW1, PC1, NC1](images/topology.png)

Your first API calls, from a PC to a controller. Four short Python scripts ask for a ticket, start a discovery, list the devices and pull one value out of the JSON that comes back.

**Section:** Foundations · **Level:** ⭐⭐⭐ · **Time:** about 40 minutes

**CCNA 200-301 v2.0:** Not named in the v2.0 topics: still the base under them.

**v1.1, last test day 2 February 2027:** 6.5 (REST APIs), 6.7 (JSON).

## What you learn

- Match an HTTP verb to its job: POST creates, GET reads, PUT updates, DELETE removes
- Get a ticket from a REST API and send it in a header
- Read a JSON answer: objects, arrays, keys and values

## Download

| File | What it is |
|---|---|
| [`rest-api-json-network-controller-start.pkt`](rest-api-json-network-controller-start.pkt) | Devices placed and cabled, nothing configured: do the tasks here |
| [`rest-api-json-network-controller-solution.pkt`](rest-api-json-network-controller-solution.pkt) | The finished lab |
| [`rest-api-json-network-controller-broken.pkt`](rest-api-json-network-controller-broken.pkt) | The finished lab with 3 planted faults to find and fix |

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20REST%20API%20calls%20to%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20one%20Network%20Controller%20NC1%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%20and%20PC1%20to%20SW1%20F0%2F2.%20Everything%20is%20in%20VLAN%201%20on%20192.168.51.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.51.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.51.2%2C%20NC1%20is%20192.168.51.10%20and%20PC1%20is%20192.168.51.20%2C%20all%20with%20the%20gateway%20192.168.51.1.%20R1%20and%20SW1%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20version%202%20%28ip%20ssh%20version%202%29%2C%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC1%20has%20four%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Get%20ticket%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Aprint%28reply.status_code%29%0Aprint%28reply.text%29%0Aprint%28requests.get%28base%20%2B%20%22%2Fnetwork-device%22%29.status_code%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.51.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29%0Aprint%28answer.status_code%29%0Aprint%28answer.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Show%20SW1%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%2Fip-address%2F192.168.51.2%22%2C%20headers%3Dkind%29%0Adevice%20%3D%20answer.json%28%29%0Aprint%28device%5B%22hostname%22%5D%29%0Aprint%28device%5B%22managementIpAddress%22%5D%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=51-rest-api-json-network-controller-top).

Packet Tracer 9.0 or later. Checked in Cisco Packet Tracer 9.0.1 on 2026-12-18: every check below passed there, and every planted fault showed its symptom.

## Devices

| Device | Model | Type |
|---|---|---|
| R1 | ISR4331 | Router |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| NC1 | NetworkController | NetworkController |

## Tasks

Open the start file and:

1. On R1, G0/0/0 192.168.51.1/24, up. On SW1, interface Vlan1 192.168.51.2/24, up, with the default gateway 192.168.51.1. Give NC1 192.168.51.10/24 and PC1 192.168.51.20/24, both with the gateway 192.168.51.1.
2. On R1 and SW1: the enable secret Cisco123, the domain name lab.local, 1024-bit RSA keys, and the local user netops with privilege 15 and the secret Cisco123. On `line vty 0 4`, `login local` and `transport input ssh telnet`.
3. On PC1, open http://192.168.51.10 in the Web Browser and create the administrator account admin with the password Cisco123.
4. On PC1, Programming, make a Python project that sends POST to `http://192.168.51.10/api/v1/ticket` with the username and password as JSON. Print the status code and the body.
5. Send GET to `/network-device` without the ticket, then with it in the header `X-Auth-Token`, and compare the two status codes.
6. Add the device login with POST to `/global-credential/cli`, then start a CDP discovery from 192.168.51.1 with POST to `/discovery`. The solution file's `Discover devices` shows both bodies.
7. After two minutes, send GET to `/network-device/ip-address/192.168.51.2` and print only the hostname from the JSON.

## Check your work

1. In the solution file, on PC1, Programming: run `Get ticket`. 201, then JSON with a `serviceTicket`, then 403 for the call that sent no ticket.

   ![In Packet Tracer: Check your work 1](images/check-1.png)

2. Run `Discover devices`, wait two minutes, then run `List devices`. 200, then JSON whose `response` is an array with one object for R1 and one for SW1.

   ![In Packet Tracer: Check your work 2](images/check-2.png)

   ![In Packet Tracer: Check your work 2](images/check-2b.png)

3. Run `Show SW1`. Two lines: SW1 and 192.168.51.2, two values taken out of the JSON by their keys.

   ![In Packet Tracer: Check your work 3](images/check-3.png)

## Common exam traps

- Codes that start with 2 mean it worked (200 OK, 201 Created). With 4 the request is wrong (401 or 403 no valid login, 404 no such address). Packet Tracer's controller answers 403 to a missing ticket. With 5 the server failed.
- JSON keys are case sensitive and always in double quotes. `{ }` is an object, `[ ]` is an array, and there is no comma after the last item.
- CRUD to HTTP: create is POST, read is GET, update is PUT or PATCH, delete is DELETE.

<details>
<summary>Hints</summary>

- Packet Tracer asks on opening whether the controller may use the external network. No is fine: PC1 is inside the lab.
- The controller can take two minutes to answer after the file opens. Run the script again if the first call fails.
- The order is always the same: POST for a ticket, keep the `serviceTicket`, send it in `X-Auth-Token` on every later call.
- In Python, `reply.json()` turns the JSON text into a dictionary, so `reply.json()["response"]["serviceTicket"]` walks down two keys.
- All four scripts are saved in the solution file, on PC1, Programming.

</details>

<details>
<summary>Full solution configs</summary>

**R1**

```
hostname R1
enable secret Cisco123
username netops privilege 15 secret Cisco123
ip domain-name lab.local
ip ssh version 2
cdp run
interface GigabitEthernet0/0/0
 ip address 192.168.51.1 255.255.255.0
 no shutdown
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

**SW1**

```
hostname SW1
enable secret Cisco123
username netops privilege 15 secret Cisco123
ip domain-name lab.local
ip ssh version 2
cdp run
interface Vlan1
 ip address 192.168.51.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.51.1
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

</details>

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** `Get ticket` prints 404 and Not Found instead of 201, no `serviceTicket`, then 403. **Fix:** In `Get ticket`, the address ends in `/ticket`, not `/tickets`.

   ![Symptom 1](images/fault-1.png)

2. **Symptom:** `List devices` prints 403 and "Ticket-based authorization: empty ticket.", although the same sign-in works in `Discover devices`. **Fix:** In `List devices`, the ticket goes in the header `X-Auth-Token`, not `X-Token`.

   ![Symptom 2](images/fault-2.png)

3. **Symptom:** After a discovery, `Show SW1` stops with `KeyError: hostName on line 11`. **Fix:** In `Show SW1`, the key is `hostname`, all in lower case.

   ![Symptom 3](images/fault-3.png)

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

---

[← Previous](../../foundations/38-tftp-ftp-config-backup/) · [All CCNA labs](../../README.md)

Want this with your own addresses or devices? It was built from one prompt: [make your own version](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20REST%20API%20calls%20to%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20one%20Network%20Controller%20NC1%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%20and%20PC1%20to%20SW1%20F0%2F2.%20Everything%20is%20in%20VLAN%201%20on%20192.168.51.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.51.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.51.2%2C%20NC1%20is%20192.168.51.10%20and%20PC1%20is%20192.168.51.20%2C%20all%20with%20the%20gateway%20192.168.51.1.%20R1%20and%20SW1%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20version%202%20%28ip%20ssh%20version%202%29%2C%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC1%20has%20four%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Get%20ticket%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Aprint%28reply.status_code%29%0Aprint%28reply.text%29%0Aprint%28requests.get%28base%20%2B%20%22%2Fnetwork-device%22%29.status_code%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.51.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29%0Aprint%28answer.status_code%29%0Aprint%28answer.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Show%20SW1%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%2Fip-address%2F192.168.51.2%22%2C%20headers%3Dkind%29%0Adevice%20%3D%20answer.json%28%29%0Aprint%28device%5B%22hostname%22%5D%29%0Aprint%28device%5B%22managementIpAddress%22%5D%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=51-rest-api-json-network-controller-bottom).
