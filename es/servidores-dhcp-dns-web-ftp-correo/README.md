# Laboratorio de servicios de servidor: DHCP, DNS, web, FTP y correo: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../server-dhcp-dns-web-ftp-email/) · Español · [Português](../../pt/servidor-dhcp-dns-web-ftp-email/)

Tres redes pequeñas unidas por un router 2911 comparten un servidor para DHCP (a través de un relay), DNS, una página web, FTP con una cuenta de usuario y correo con dos buzones.

**Descarga:** [`server-dhcp-dns-web-ftp-email.pkt`](../../server-dhcp-dns-web-ftp-email/server-dhcp-dns-web-ftp-email.pkt) (11 dispositivos, 10 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 4.3 (DHCP y DNS), 4.6 (Cliente DHCP y relay), 4.9 (TFTP y FTP).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| SW-C | 2960-24TT | Switch |
| Server1 | Server-PT | Servidor |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |
| PC-C1 | PC-PT | PC |
| PC-C2 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Asigna a cada red del hostal su subred (192.168.10, 20 y 30.0/24) en su propia interfaz del router.
2. En el servidor 192.168.100.10, agrega un pool DHCP por red y configura `ip helper-address` en el router.
3. Agrega el registro DNS y la página web de www.hostel.lab.
4. Agrega el usuario FTP student y los usuarios de correo alice y bob en el dominio hostel.lab.
5. Configura el correo de alice en PC-A1 y el de bob en PC-B1, y envía un mensaje entre ellos.

## Comprueba tu trabajo

1. Un PC en cada red recibe dirección por DHCP.
2. Desktop > Web Browser: `www.hostel.lab` muestra el texto de bienvenida.
3. Command Prompt: `ftp 192.168.100.10`, inicia sesión como student.
4. Desktop > Email en PC-A1: envía un mensaje a bob. En PC-B1, Receive.

Guía paso a paso (en inglés): [Server services lab: DHCP, DNS, web, FTP and email en el blog de NetPilot](https://netpilot.io/blog/configure-email-web-server-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer lab of three small hostel networks (Hostel A, B, C) joined by a 2911 router, each with its own 2960 switch, two PCs and its own subnet 192.168.10/20/30.0/24. One server at 192.168.100.10 runs DHCP for all three hostels (the router relays), DNS, a web page at www.hostel.lab that says 'Welcome to the hostel network', FTP with user student / student123, and email on the domain hostel.lab with two mail users, alice and bob (passwords alice123 and bob123). Set up email for alice on PC-A1 and for bob on PC-B1. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20lab%20of%20three%20small%20hostel%20networks%20%28Hostel%20A%2C%20B%2C%20C%29%20joined%20by%20a%202911%20router%2C%20each%20with%20its%20own%202960%20switch%2C%20two%20PCs%20and%20its%20own%20subnet%20192.168.10%2F20%2F30.0%2F24.%20One%20server%20at%20192.168.100.10%20runs%20DHCP%20for%20all%20three%20hostels%20%28the%20router%20relays%29%2C%20DNS%2C%20a%20web%20page%20at%20www.hostel.lab%20that%20says%20%27Welcome%20to%20the%20hostel%20network%27%2C%20FTP%20with%20user%20student%20%2F%20student123%2C%20and%20email%20on%20the%20domain%20hostel.lab%20with%20two%20mail%20users%2C%20alice%20and%20bob%20%28passwords%20alice123%20and%20bob123%29.%20Set%20up%20email%20for%20alice%20on%20PC-A1%20and%20for%20bob%20on%20PC-B1.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
