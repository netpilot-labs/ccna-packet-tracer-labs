# WAN serial con PPP CHAP, HDLC, OSPF, EIGRP, RIPv2 y eBGP: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../serial-wan-ppp-chap-bgp-multi-protocol/) · Español · [Português](../../pt/wan-serial-ppp-chap-hdlc-ospf-eigrp-rip-bgp/)

Cuatro routers 2911 en una cadena de enlaces seriales (PPP con CHAP, HDLC, PPP) ejecutan OSPF, EIGRP y RIPv2 con redistribución, y eBGP hacia un ISP.

**Descarga:** [`serial-wan-ppp-chap-bgp-multi-protocol.pkt`](../../serial-wan-ppp-chap-bgp-multi-protocol/serial-wan-ppp-chap-bgp-multi-protocol.pkt) (9 dispositivos, 8 enlaces). Packet Tracer 9.0 o posterior.

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20WAN%20lab%20with%20four%202911%20routers%20R1%20to%20R4%20joined%20in%20a%20chain%20by%20serial%20links%20%28add%20the%20HWIC-2T%20modules%29.%20R1-R2%20serial%20uses%20PPP%20with%20CHAP%2C%20R2-R3%20uses%20HDLC%2C%20R3-R4%20uses%20PPP.%20R1%20and%20R2%20run%20OSPF%20with%20R1%20in%20area%201%20and%20R2%20the%20ABR%20to%20area%200%2C%20R3%20runs%20EIGRP%20100%20with%20R2%2C%20and%20R4%20runs%20RIPv2%20with%20R3.%20Redistribute%20so%20every%20LAN%20reaches%20every%20LAN.%20R4%20also%20has%20eBGP%20AS%2065002%20to%20an%20ISP%20router%20in%20AS%2065001%20advertising%20a%20loopback%208.8.8.8%2F32.%20Each%20router%20has%20one%20LAN%20with%20one%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=serial-wan-ppp-chap-bgp-multi-protocol-top).

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301 v2.0:** 3.1 (Tabla de enrutamiento).

**CCNA 200-301 v1.1:** 1.2 (Arquitecturas de topología), 3.1 (Tabla de enrutamiento), 3.2 (Decisiones de reenvío), 3.4 (OSPFv2 de área única).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| R4 | 2911 | Router |
| ISP | 2911 | Router |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Agrega módulos HWIC-2T y conecta de R1 a R4 en cadena con enlaces seriales.
2. Configura PPP con CHAP en R1-R2, HDLC en R2-R3 y PPP en R3-R4.
3. Ejecuta OSPF en R1 (área 1) y R2 (el ABR hacia el área 0), EIGRP 100 entre R2 y R3, y RIPv2 entre R3 y R4.
4. Redistribuye entre los protocolos hasta que cada LAN llegue a todas las demás.
5. En R4, levanta eBGP AS 65002 hacia el ISP en el AS 65001, que anuncia 8.8.8.8/32.
6. Lee `show ip route` en R1 e indica el origen de cada ruta.

## Comprueba tu trabajo

1. En R1: `show interfaces serial0/0/0` muestra encapsulación PPP, up y up.
2. Desde PC1, haz ping a PC4 y a `8.8.8.8`.
3. En R4: `show ip bgp summary` muestra el vecino del ISP establecido.

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer WAN lab with four 2911 routers R1 to R4 joined in a chain by serial links (add the HWIC-2T modules). R1-R2 serial uses PPP with CHAP, R2-R3 uses HDLC, R3-R4 uses PPP. R1 and R2 run OSPF with R1 in area 1 and R2 the ABR to area 0, R3 runs EIGRP 100 with R2, and R4 runs RIPv2 with R3. Redistribute so every LAN reaches every LAN. R4 also has eBGP AS 65002 to an ISP router in AS 65001 advertising a loopback 8.8.8.8/32. Each router has one LAN with one PC. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20WAN%20lab%20with%20four%202911%20routers%20R1%20to%20R4%20joined%20in%20a%20chain%20by%20serial%20links%20%28add%20the%20HWIC-2T%20modules%29.%20R1-R2%20serial%20uses%20PPP%20with%20CHAP%2C%20R2-R3%20uses%20HDLC%2C%20R3-R4%20uses%20PPP.%20R1%20and%20R2%20run%20OSPF%20with%20R1%20in%20area%201%20and%20R2%20the%20ABR%20to%20area%200%2C%20R3%20runs%20EIGRP%20100%20with%20R2%2C%20and%20R4%20runs%20RIPv2%20with%20R3.%20Redistribute%20so%20every%20LAN%20reaches%20every%20LAN.%20R4%20also%20has%20eBGP%20AS%2065002%20to%20an%20ISP%20router%20in%20AS%2065001%20advertising%20a%20loopback%208.8.8.8%2F32.%20Each%20router%20has%20one%20LAN%20with%20one%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=serial-wan-ppp-chap-bgp-multi-protocol-bottom), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

[Todos los laboratorios de Packet Tracer](../README.md)
