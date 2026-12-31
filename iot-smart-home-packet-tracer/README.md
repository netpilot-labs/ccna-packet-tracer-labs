# IoT smart home with a home gateway and IoT server: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/casa-inteligente-iot/) · [Português](../pt/casa-inteligente-iot-home-gateway/)

A home gateway, an IoT server, a smart door, lamp, motion detector and webcam registered to it, and a smartphone that controls them.

**Download:** [`iot-smart-home-packet-tracer.pkt`](iot-smart-home-packet-tracer.pkt) (7 devices, 1 link). Packet Tracer 9.0 or later.

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IoT%20smart%20home%3A%20a%20home%20gateway%20%28DLC100%29%20with%20SSID%20HOME%2C%20a%20server%20running%20the%20IoT%20service%20with%20user%20admin%20%2F%20admin123%2C%20and%20a%20smart%20door%2C%20smart%20lamp%20%28light%29%2C%20motion%20detector%20and%20webcam%20all%20registered%20to%20the%20IoT%20server%2C%20plus%20a%20smartphone%20on%20the%20same%20wireless%20that%20logs%20in%20and%20controls%20them.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=iot-smart-home-packet-tracer-top).

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-14: every check below passed there.

**CCNA 200-301 v2.0:** 1.5 (Wireless principles).

**CCNA 200-301 v1.1:** 1.1 (Network components), 1.2 (Network topology architectures), 1.11 (Wireless principles).

## What is in the file

| Device | Model | Type |
|---|---|---|
| IoTServer | Server-PT | Server |
| Phone1 | SMARTPHONE-PT | Smartphone |
| HG1 | DLC100 | Home gateway |
| Door1 | Door | MCUComponent |
| Lamp1 | Light | MCUComponent |
| Motion1 | Motion Detector | MCUComponent |
| Cam1 | Webcam | MCUComponent |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Set the home gateway's SSID to HOME.
2. Turn on the IoT service on the server with user admin / admin123.
3. Join the door, lamp, motion detector and webcam to HOME and register each one to the IoT server.
4. Join the smartphone to HOME, log in to the IoT server and switch the lamp on and off.

## Check your work

1. Give the devices about 2 minutes to register with the IoT server.
2. On the smartphone, Desktop > IoT Monitor: set the server address to 192.168.25.10 (not the home gateway's 192.168.25.1) and log in as admin / admin123. Door1, Lamp1, Motion1 and Cam1 are listed.
3. Turn the lamp on and off from the phone.

Step-by-step guide: [IoT smart home with a home gateway and IoT server on the NetPilot blog](https://netpilot.io/blog/build-smart-home-iot-packet-tracer).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> Build a Cisco Packet Tracer IoT smart home: a home gateway (DLC100) with SSID HOME, a server running the IoT service with user admin / admin123, and a smart door, smart lamp (light), motion detector and webcam all registered to the IoT server, plus a smartphone on the same wireless that logs in and controls them. Do not ask me questions.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IoT%20smart%20home%3A%20a%20home%20gateway%20%28DLC100%29%20with%20SSID%20HOME%2C%20a%20server%20running%20the%20IoT%20service%20with%20user%20admin%20%2F%20admin123%2C%20and%20a%20smart%20door%2C%20smart%20lamp%20%28light%29%2C%20motion%20detector%20and%20webcam%20all%20registered%20to%20the%20IoT%20server%2C%20plus%20a%20smartphone%20on%20the%20same%20wireless%20that%20logs%20in%20and%20controls%20them.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=iot-smart-home-packet-tracer-bottom), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

[All Packet Tracer labs](../README.md)
