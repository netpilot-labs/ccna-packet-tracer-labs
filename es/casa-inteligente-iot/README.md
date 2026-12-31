# Casa inteligente IoT con home gateway y servidor IoT: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../iot-smart-home-packet-tracer/) · Español · [Português](../../pt/casa-inteligente-iot-home-gateway/)

Un home gateway, un servidor IoT, una puerta, una lámpara, un detector de movimiento y una cámara web inteligentes registrados en él, y un smartphone que los controla.

**Descarga:** [`iot-smart-home-packet-tracer.pkt`](../../iot-smart-home-packet-tracer/iot-smart-home-packet-tracer.pkt) (7 dispositivos, 1 enlace). Packet Tracer 9.0 o posterior.

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IoT%20smart%20home%3A%20a%20home%20gateway%20%28DLC100%29%20with%20SSID%20HOME%2C%20a%20server%20running%20the%20IoT%20service%20with%20user%20admin%20%2F%20admin123%2C%20and%20a%20smart%20door%2C%20smart%20lamp%20%28light%29%2C%20motion%20detector%20and%20webcam%20all%20registered%20to%20the%20IoT%20server%2C%20plus%20a%20smartphone%20on%20the%20same%20wireless%20that%20logs%20in%20and%20controls%20them.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=iot-smart-home-packet-tracer-top).

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301 v2.0:** 1.5 (Principios inalámbricos).

**CCNA 200-301 v1.1:** 1.1 (Componentes de red), 1.2 (Arquitecturas de topología), 1.11 (Principios inalámbricos).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| IoTServer | Server-PT | Servidor |
| Phone1 | SMARTPHONE-PT | Smartphone |
| HG1 | DLC100 | Home gateway |
| Door1 | Door | MCUComponent |
| Lamp1 | Light | MCUComponent |
| Motion1 | Motion Detector | MCUComponent |
| Cam1 | Webcam | MCUComponent |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Configura el SSID del home gateway como HOME.
2. Activa el servicio IoT en el servidor con el usuario admin / admin123.
3. Conecta la puerta, la lámpara, el detector de movimiento y la cámara web a HOME y registra cada uno en el servidor IoT.
4. Conecta el smartphone a HOME, inicia sesión en el servidor IoT y enciende y apaga la lámpara.

## Comprueba tu trabajo

1. Espera unos 2 minutos a que los dispositivos se registren en el servidor IoT.
2. En el smartphone, Desktop > IoT Monitor: pon la dirección del servidor 192.168.25.10 (no la del home gateway, 192.168.25.1) e inicia sesión como admin / admin123. Aparecen Door1, Lamp1, Motion1 y Cam1.
3. Enciende y apaga la lámpara desde el teléfono.

Guía paso a paso (en inglés): [IoT smart home with a home gateway and IoT server en el blog de NetPilot](https://netpilot.io/blog/build-smart-home-iot-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer IoT smart home: a home gateway (DLC100) with SSID HOME, a server running the IoT service with user admin / admin123, and a smart door, smart lamp (light), motion detector and webcam all registered to the IoT server, plus a smartphone on the same wireless that logs in and controls them. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IoT%20smart%20home%3A%20a%20home%20gateway%20%28DLC100%29%20with%20SSID%20HOME%2C%20a%20server%20running%20the%20IoT%20service%20with%20user%20admin%20%2F%20admin123%2C%20and%20a%20smart%20door%2C%20smart%20lamp%20%28light%29%2C%20motion%20detector%20and%20webcam%20all%20registered%20to%20the%20IoT%20server%2C%20plus%20a%20smartphone%20on%20the%20same%20wireless%20that%20logs%20in%20and%20controls%20them.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=iot-smart-home-packet-tracer-bottom), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

[Todos los laboratorios de Packet Tracer](../README.md)
