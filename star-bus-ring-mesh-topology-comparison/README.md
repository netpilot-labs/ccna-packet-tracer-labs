# Star, bus, ring and mesh topologies compared: Cisco Packet Tracer lab (.pkt)

English · [Español](../es/comparacion-topologias-estrella-bus-anillo-malla/) · [Português](../pt/comparacao-topologias-estrela-barramento-anel-malha/)

Four separate networks in one file, four PCs in each, with a label above each one. The star is one switch. The bus is a line of four hubs, because Packet Tracer has no bus device and a hub shares one medium the way a bus does. The ring is four switches in a loop, and the mesh is four switches with a cable between every pair. No router joins them, so you test each one by itself. The mesh is at the right edge: scroll right or zoom out to see all of it.

**Download:** [`star-bus-ring-mesh-topology-comparison.pkt`](star-bus-ring-mesh-topology-comparison.pkt) (29 devices, 29 links). Packet Tracer 9.0 or later.

**Want this lab with your own addresses, or a new broken version?** [Build it from this prompt](https://app.netpilot.io/?prompt=For%20my%20project%20I%20need%20one%20Packet%20Tracer%20file%20that%20compares%20a%20star%2C%20a%20bus%2C%20a%20ring%20and%20a%20mesh%20network%20side%20by%20side%2C%20four%20PCs%20in%20each%2C%20with%20a%20label%20above%20each%20one%2C%20so%20I%20can%20ping%20inside%20each%20network%20and%20show%20what%20happens%20when%20a%20cable%20is%20cut%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=star-bus-ring-mesh-topology-comparison-top).

**Verified:** Opened and checked in Cisco Packet Tracer 9.0.1 on 2026-12-27: every check below passed there.

**CCNA 200-301 v2.0:** 2.4 (Layer 2 and layer 3 connectivity with show, ping and traceroute).

**CCNA 200-301 v1.1:** 1.13 (Switching concepts).

## What is in the file

| Device | Model | Type |
|---|---|---|
| SW-Star | 2960-24TT | Switch |
| Ring-SW1 | 2960-24TT | Switch |
| Ring-SW2 | 2960-24TT | Switch |
| Ring-SW3 | 2960-24TT | Switch |
| Ring-SW4 | 2960-24TT | Switch |
| Mesh-SW1 | 2960-24TT | Switch |
| Mesh-SW2 | 2960-24TT | Switch |
| Mesh-SW3 | 2960-24TT | Switch |
| Mesh-SW4 | 2960-24TT | Switch |
| Star-PC1 | PC-PT | PC |
| Star-PC2 | PC-PT | PC |
| Star-PC3 | PC-PT | PC |
| Star-PC4 | PC-PT | PC |
| Bus-PC1 | PC-PT | PC |
| Bus-PC2 | PC-PT | PC |
| Bus-PC3 | PC-PT | PC |
| Bus-PC4 | PC-PT | PC |
| Ring-PC1 | PC-PT | PC |
| Ring-PC2 | PC-PT | PC |
| Ring-PC3 | PC-PT | PC |
| Ring-PC4 | PC-PT | PC |
| Mesh-PC1 | PC-PT | PC |
| Mesh-PC2 | PC-PT | PC |
| Mesh-PC3 | PC-PT | PC |
| Mesh-PC4 | PC-PT | PC |
| Bus-H1 | Hub-PT | Hub |
| Bus-H2 | Hub-PT | Hub |
| Bus-H3 | Hub-PT | Hub |
| Bus-H4 | Hub-PT | Hub |

Every device is configured: open the CLI tab, or Config for PCs and servers, to see the commands.

## Tasks

Practice on blank devices in a new Packet Tracer file, or find each step in this one:

1. Build the star: SW-Star with Star-PC1 to Star-PC4 on F0/1 to F0/4. The PCs are 192.168.1.1 to 192.168.1.4, mask 255.255.255.0.
2. Build the bus: hubs Bus-H1 to Bus-H4 cabled in a line, one PC on each, 192.168.2.1 to 192.168.2.4.
3. Build the ring: Ring-SW1 to Ring-SW4 cabled in a loop, one PC on each, 192.168.3.1 to 192.168.3.4.
4. Build the mesh: Mesh-SW1 to Mesh-SW4 with all six cables between them, one PC on each, 192.168.4.1 to 192.168.4.4.
5. On the ring and mesh switches, run `show spanning-tree` and note which ports are blocked (BLK) before you cut anything.
6. Before each cut, write down which PCs you expect to lose. Then delete one PC's cable in the star, the cable between Bus-H2 and Bus-H3 in the bus, and one switch-to-switch cable in the ring and in the mesh, and compare.

## Check your work

1. In each of the four networks, ping from every PC to the other three: all of them reply.
2. Delete the cable between Ring-SW1 and Ring-SW2 and let spanning tree settle (about 30 seconds, or click Fast Forward Time twice). The port that was blocked opens, Ring-PC1 pings Ring-PC2 (192.168.3.2), and Ring-PC3 pings Ring-PC4 (192.168.3.4).
3. Delete the cable between Mesh-SW1 and Mesh-SW2 and wait the same way. A blocked link opens, Mesh-PC1 pings Mesh-PC2 (192.168.4.2), and Mesh-PC3 pings Mesh-PC4 (192.168.4.4).

## The prompt that built it

This file was built by [NetPilot](https://netpilot.io) from this prompt, word for word:

> For my project I need one Packet Tracer file that compares a star, a bus, a ring and a mesh network side by side, four PCs in each, with a label above each one, so I can ping inside each network and show what happens when a cable is cut.

## Get your own version

Change the prompt (other addresses, more devices, another model, a Packet Tracer 8.2 file) and get a new `.pkt`:

- **NetPilot app:** [open this prompt in NetPilot](https://app.netpilot.io/?prompt=For%20my%20project%20I%20need%20one%20Packet%20Tracer%20file%20that%20compares%20a%20star%2C%20a%20bus%2C%20a%20ring%20and%20a%20mesh%20network%20side%20by%20side%2C%20four%20PCs%20in%20each%2C%20with%20a%20label%20above%20each%20one%2C%20so%20I%20can%20ping%20inside%20each%20network%20and%20show%20what%20happens%20when%20a%20cable%20is%20cut%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=star-bus-ring-mesh-topology-comparison-bottom), edit it, and download the file from the export card.
- **ChatGPT:** add [the NetPilot plugin](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32), then paste the prompt.
- **Claude:** add [the NetPilot connector](https://claude.ai/directory/netpilot), then paste the prompt.

Did this lab help? [Star the repository](https://github.com/netpilot-labs/ccna-packet-tracer-labs) so other CCNA students can find it.

[All Packet Tracer labs](../README.md)
