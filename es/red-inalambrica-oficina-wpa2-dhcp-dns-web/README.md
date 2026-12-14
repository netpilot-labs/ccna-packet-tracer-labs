# Red inalámbrica de oficina pequeña con WPA2, DHCP, DNS y servidor web: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../small-office-wireless-wpa2-dhcp-dns-web/) · Español · [Português](../../pt/rede-sem-fio-escritorio-wpa2-dhcp-dns-web/)

Un router 1941, un switch 2960, un punto de acceso con WPA2-PSK, un servidor de DHCP, DNS y página web, tres laptops inalámbricas, un smartphone y dos PCs cableados.

**Descarga:** [`small-office-wireless-wpa2-dhcp-dns-web.pkt`](../../small-office-wireless-wpa2-dhcp-dns-web/small-office-wireless-wpa2-dhcp-dns-web.pkt) (10 dispositivos, 5 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 1.2 (Arquitecturas de topología de red), 1.11 (Principios de redes inalámbricas), 4.3 (DHCP y DNS), 5.9 (Protocolos de seguridad inalámbrica), 5.10 (WLAN con WPA2 PSK).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Servidor |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Punto de acceso |
| LAP1 | Laptop-PT | Laptop |
| LAP2 | Laptop-PT | Laptop |
| LAP3 | Laptop-PT | Laptop |
| PHONE1 | SMARTPHONE-PT | Smartphone |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Direcciona la LAN 192.168.1.0/24: router .1, servidor .10.
2. En el servidor, activa DHCP, DNS y la página web de www.office.lab.
3. En el punto de acceso, configura el SSID OFFICE con WPA2-PSK y la clave Office2026.
4. Instala tarjetas inalámbricas en las laptops y el smartphone y conéctalos a OFFICE.
5. Abre www.office.lab desde un cliente inalámbrico.

## Comprueba tu trabajo

1. Cada laptop y el teléfono muestran un enlace inalámbrico con AP1 y una dirección 192.168.1.x recibida del servidor.
2. En una laptop, Desktop > Web Browser: `www.office.lab` abre la página.

Guía paso a paso (en inglés): [Small office wireless network with WPA2, DHCP, DNS and a web server en el blog de NetPilot](https://netpilot.io/blog/configure-wireless-cisco-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer small office network: a 1941 router, a 2960 switch, a server that runs DHCP, DNS and a web page at www.office.lab, an AccessPoint-PT with SSID OFFICE and WPA2-PSK key Office2026, three wireless laptops and one smartphone on that SSID, and two wired PCs. LAN 192.168.1.0/24, router .1, server .10. Every wireless client gets an address from the server and opens www.office.lab. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20small%20office%20network%3A%20a%201941%20router%2C%20a%202960%20switch%2C%20a%20server%20that%20runs%20DHCP%2C%20DNS%20and%20a%20web%20page%20at%20www.office.lab%2C%20an%20AccessPoint-PT%20with%20SSID%20OFFICE%20and%20WPA2-PSK%20key%20Office2026%2C%20three%20wireless%20laptops%20and%20one%20smartphone%20on%20that%20SSID%2C%20and%20two%20wired%20PCs.%20LAN%20192.168.1.0%2F24%2C%20router%20.1%2C%20server%20.10.%20Every%20wireless%20client%20gets%20an%20address%20from%20the%20server%20and%20opens%20www.office.lab.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
