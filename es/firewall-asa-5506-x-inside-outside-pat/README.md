# Firewall ASA 5506-X: inside, outside, PAT e inspección: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../asa-5506-firewall-inside-outside-nat/) · Español · [Português](../../pt/firewall-asa-5506-inside-outside-pat/)

Un ASA 5506-X entrega DHCP y PAT hacia outside a los PCs de inside, inspecciona ICMP y HTTP para que vuelvan las respuestas, y no deja entrar nada desde outside.

**Descarga:** [`asa-5506-firewall-inside-outside-nat.pkt`](../../asa-5506-firewall-inside-outside-nat/asa-5506-firewall-inside-outside-nat.pkt) (6 dispositivos, 5 enlaces). Packet Tracer 9.0 o posterior.

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20ASA%20firewall%20lab%3A%20an%20ASA%205506-X%20with%20inside%20%28G1%2F2%2C%20192.168.1.1%2F24%2C%20security%20100%29%20and%20outside%20%28G1%2F1%2C%20209.165.200.226%2F29%2C%20security%200%29%2C%20a%202960%20switch%20with%20two%20inside%20PCs%20on%20DHCP%20from%20the%20ASA%2C%20an%20outside%20router%20R1%20%28209.165.200.225%29%20with%20a%20web%20server%20behind%20it%20at%2010.10.10.10.%20Dynamic%20PAT%20for%20inside%20to%20outside%2C%20an%20inspection%20policy%20so%20ICMP%20and%20HTTP%20replies%20come%20back%2C%20and%20a%20default%20route%20to%20R1.%20Inside%20PCs%20ping%20and%20open%20the%20web%20server.%20The%20outside%20cannot%20start%20a%20connection%20in.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-5506-firewall-inside-outside-nat-top).

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301 v2.0:** 4.3 (NAT y PAT).

**CCNA 200-301 v1.1:** 1.1 (Componentes de red), 4.1 (NAT), 4.3 (DHCP y DNS).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| ASA1 | 5506-X | Firewall |
| SW1 | 2960-24TT | Switch |
| WEB | Server-PT | Servidor |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Nombra y direcciona las interfaces inside (G1/2, security 100) y outside (G1/1, security 0) del ASA.
2. Ejecuta un servidor DHCP en inside para los dos PCs.
3. Agrega una ruta por defecto hacia R1 en 209.165.200.225.
4. Agrega PAT dinámico de inside a outside.
5. Agrega la política de inspección para ICMP y HTTP, y luego comprueba que outside no puede iniciar una conexión hacia adentro.

## Comprueba tu trabajo

1. Un PC de inside recibe una dirección 192.168.1.x por DHCP.
2. Desde él, haz ping a 10.10.10.10 y abre `http://10.10.10.10`.
3. En el ASA: `show xlate`.

Guía paso a paso (en inglés): [ASA 5506-X firewall: inside, outside, PAT and inspection en el blog de NetPilot](https://netpilot.io/blog/configure-asa-firewall-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer ASA firewall lab: an ASA 5506-X with inside (G1/2, 192.168.1.1/24, security 100) and outside (G1/1, 209.165.200.226/29, security 0), a 2960 switch with two inside PCs on DHCP from the ASA, an outside router R1 (209.165.200.225) with a web server behind it at 10.10.10.10. Dynamic PAT for inside to outside, an inspection policy so ICMP and HTTP replies come back, and a default route to R1. Inside PCs ping and open the web server. The outside cannot start a connection in. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20ASA%20firewall%20lab%3A%20an%20ASA%205506-X%20with%20inside%20%28G1%2F2%2C%20192.168.1.1%2F24%2C%20security%20100%29%20and%20outside%20%28G1%2F1%2C%20209.165.200.226%2F29%2C%20security%200%29%2C%20a%202960%20switch%20with%20two%20inside%20PCs%20on%20DHCP%20from%20the%20ASA%2C%20an%20outside%20router%20R1%20%28209.165.200.225%29%20with%20a%20web%20server%20behind%20it%20at%2010.10.10.10.%20Dynamic%20PAT%20for%20inside%20to%20outside%2C%20an%20inspection%20policy%20so%20ICMP%20and%20HTTP%20replies%20come%20back%2C%20and%20a%20default%20route%20to%20R1.%20Inside%20PCs%20ping%20and%20open%20the%20web%20server.%20The%20outside%20cannot%20start%20a%20connection%20in.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-5506-firewall-inside-outside-nat-bottom), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

[Todos los laboratorios de Packet Tracer](../README.md)
