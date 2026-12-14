# SSH on a router and a switch: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/configurar-ssh-en-router-y-switch/) · [Português](../pt/configurar-ssh-roteador-e-switch/)

A 1941 router and a 2960 switch with SSH version 2 only, a local admin user, an enable secret and a management VLAN, reached from an admin PC.

**Download:** [`ssh-router-switch-configuration.pkt`](ssh-router-switch-configuration.pkt) (3 devices, 2 links). Packet Tracer 9.0 or later.

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301:** covers topics 2.8 (Device management access), 4.8 (SSH remote access), 5.3 (Local passwords).

## What is in the file

| Device | Model | Type |
|---|---|---|
| R1 | 1941 | Router |
| S1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Put R1 (.1), S1 (.2) and the admin PC (.10) on management VLAN 99, 192.168.99.0/24.
2. On both devices, set the hostname, the domain netlab.local and generate 1024-bit RSA keys.
3. Turn on `ip ssh version 2`, add the local user admin and the enable secret.
4. Allow only SSH on the VTY lines with `login local` and a 5-minute timeout.
5. Log in to both devices from the PC by SSH.

## Check your work

1. On the PC, Command Prompt: `ssh -l admin 192.168.99.1` and `ssh -l admin 192.168.99.2` both log in.
2. On R1: `show ip ssh` shows version 2.0.

Step-by-step guide: [SSH on a router and a switch on the NetPilot blog](https://netpilot.io/blog/configure-ssh-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer SSH lab: a 1941 router R1 and a 2960 switch S1 with a management VLAN 99 (192.168.99.0/24, R1 .1, S1 .2) and an admin PC .10. On both devices: hostname, domain netlab.local, RSA keys 1024 bits generated, ip ssh version 2, local user admin secret Admin123, enable secret Enable123, VTY lines SSH only with login local, and a timeout of 5 minutes. The PC logs in to both by SSH. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20SSH%20lab%3A%20a%201941%20router%20R1%20and%20a%202960%20switch%20S1%20with%20a%20management%20VLAN%2099%20%28192.168.99.0%2F24%2C%20R1%20.1%2C%20S1%20.2%29%20and%20an%20admin%20PC%20.10.%20On%20both%20devices%3A%20hostname%2C%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%20generated%2C%20ip%20ssh%20version%202%2C%20local%20user%20admin%20secret%20Admin123%2C%20enable%20secret%20Enable123%2C%20VTY%20lines%20SSH%20only%20with%20login%20local%2C%20and%20a%20timeout%20of%205%20minutes.%20The%20PC%20logs%20in%20to%20both%20by%20SSH.%20Do%20not%20ask%20me%20questions.), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

[All Packet Tracer labs](../README.md)
