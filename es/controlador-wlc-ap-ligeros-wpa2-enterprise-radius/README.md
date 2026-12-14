# Controlador de LAN inalámbrica (WLC) con APs ligeros y WPA2-Enterprise: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../wireless-lan-controller-lightweight-ap-radius/) · Español · [Português](../../pt/controladora-wlc-ap-lightweight-radius-wpa2-enterprise/)

Un WLC-2504 administra dos puntos de acceso ligeros con una WLAN de personal en WPA2-Enterprise contra un servidor RADIUS y una WLAN de invitados en WPA2-PSK.

**Descarga:** [`wireless-lan-controller-lightweight-ap-radius.pkt`](../../wireless-lan-controller-lightweight-ap-radius/wireless-lan-controller-lightweight-ap-radius.pkt) (9 dispositivos, 6 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 2.6 (Arquitecturas inalámbricas y modos de AP), 2.7 (Conexiones de componentes de WLAN), 2.9 (Configuración de LAN inalámbrica por GUI), 5.8 (AAA), 5.9 (Protocolos de seguridad inalámbrica), 5.10 (WLAN con WPA2 PSK).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| SW1 | 3650-24PS | Switch de capa 3 |
| PoE1 | 3560-24PS | Switch de capa 3 |
| RADIUS | Server-PT | Servidor |
| LAP1 | LAP-PT | Punto de acceso ligero |
| LAP2 | LAP-PT | Punto de acceso ligero |
| WLC1 | WLC-2504 | Controlador de LAN inalámbrica |
| Laptop-Guest | Laptop-PT | Laptop |
| Laptop-Staff | Laptop-PT | Laptop |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. En el 3650, crea la VLAN 10 management, la VLAN 20 STAFF y la VLAN 30 GUEST, y enruta entre ellas.
2. Asigna al WLC la dirección 10.0.10.5 y deja que los dos APs ligeros obtengan dirección por DHCP y se unan a él.
3. Apunta el WLC al servidor RADIUS 10.0.10.20 con la clave Radius123, y agrega el usuario staff1 en el servidor.
4. Crea la WLAN STAFF con WPA2-Enterprise y la WLAN GUEST con WPA2-PSK Guest2026.
5. Conecta una laptop a cada WLAN y haz ping a su puerta de enlace.

## Comprueba tu trabajo

1. Los dos puntos de acceso LAP-PT se unen al controlador (sus luces de enlace se ponen verdes).
2. Laptop-Staff se conecta a STAFF con el usuario RADIUS y hace ping a su puerta de enlace. Laptop-Guest se conecta a GUEST y hace ping a su puerta de enlace.

Guía paso a paso (en inglés): [Wireless LAN controller with lightweight APs and WPA2-Enterprise en el blog de NetPilot](https://netpilot.io/blog/configure-wireless-cisco-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer controller-based wireless lab: a WLC-2504, two LAP-PT lightweight access points, a 3650 layer-3 switch and a 1941 router. VLAN 10 management (10.0.10.0/24, the WLC at .5 and the APs by DHCP), VLAN 20 STAFF and VLAN 30 GUEST. WLAN STAFF uses WPA2-Enterprise against a RADIUS server (10.0.10.20, key Radius123, user staff1 / Staff123). WLAN GUEST uses WPA2-PSK Guest2026. One laptop joins each WLAN and pings its gateway. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20controller-based%20wireless%20lab%3A%20a%20WLC-2504%2C%20two%20LAP-PT%20lightweight%20access%20points%2C%20a%203650%20layer-3%20switch%20and%20a%201941%20router.%20VLAN%2010%20management%20%2810.0.10.0%2F24%2C%20the%20WLC%20at%20.5%20and%20the%20APs%20by%20DHCP%29%2C%20VLAN%2020%20STAFF%20and%20VLAN%2030%20GUEST.%20WLAN%20STAFF%20uses%20WPA2-Enterprise%20against%20a%20RADIUS%20server%20%2810.0.10.20%2C%20key%20Radius123%2C%20user%20staff1%20%2F%20Staff123%29.%20WLAN%20GUEST%20uses%20WPA2-PSK%20Guest2026.%20One%20laptop%20joins%20each%20WLAN%20and%20pings%20its%20gateway.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
