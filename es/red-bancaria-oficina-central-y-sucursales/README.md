# Red bancaria: oficina central y tres sucursales: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../bank-network-head-office-branches/) · Español · [Português](../../pt/rede-de-banco-matriz-e-agencias/)

Una oficina central con dos routers de borde hacia dos ISPs, un núcleo con HSRP, VLANs por departamento y de voz, una granja de servidores y Wi-Fi para el personal, más tres sucursales, todo en OSPF área 0.

**Descarga:** [`bank-network-head-office-branches.pkt`](../../bank-network-head-office-branches/bank-network-head-office-branches.pkt) (30 dispositivos, 29 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 1.2 (Arquitecturas de topología de red), 2.1 (VLANs), 3.4 (OSPFv2 de área única), 3.5 (Redundancia de primer salto), 4.3 (DHCP y DNS).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP1 | 2911 | Router |
| ISP2 | 2911 | Router |
| Edge1 | ISR4331 | Router |
| Edge2 | ISR4331 | Router |
| Branch1 | 2911 | Router |
| Branch2 | 2911 | Router |
| Branch3 | 2911 | Router |
| HQ-Acc | 3560-24PS | Switch de capa 3 |
| B1-SW | 3560-24PS | Switch de capa 3 |
| B2-SW | 3560-24PS | Switch de capa 3 |
| B3-SW | 3560-24PS | Switch de capa 3 |
| Core1 | 3650-24PS | Switch de capa 3 |
| Core2 | 3650-24PS | Switch de capa 3 |
| DHCP-SRV | Server-PT | Servidor |
| DNS-SRV | Server-PT | Servidor |
| WEB-SRV | Server-PT | Servidor |
| HQ-Teller-PC | PC-PT | PC |
| HQ-Loan-PC | PC-PT | PC |
| B1-PC1 | PC-PT | PC |
| B1-PC2 | PC-PT | PC |
| B2-PC1 | PC-PT | PC |
| B2-PC2 | PC-PT | PC |
| B3-PC1 | PC-PT | PC |
| B3-PC2 | PC-PT | PC |
| HQ-AP | AccessPoint-PT | Punto de acceso |
| HQ-Laptop | Laptop-PT | Laptop |
| HQ-Phone | 7960 | Teléfono IP |
| B1-Phone | 7960 | Teléfono IP |
| B2-Phone | 7960 | Teléfono IP |
| B3-Phone | 7960 | Teléfono IP |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. En la oficina central, crea VLANs para Management, Tellers, Loans, Servers y Voice, y configura HSRP para cada una en los dos switches de núcleo.
2. Conecta los dos routers de borde a los dos ISPs.
3. Coloca los servidores DHCP, DNS y web en la granja de servidores, el punto de acceso en la red del personal y los teléfonos IP en la VLAN de voz.
4. En cada sucursal, configura el router, el switch, dos PCs y un teléfono IP.
5. Ejecuta OSPF área 0 entre todas las sedes y abre el servidor web de la oficina central por nombre desde cada sucursal.

## Comprueba tu trabajo

1. Desde un PC de cada sucursal, Desktop > Web Browser abre el servidor web de la oficina central por nombre.
2. En un switch de núcleo de la oficina central: `show standby brief`.

Guía paso a paso (en inglés): [Bank network: head office and three branches en el blog de NetPilot](https://netpilot.io/blog/how-to-design-office-network-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer bank network: a head office and three branches. Head office: two ISR 4331 edge routers to two ISPs, two 3650 core switches with HSRP, VLANs for Management, Tellers, Loans, Servers and Voice, a server farm with DHCP, DNS and a web server, a wireless access point for staff and IP phones on the voice VLAN. Each branch: one 2911 router, one 2960 switch, two PCs and an IP phone. OSPF area 0 between all sites. A PC in every branch must reach the head office web server by name. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20bank%20network%3A%20a%20head%20office%20and%20three%20branches.%20Head%20office%3A%20two%20ISR%204331%20edge%20routers%20to%20two%20ISPs%2C%20two%203650%20core%20switches%20with%20HSRP%2C%20VLANs%20for%20Management%2C%20Tellers%2C%20Loans%2C%20Servers%20and%20Voice%2C%20a%20server%20farm%20with%20DHCP%2C%20DNS%20and%20a%20web%20server%2C%20a%20wireless%20access%20point%20for%20staff%20and%20IP%20phones%20on%20the%20voice%20VLAN.%20Each%20branch%3A%20one%202911%20router%2C%20one%202960%20switch%2C%20two%20PCs%20and%20an%20IP%20phone.%20OSPF%20area%200%20between%20all%20sites.%20A%20PC%20in%20every%20branch%20must%20reach%20the%20head%20office%20web%20server%20by%20name.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
