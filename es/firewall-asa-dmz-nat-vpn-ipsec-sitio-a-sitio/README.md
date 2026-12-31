# Firewalls ASA 5506-X con DMZ, NAT y VPN de sitio a sitio: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../asa-firewall-dmz-site-to-site-vpn/) · Español · [Português](../../pt/firewall-asa-dmz-nat-vpn-ipsec-site-to-site/)

Dos sedes, cada una detrás de un ASA 5506-X: PAT hacia internet, un servidor web en la DMZ publicado con NAT estático y una VPN IPsec entre las LAN internas. El ASA de Packet Tracer no puede enviar un mismo host a internet y también por la VPN, así que en cada LAN interna la mitad baja (PC-A1, PC-B1) usa internet y la mitad alta (PC-A2, PC-B2) usa la VPN.

**Descarga:** [`asa-firewall-dmz-site-to-site-vpn.pkt`](../../asa-firewall-dmz-site-to-site-vpn/asa-firewall-dmz-site-to-site-vpn.pkt) (13 dispositivos, 12 enlaces). Packet Tracer 9.0 o posterior.

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Two%20sites%2C%20each%20behind%20an%20ASA%205506-X%2C%20a%20DMZ%20web%20server%20at%20one%2C%20NAT%20to%20an%20ISP%2C%20and%20a%20site-to-site%20IPsec%20VPN%20between%20the%20inside%20LANs.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-firewall-dmz-site-to-site-vpn-top).

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-16: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301 v2.0:** 4.3 (NAT y PAT), 4.5 (VPN IPsec), 4.6 (Listas de control de acceso IPv4).

**CCNA 200-301 v1.1:** 4.1 (NAT), 5.5 (VPN IPsec), 5.6 (Listas de control de acceso).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP | 2911 | Router |
| ASA-A | 5506-X | Firewall |
| ASA-B | 5506-X | Firewall |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| ISP-SW | 2960-24TT | Switch |
| WEB-DMZ | Server-PT | Servidor |
| Inet-Server | Server-PT | Servidor |
| Inet-PC | PC-PT | PC |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. En ASA-A, nombra y direcciona outside (G1/1, security 0), inside (G1/2, security 100) y dmz (G1/3, security 50). En ASA-B, outside e inside.
2. Dale a cada ASA una ruta por defecto hacia el router ISP.
3. Agrega PAT dinámico hacia la interfaz outside para 10.1.0.0/25 en ASA-A y 10.2.0.0/25 en ASA-B.
4. Publica el servidor web de la DMZ 172.16.1.10 como 203.0.113.10 con NAT estático, y permite el tráfico web hacia él en la lista de acceso de outside.
5. En los dos ASA, crea la VPN de 10.1.0.128/25 a 10.2.0.128/25: una política IKEv1, un transform set, un tunnel group con la clave compartida y un crypto map en outside.
6. Levanta el túnel desde PC-B2 y revísalo con `show crypto isakmp sa`.

## Comprueba tu trabajo

1. Inicia la VPN desde la sede B, antes de que PC-A2 envíe nada: en PC-B2, `ping -n 30 10.1.0.130`. Más o menos los primeros 11 pings agotan el tiempo mientras sube el túnel, y después todos responden. Si PC-A2 hace ping primero, el túnel no sube en Packet Tracer.
2. Luego, desde PC-A2, `ping -n 10 10.2.0.130`: responden los 10.
3. En ASA-A, `show crypto isakmp sa`: una SA activa con el peer 198.51.100.2, en estado QM_IDLE.
4. Desde PC-A1 y PC-B1, haz ping a 192.0.2.10 (el primero o los dos primeros pueden agotar el tiempo) y abre `http://192.0.2.10`.
5. Desde PC-A1, abre `http://172.16.1.10`: carga la página de la DMZ.
6. Desde Inet-PC, abre `http://203.0.113.10`: carga la misma página de la DMZ. Un ping de Inet-PC a 10.1.0.10 no recibe respuesta de ese PC.

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Two sites, each behind an ASA 5506-X, a DMZ web server at one, NAT to an ISP, and a site-to-site IPsec VPN between the inside LANs. As a Packet Tracer file.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Two%20sites%2C%20each%20behind%20an%20ASA%205506-X%2C%20a%20DMZ%20web%20server%20at%20one%2C%20NAT%20to%20an%20ISP%2C%20and%20a%20site-to-site%20IPsec%20VPN%20between%20the%20inside%20LANs.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-firewall-dmz-site-to-site-vpn-bottom), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

[Todos los laboratorios de Packet Tracer](../README.md)
