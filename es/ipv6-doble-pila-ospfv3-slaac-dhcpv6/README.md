# IPv6 doble pila (dual stack) con OSPFv3, SLAAC y DHCPv6 sin estado: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../ipv6-dual-stack-ospfv3-dhcpv6/) · Español · [Português](../../pt/ipv6-dual-stack-ospfv3-slaac-dhcpv6/)

Tres routers 2911 ejecutan OSPFv2 y OSPFv3 en paralelo. Una sede usa IPv6 estático en sus PCs, la otra SLAAC con DHCPv6 sin estado para el DNS.

**Descarga:** [`ipv6-dual-stack-ospfv3-dhcpv6.pkt`](../../ipv6-dual-stack-ospfv3-dhcpv6/ipv6-dual-stack-ospfv3-dhcpv6.pkt) (9 dispositivos, 8 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 1.8 (Direccionamiento IPv6 y prefijo), 1.9 (Tipos de direcciones IPv6), 3.4 (OSPFv2 de área única).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Direcciona los tres enlaces entre routers con IPv4 10.0.x.0/30 e IPv6 2001:db8:0:x::/64.
2. Activa `ipv6 unicast-routing` y ejecuta OSPFv2 y OSPFv3 en el área 0 en todos los routers.
3. Asigna a los PCs de la LAN de R1 direcciones IPv6 estáticas en 2001:db8:1::/64.
4. En la LAN de R3, deja que los PCs tomen dirección por SLAAC y el servidor DNS 2001:db8:1::100 por DHCPv6 sin estado.
5. Haz ping por IPv6 desde cada PC a todos los demás, y encuentra la dirección link-local de cada interfaz de router.

## Comprueba tu trabajo

1. En un PC de la LAN de R3, Desktop > IP Configuration > IPv6 Automatic muestra una dirección 2001:db8:3::.
2. Desde ese PC, haz ping a la dirección IPv6 de un PC de la LAN de R1.
3. En R2: `show ipv6 ospf neighbor`.

Guía paso a paso (en inglés): [IPv6 dual stack with OSPFv3, SLAAC and stateless DHCPv6 en el blog de NetPilot](https://netpilot.io/blog/configure-ipv6-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer IPv6 lab: three 2911 routers R1, R2, R3 in a line, dual stack (IPv4 10.0.x.0/30 between them and IPv6 2001:db8:0:x::/64), OSPFv2 and OSPFv3 area 0. R1's LAN 2001:db8:1::/64 has two PCs with static IPv6 addresses. R3's LAN 2001:db8:3::/64 gives its two PCs addresses by SLAAC with stateless DHCPv6 for the DNS server 2001:db8:1::100. Every PC pings every other PC over IPv6. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IPv6%20lab%3A%20three%202911%20routers%20R1%2C%20R2%2C%20R3%20in%20a%20line%2C%20dual%20stack%20%28IPv4%2010.0.x.0%2F30%20between%20them%20and%20IPv6%202001%3Adb8%3A0%3Ax%3A%3A%2F64%29%2C%20OSPFv2%20and%20OSPFv3%20area%200.%20R1%27s%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20has%20two%20PCs%20with%20static%20IPv6%20addresses.%20R3%27s%20LAN%202001%3Adb8%3A3%3A%3A%2F64%20gives%20its%20two%20PCs%20addresses%20by%20SLAAC%20with%20stateless%20DHCPv6%20for%20the%20DNS%20server%202001%3Adb8%3A1%3A%3A100.%20Every%20PC%20pings%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
