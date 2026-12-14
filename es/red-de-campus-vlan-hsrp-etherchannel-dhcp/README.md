# Red de campus con VLANs, HSRP, EtherChannel y DHCP: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../campus-vlans-hsrp-etherchannel-dhcp/) · Español · [Português](../../pt/rede-de-campus-vlans-hsrp-etherchannel-dhcp/)

Dos switches de núcleo 3650 comparten la puerta de enlace de cada VLAN con HSRP y llegan a cuatro switches de acceso por EtherChannel LACP, con DHCP para cada VLAN y un servidor DNS y web.

**Descarga:** [`campus-vlans-hsrp-etherchannel-dhcp.pkt`](../../campus-vlans-hsrp-etherchannel-dhcp/campus-vlans-hsrp-etherchannel-dhcp.pkt) (11 dispositivos, 23 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 2.1 (VLANs), 2.2 (Enlaces troncales y 802.1Q), 2.4 (EtherChannel (LACP)), 3.5 (Redundancia de primer salto), 4.3 (DHCP y DNS).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| CORE1 | 3650-24PS | Switch de capa 3 |
| CORE2 | 3650-24PS | Switch de capa 3 |
| ACC1 | 2960-24TT | Switch |
| ACC2 | 2960-24TT | Switch |
| ACC3 | 2960-24TT | Switch |
| ACC4 | 2960-24TT | Switch |
| SRV1 | Server-PT | Servidor |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Crea las VLANs 10 ADMIN, 20 STAFF, 30 STUDENTS, 40 VOICE y 50 SERVERS en todos los switches.
2. Une cada switch de núcleo con cada switch de acceso mediante un enlace troncal EtherChannel LACP, y los dos núcleos con un EtherChannel LACP de dos enlaces.
3. Asigna a ambos núcleos una dirección en cada VLAN y un grupo HSRP con la puerta de enlace virtual .1, con CORE1 como activo.
4. Configura CORE1 como servidor DHCP para las VLANs 10 a 40.
5. Coloca el servidor en la VLAN 50 con la dirección 10.10.50.10, con DNS y la página web de www.campus.lab.
6. Configura todos los PCs en DHCP y abre www.campus.lab desde uno de ellos.

## Comprueba tu trabajo

1. Un PC en cualquier switch de acceso: Desktop > IP Configuration > DHCP recibe una dirección 10.10.x.x.
2. Desktop > Web Browser: `www.campus.lab` abre la página.
3. En CORE1: `show standby brief` y `show etherchannel summary`.

Guía paso a paso (en inglés): [Campus network with VLANs, HSRP, EtherChannel and DHCP en el blog de NetPilot](https://netpilot.io/blog/how-to-design-campus-university-network-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer campus lab: two 3650 core switches CORE1 and CORE2 with HSRP for every VLAN (CORE1 active), each core joined to four 2960 access switches ACC1 to ACC4 with LACP EtherChannel, and a two-link LACP EtherChannel between the cores. Five named VLANs: 10 ADMIN, 20 STAFF, 30 STUDENTS, 40 VOICE, 50 SERVERS, subnets 10.10.<vlan>.0/24, HSRP virtual gateway .1. CORE1 is the DHCP server for VLANs 10 to 40. A server in VLAN 50 (10.10.50.10) runs DNS and a web page for www.campus.lab. One PC per access switch on DHCP. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20campus%20lab%3A%20two%203650%20core%20switches%20CORE1%20and%20CORE2%20with%20HSRP%20for%20every%20VLAN%20%28CORE1%20active%29%2C%20each%20core%20joined%20to%20four%202960%20access%20switches%20ACC1%20to%20ACC4%20with%20LACP%20EtherChannel%2C%20and%20a%20two-link%20LACP%20EtherChannel%20between%20the%20cores.%20Five%20named%20VLANs%3A%2010%20ADMIN%2C%2020%20STAFF%2C%2030%20STUDENTS%2C%2040%20VOICE%2C%2050%20SERVERS%2C%20subnets%2010.10.%3Cvlan%3E.0%2F24%2C%20HSRP%20virtual%20gateway%20.1.%20CORE1%20is%20the%20DHCP%20server%20for%20VLANs%2010%20to%2040.%20A%20server%20in%20VLAN%2050%20%2810.10.50.10%29%20runs%20DNS%20and%20a%20web%20page%20for%20www.campus.lab.%20One%20PC%20per%20access%20switch%20on%20DHCP.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
