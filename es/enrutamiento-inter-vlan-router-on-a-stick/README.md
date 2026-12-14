# Enrutamiento inter-VLAN con router-on-a-stick: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../router-on-a-stick-inter-vlan-routing/) · Español · [Português](../../pt/roteamento-entre-vlans-router-on-a-stick/)

Un router 2911 enruta entre tres VLANs de un switch 2960 por un solo enlace troncal 802.1Q, con dos PCs en cada VLAN.

**Descarga:** [`router-on-a-stick-inter-vlan-routing.pkt`](../../router-on-a-stick-inter-vlan-routing/router-on-a-stick-inter-vlan-routing.pkt) (8 dispositivos, 7 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 1.6 (Direccionamiento IPv4 y subnetting), 2.1 (VLANs), 2.2 (Enlaces troncales y 802.1Q).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC-S1 | PC-PT | PC |
| PC-S2 | PC-PT | PC |
| PC-H1 | PC-PT | PC |
| PC-H2 | PC-PT | PC |
| PC-I1 | PC-PT | PC |
| PC-I2 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. En SW1, crea la VLAN 10 Sales, la VLAN 20 HR y la VLAN 30 IT, y asigna dos puertos de PC a cada una.
2. Configura G0/1 de SW1 como enlace troncal 802.1Q.
3. En R1, activa G0/0 y agrega las subinterfaces G0/0.10, G0/0.20 y G0/0.30 con `encapsulation dot1Q` y la puerta de enlace .1 de cada VLAN.
4. Asigna a cada PC su dirección estática (.10 o .11) y la puerta de enlace de su VLAN.
5. Haz ping desde cada VLAN a las otras dos.

## Comprueba tu trabajo

1. En PC-S1, Desktop > Command Prompt: `ping 192.168.20.10` y `ping 192.168.30.11`. El primer ping puede fallar por tiempo de espera mientras se resuelve ARP.
2. En R1: `show ip interface brief` muestra G0/0.10, G0/0.20 y G0/0.30 activas (up).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build me a Cisco Packet Tracer file for router-on-a-stick inter-VLAN routing. One 2911 router R1, one 2960 switch SW1, and six PCs: two in each of VLAN 10 (Sales, 192.168.10.0/24), VLAN 20 (HR, 192.168.20.0/24) and VLAN 30 (IT, 192.168.30.0/24). R1 G0/0 is an 802.1Q trunk to SW1 G0/1 with sub-interfaces G0/0.10, G0/0.20, G0/0.30 using .1 as each gateway. PCs use static addresses .10 and .11. Every PC must ping every other PC. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20router-on-a-stick%20inter-VLAN%20routing.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20and%20six%20PCs%3A%20two%20in%20each%20of%20VLAN%2010%20%28Sales%2C%20192.168.10.0%2F24%29%2C%20VLAN%2020%20%28HR%2C%20192.168.20.0%2F24%29%20and%20VLAN%2030%20%28IT%2C%20192.168.30.0%2F24%29.%20R1%20G0%2F0%20is%20an%20802.1Q%20trunk%20to%20SW1%20G0%2F1%20with%20sub-interfaces%20G0%2F0.10%2C%20G0%2F0.20%2C%20G0%2F0.30%20using%20.1%20as%20each%20gateway.%20PCs%20use%20static%20addresses%20.10%20and%20.11.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
