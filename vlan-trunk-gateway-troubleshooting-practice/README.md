# VLAN troubleshooting practice with three planted faults: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/practica-troubleshooting-vlan-trunk-gateway/) · [Português](../pt/pratica-troubleshooting-vlan-trunk-gateway/)

One 2911 router, two switches, two VLANs and six PCs, with three faults planted on purpose. Nothing in the file says where they are. The prompt further down names the kinds of fault, so skip it if you want to start blind. PC6 is at the right edge: scroll right or zoom out to see it.

**Download:** [`vlan-trunk-gateway-troubleshooting-practice.pkt`](vlan-trunk-gateway-troubleshooting-practice.pkt) (9 devices, 8 links). Packet Tracer 9.0 or later.

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Make%20me%20a%20Packet%20Tracer%20troubleshooting%20practice%20lab%3A%20one%20router%2C%20two%20switches%2C%20two%20VLANs%20and%20six%20PCs%2C%20with%20exactly%20three%20faults%20planted%20on%20purpose%3A%20a%20PC%20port%20in%20the%20wrong%20VLAN%2C%20a%20VLAN%20missing%20from%20the%20trunk%20between%20the%20switches%2C%20and%20a%20PC%20with%20the%20wrong%20default%20gateway.%20Do%20not%20show%20the%20faults%20in%20the%20file.%20Give%20me%20the%20answer%20key%20here%20in%20the%20chat%2C%20with%20the%20commands%20that%20fix%20each%20one%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=vlan-trunk-gateway-troubleshooting-practice-top).

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-27: every check below passed there.

**CCNA 200-301 v2.0:** 1.6 (Wired and wireless client connectivity), 2.4 (Layer 2 and layer 3 connectivity with show, ping and traceroute).

**CCNA 200-301 v1.1:** 1.10 (Client IP settings), 2.1 (VLANs), 2.2 (Trunks and 802.1Q).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| PC5 | PC-PT | PC |
| PC6 | PC-PT | PC |

Every device is configured, with 3 faults planted. The answers are folded at the bottom of this page.

## Tasks

Open the file and:

1. Read the plan. VLAN 10 Sales is 192.168.10.0/24: PC1 .11, PC3 .13 and PC5 .15. VLAN 20 Engineering is 192.168.20.0/24: PC2 .12, PC4 .14 and PC6 .16. The gateway is .1 in each, on R1. PC1 to PC3 are on SW1 and PC4 to PC6 on SW2.
2. From each PC, ping a PC in the other VLAN and one in its own. Write down which pings fail before you change anything.
3. On SW1 and SW2, run `show vlan brief` and compare each PC's port with the plan.
4. On both switches, run `show interfaces trunk` and read the allowed VLANs.
5. On each PC, run `ipconfig` and compare the address and the gateway with the plan.
6. Fix one fault at a time and ping again after each fix.

## Check your work

1. Before any fix: PC1 pings PC2 (192.168.20.12), though the first try can fail. PC3, PC4, PC5 and PC6 cannot reach the other VLAN. PC5 still pings PC1 (192.168.10.11).
2. After your three fixes: PC3 pings PC2 (192.168.20.12), PC4 pings PC5 (192.168.10.15), PC5 pings PC2 and PC6 pings PC1 (192.168.10.11). PC1 still pings PC2.

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Make me a Packet Tracer troubleshooting practice lab: one router, two switches, two VLANs and six PCs, with exactly three faults planted on purpose: a PC port in the wrong VLAN, a VLAN missing from the trunk between the switches, and a PC with the wrong default gateway. Do not show the faults in the file. Give me the answer key here in the chat, with the commands that fix each one.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Make%20me%20a%20Packet%20Tracer%20troubleshooting%20practice%20lab%3A%20one%20router%2C%20two%20switches%2C%20two%20VLANs%20and%20six%20PCs%2C%20with%20exactly%20three%20faults%20planted%20on%20purpose%3A%20a%20PC%20port%20in%20the%20wrong%20VLAN%2C%20a%20VLAN%20missing%20from%20the%20trunk%20between%20the%20switches%2C%20and%20a%20PC%20with%20the%20wrong%20default%20gateway.%20Do%20not%20show%20the%20faults%20in%20the%20file.%20Give%20me%20the%20answer%20key%20here%20in%20the%20chat%2C%20with%20the%20commands%20that%20fix%20each%20one%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=vlan-trunk-gateway-troubleshooting-practice-bottom), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

<details>
<summary>The faults in the broken file</summary>

1. **Symptom:** PC3 cannot reach PC2. SW1 Fa0/3 is in VLAN 20, but PC3 has a VLAN 10 address. **Fix:** On SW1 Fa0/3, `switchport access vlan 10`.

2. **Symptom:** PC4 and PC6 cannot reach VLAN 10. The trunk between SW1 and SW2 allows only VLAN 10. **Fix:** `switchport trunk allowed vlan add 20` on SW1 G0/2 and on SW2 G0/1.

3. **Symptom:** PC5 pings PC1 in its own VLAN but nothing in VLAN 20. Its default gateway is 192.168.10.254. **Fix:** On PC5, Desktop > IP Configuration, set the default gateway to 192.168.10.1.

</details>

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

[All Packet Tracer labs](../README.md)
