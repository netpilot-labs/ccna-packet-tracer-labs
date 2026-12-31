# VPN IPsec sitio a sitio entre dos routers, con NAT a internet: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../router-site-to-site-ipsec-vpn-nat-internet/) · Español · [Português](../../pt/vpn-ipsec-site-a-site-roteadores-nat-internet/)

Dos oficinas, cada una detrás de un router 2911, unidas por un router ISP que no tiene ruta a ninguna de las dos. El tráfico entre oficinas va por un túnel IPsec y todo lo demás sale con PAT hacia un servidor web en internet. Lo que hay que estudiar es la lista de acceso de NAT, que deja fuera el tráfico de la VPN.

**Descarga:** [`router-site-to-site-ipsec-vpn-nat-internet.pkt`](../../router-site-to-site-ipsec-vpn-nat-internet/router-site-to-site-ipsec-vpn-nat-internet.pkt) (10 dispositivos, 9 enlaces). Packet Tracer 9.0 o posterior.

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Two%20offices%20with%20a%202911%20router%20each%2C%20joined%20through%20an%20ISP%20router%20that%20knows%20nothing%20about%20the%20office%20networks.%20Build%20a%20site-to-site%20IPsec%20VPN%20between%20the%20two%20routers%2C%20PCs%20in%20each%20office%20still%20reach%20a%20web%20server%20on%20the%20internet%20with%20NAT%2C%20and%20tell%20me%20how%20to%20prove%20the%20traffic%20is%20encrypted.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=router-site-to-site-ipsec-vpn-nat-internet-top).

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-27: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301 v2.0:** 4.3 (NAT y PAT), 4.5 (VPN IPsec).

**CCNA 200-301 v1.1:** 4.1 (NAT), 5.5 (VPN IPsec).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| ISP | 2911 | Router |
| R2 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| Web | Server-PT | Servidor |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Direcciona la oficina A 192.168.1.0/24 (R1 G0/1 .1, PC-A1 .10, PC-A2 .11) y la oficina B 192.168.2.0/24 (R2 G0/1 .1, PC-B1 .10, PC-B2 .11), cada PC con su router como gateway.
2. Direcciona el lado de internet: R1 G0/0 198.51.100.2/30 a ISP G0/0 .1, R2 G0/0 198.51.100.6/30 a ISP G0/1 .5, e ISP G0/2 203.0.113.1/24 al servidor Web .10. R1 y R2 tienen una ruta predeterminada hacia el ISP. El ISP no tiene ruta a las oficinas.
3. En R1 y R2, arma el túnel: `crypto isakmp policy 10` (AES 256, SHA, clave precompartida, grupo 2), la clave para la dirección del otro router, el transform set `esp-aes 256 esp-sha-hmac`, la lista de acceso 101 de la LAN propia a la otra LAN y un crypto map en G0/0.
4. En los dos, la lista de acceso 110 primero deniega la LAN propia hacia la otra LAN y después permite la LAN propia hacia cualquier destino. Úsala en `ip nat inside source list 110 interface GigabitEthernet0/0 overload`.
5. Demuestra el cifrado: en modo Simulation, filtra por ICMP, envía un ping de PC-A1 a PC-B1 y abre el paquete en el ISP. Busca ESP entre 198.51.100.2 y 198.51.100.6.

## Comprueba tu trabajo

1. Desde PC-A1, envía pings seguidos a PC-B1 (192.168.2.10), por ejemplo con Add Simple PDU. Los primeros 8, más o menos, fallan mientras sube el túnel, y después llegan todos. A partir de ahí, PC-B1 hace ping a PC-A1 (192.168.1.10) siempre.
2. En R1, `show crypto ipsec sa`: los contadores de paquetes cifrados y descifrados están por encima de cero.
3. En PC-A1 y en PC-B1, Desktop > Web Browser: `http://203.0.113.10` abre la página del servidor web de internet.

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Two offices with a 2911 router each, joined through an ISP router that knows nothing about the office networks. Build a site-to-site IPsec VPN between the two routers, PCs in each office still reach a web server on the internet with NAT, and tell me how to prove the traffic is encrypted. As a Packet Tracer file.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Two%20offices%20with%20a%202911%20router%20each%2C%20joined%20through%20an%20ISP%20router%20that%20knows%20nothing%20about%20the%20office%20networks.%20Build%20a%20site-to-site%20IPsec%20VPN%20between%20the%20two%20routers%2C%20PCs%20in%20each%20office%20still%20reach%20a%20web%20server%20on%20the%20internet%20with%20NAT%2C%20and%20tell%20me%20how%20to%20prove%20the%20traffic%20is%20encrypted.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=router-site-to-site-ipsec-vpn-nat-internet-bottom), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

[Todos los laboratorios de Packet Tracer](../README.md)
