# IPv6 básico: SLAAC y rutas estáticas IPv6: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../ipv6-slaac-static-routing-packet-tracer/) · Español · [Português](../../pt/ipv6-basico-slaac-rota-estatica/)

Dos routers 1941 con enrutamiento unicast IPv6, SLAAC en ambas LANs y rutas estáticas IPv6 entre ellos.

**Descarga:** [`ipv6-slaac-static-routing-packet-tracer.pkt`](../../ipv6-slaac-static-routing-packet-tracer/ipv6-slaac-static-routing-packet-tracer.pkt) (8 dispositivos, 7 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 1.8 (Direccionamiento IPv6 y prefijo), 1.9 (Tipos de direcciones IPv6), 3.3 (Enrutamiento estático IPv4 e IPv6).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| R2 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Activa `ipv6 unicast-routing` en los dos routers.
2. Direcciona el enlace entre routers con 2001:db8:12::/64 y configura las direcciones link-local FE80::1 y FE80::2.
3. Asigna a cada LAN su /64 y deja que los PCs tomen dirección por SLAAC.
4. Agrega en cada router una ruta estática IPv6 hacia la otra LAN.
5. Haz ping por IPv6 desde cada PC a todos los demás.

## Comprueba tu trabajo

1. Cada PC: Desktop > IP Configuration > IPv6 Automatic recibe una dirección 2001:db8:1:: o 2001:db8:2::.
2. Haz ping por IPv6 de un lado al otro de los routers. Luego `show ipv6 route` muestra las rutas estáticas.

Guía paso a paso (en inglés): [IPv6 basics: SLAAC and IPv6 static routes en el blog de NetPilot](https://netpilot.io/blog/configure-ipv6-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer IPv6 basics lab: two 1941 routers R1 and R2 joined on 2001:db8:12::/64, each with a 2960 switch and two PCs. R1's LAN 2001:db8:1::/64 and R2's LAN 2001:db8:2::/64 give PCs addresses by SLAAC, ipv6 unicast-routing on, IPv6 static routes between the routers, link-local addresses FE80::1 and FE80::2. Every PC pings every other PC over IPv6. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IPv6%20basics%20lab%3A%20two%201941%20routers%20R1%20and%20R2%20joined%20on%202001%3Adb8%3A12%3A%3A%2F64%2C%20each%20with%20a%202960%20switch%20and%20two%20PCs.%20R1%27s%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20and%20R2%27s%20LAN%202001%3Adb8%3A2%3A%3A%2F64%20give%20PCs%20addresses%20by%20SLAAC%2C%20ipv6%20unicast-routing%20on%2C%20IPv6%20static%20routes%20between%20the%20routers%2C%20link-local%20addresses%20FE80%3A%3A1%20and%20FE80%3A%3A2.%20Every%20PC%20pings%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
