# Teléfonos IP y VLAN de voz con modelos exactos: 2811, 3650, 3560, hub y AP: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../ip-phones-voice-vlan-cme-exact-models/) · Español · [Português](../../pt/telefonia-ip-vlan-de-voz-cme/)

Un laboratorio armado según una lista exacta de dispositivos y puertos: un 2811 con el servicio de telefonía, un núcleo 3650-24PS, un switch de piso 3560-24PS, un hub, un punto de acceso y dos teléfonos IP 7960, con una nota por subred en el lienzo.

**Descarga:** [`ip-phones-voice-vlan-cme-exact-models.pkt`](../../ip-phones-voice-vlan-cme-exact-models/ip-phones-voice-vlan-cme-exact-models.pkt) (10 dispositivos, 8 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 1.1 (Componentes de red), 2.1 (VLANs), 2.2 (Enlaces troncales y 802.1Q).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| EDGE | 2811 | Router |
| CORE | 3650-24PS | Switch de capa 3 |
| FLOOR1 | 3560-24PS | Switch de capa 3 |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Punto de acceso |
| LAP1 | Laptop-PT | Laptop |
| HUB1 | Hub-PT | Hub |
| PHONE1 | 7960 | Teléfono IP |
| PHONE2 | 7960 | Teléfono IP |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Coloca cada dispositivo con el modelo y el nombre exactos del enunciado, y conecta cada puerto como se indica.
2. Crea la VLAN de datos 10 y la VLAN de voz 20 y enruta las dos en CORE.
3. En FLOOR1, configura los puertos de los teléfonos con la VLAN de datos y `switchport voice vlan 20`.
4. En EDGE, configura el servicio de telefonía con las extensiones 1001 y 1002.
5. Llama de un teléfono al otro, y haz ping a PC2 y a LAP1 desde PC1.

## Comprueba tu trabajo

1. Cada dispositivo tiene el nombre y el modelo del enunciado y está en el puerto indicado.
2. PHONE1 y PHONE2 muestran cada uno una de las extensiones 1001 y 1002 (cuál recibe cada teléfono depende del orden en que se registran). Marca la extensión del otro teléfono: suena.
3. PC1 hace ping a PC2 y a LAP1.

Guía paso a paso (en inglés): [IP phones and a voice VLAN on exact models: 2811, 3650, 3560, hub and AP en el blog de NetPilot](https://netpilot.io/blog/configure-voip-cisco-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer file with exactly these devices and models: router EDGE (2811) running the IP phone service, switch CORE (3650-24PS), switch FLOOR1 (3560-24PS), a hub HUB1, an AccessPoint-PT AP1, two IP phones (7960) PHONE1 and PHONE2, PC1 and PC2 and a Laptop LAP1 on AP1. EDGE Fa0/0 to CORE G1/0/1. CORE G1/0/2 to FLOOR1 G0/1. FLOOR1 Fa0/1 to HUB1. PC1 on HUB1, PC2 on FLOOR1 Fa0/2, phones on FLOOR1 Fa0/3 and Fa0/4, AP1 on CORE G1/0/3. Data VLAN 10 (10.1.10.0/24) and voice VLAN 20 (10.1.20.0/24), CORE routes both, phones get extensions 1001 and 1002. Put a note on the canvas next to each network with its subnet. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20file%20with%20exactly%20these%20devices%20and%20models%3A%20router%20EDGE%20%282811%29%20running%20the%20IP%20phone%20service%2C%20switch%20CORE%20%283650-24PS%29%2C%20switch%20FLOOR1%20%283560-24PS%29%2C%20a%20hub%20HUB1%2C%20an%20AccessPoint-PT%20AP1%2C%20two%20IP%20phones%20%287960%29%20PHONE1%20and%20PHONE2%2C%20PC1%20and%20PC2%20and%20a%20Laptop%20LAP1%20on%20AP1.%20EDGE%20Fa0%2F0%20to%20CORE%20G1%2F0%2F1.%20CORE%20G1%2F0%2F2%20to%20FLOOR1%20G0%2F1.%20FLOOR1%20Fa0%2F1%20to%20HUB1.%20PC1%20on%20HUB1%2C%20PC2%20on%20FLOOR1%20Fa0%2F2%2C%20phones%20on%20FLOOR1%20Fa0%2F3%20and%20Fa0%2F4%2C%20AP1%20on%20CORE%20G1%2F0%2F3.%20Data%20VLAN%2010%20%2810.1.10.0%2F24%29%20and%20voice%20VLAN%2020%20%2810.1.20.0%2F24%29%2C%20CORE%20routes%20both%2C%20phones%20get%20extensions%201001%20and%201002.%20Put%20a%20note%20on%20the%20canvas%20next%20to%20each%20network%20with%20its%20subnet.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
