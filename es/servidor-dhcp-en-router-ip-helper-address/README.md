# DHCP en un router para VLANs y una LAN remota con ip helper-address: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../dhcp-server-router-packet-tracer/) · Español · [Português](../../pt/servidor-dhcp-no-roteador-ip-helper-address/)

Un router 1941 entrega DHCP a dos VLANs mediante router-on-a-stick y a la LAN de un segundo router mediante un relay DHCP.

**Descarga:** [`dhcp-server-router-packet-tracer.pkt`](../../dhcp-server-router-packet-tracer/dhcp-server-router-packet-tracer.pkt) (10 dispositivos, 9 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 2.1 (VLANs), 4.3 (DHCP y DNS), 4.6 (Cliente DHCP y relay).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| PC5 | PC-PT | PC |
| PC6 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Configura router-on-a-stick en R1 para la VLAN 10 y la VLAN 20, puerta de enlace .1.
2. En R1, excluye las primeras diez direcciones de cada red y agrega un pool DHCP por red con DNS 8.8.8.8.
3. Agrega un pool para la LAN de R2, 192.168.30.0/24, y configura `ip helper-address` en la interfaz LAN de R2.
4. Configura todos los PCs en DHCP y comprueba de qué pool salió cada dirección.

## Comprueba tu trabajo

1. Cada PC: Desktop > IP Configuration > DHCP recibe una dirección de su propio pool.
2. En R1: `show ip dhcp binding` lista todos los PCs.

Guía paso a paso (en inglés): [DHCP on a router for VLANs and a remote LAN with ip helper-address en el blog de NetPilot](https://netpilot.io/blog/configure-dhcp-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer DHCP lab: a 1941 router R1 is the DHCP server for two VLANs on a 2960 switch through router-on-a-stick, VLAN 10 192.168.10.0/24 and VLAN 20 192.168.20.0/24, gateway .1, the first ten addresses excluded, DNS 8.8.8.8. A second router R2 has a LAN 192.168.30.0/24 whose PCs get addresses from R1 through ip helper-address. Two PCs per network, all on DHCP. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20DHCP%20lab%3A%20a%201941%20router%20R1%20is%20the%20DHCP%20server%20for%20two%20VLANs%20on%20a%202960%20switch%20through%20router-on-a-stick%2C%20VLAN%2010%20192.168.10.0%2F24%20and%20VLAN%2020%20192.168.20.0%2F24%2C%20gateway%20.1%2C%20the%20first%20ten%20addresses%20excluded%2C%20DNS%208.8.8.8.%20A%20second%20router%20R2%20has%20a%20LAN%20192.168.30.0%2F24%20whose%20PCs%20get%20addresses%20from%20R1%20through%20ip%20helper-address.%20Two%20PCs%20per%20network%2C%20all%20on%20DHCP.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
