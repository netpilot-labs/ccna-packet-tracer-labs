# Servidores de correo, web y DNS: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../email-web-dns-server-packet-tracer/) · Español · [Português](../../pt/servidor-de-email-web-dns/)

Un servidor DNS, un servidor web y un servidor de correo con dos usuarios en una LAN, con el correo configurado en dos PCs.

**Descarga:** [`email-web-dns-server-packet-tracer.pkt`](../../email-web-dns-server-packet-tracer/email-web-dns-server-packet-tracer.pkt) (8 dispositivos, 7 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 1.1 (Componentes de red), 4.3 (DHCP y DNS).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| DNS1 | Server-PT | Servidor |
| WEB1 | Server-PT | Servidor |
| MAIL1 | Server-PT | Servidor |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Asigna a los servidores DNS, web y de correo las direcciones 192.168.1.2, .3 y .4.
2. Agrega el registro DNS de www.netlab.com y la página web en el servidor web.
3. Agrega el dominio netlab.com y los usuarios user1 y user2 en el servidor de correo.
4. Configura el correo de user1 en PC1 y el de user2 en PC2.
5. Envía correo de user1 a user2 y abre www.netlab.com por nombre en todos los PCs.

## Comprueba tu trabajo

1. Desktop > Web Browser: `www.netlab.com` abre en todos los PCs.
2. En PC1, Desktop > Email: envía un mensaje a user2. En PC2, Receive.

Guía paso a paso (en inglés): [Email, web and DNS servers en el blog de NetPilot](https://netpilot.io/blog/configure-email-web-server-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer lab with email, web and DNS servers: a 2911 router, a 2960 switch, a DNS server (192.168.1.2), a web server (192.168.1.3) with a page at www.netlab.com, and a mail server (192.168.1.4) with domain netlab.com and users user1 / pass1 and user2 / pass2. Three PCs with static addresses. PC1 and PC2 have email set up for user1 and user2. user1 can send mail to user2, and every PC opens www.netlab.com by name. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20lab%20with%20email%2C%20web%20and%20DNS%20servers%3A%20a%202911%20router%2C%20a%202960%20switch%2C%20a%20DNS%20server%20%28192.168.1.2%29%2C%20a%20web%20server%20%28192.168.1.3%29%20with%20a%20page%20at%20www.netlab.com%2C%20and%20a%20mail%20server%20%28192.168.1.4%29%20with%20domain%20netlab.com%20and%20users%20user1%20%2F%20pass1%20and%20user2%20%2F%20pass2.%20Three%20PCs%20with%20static%20addresses.%20PC1%20and%20PC2%20have%20email%20set%20up%20for%20user1%20and%20user2.%20user1%20can%20send%20mail%20to%20user2%2C%20and%20every%20PC%20opens%20www.netlab.com%20by%20name.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
