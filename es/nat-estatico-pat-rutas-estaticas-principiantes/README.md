# Laboratorios para principiantes: NAT estático, PAT con ACL y rutas estáticas: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../static-nat-pat-static-routing-beginner/) · Español · [Português](../../pt/nat-estatico-pat-rota-estatica-iniciante/)

Tres laboratorios pequeños en un solo archivo, cada uno con todos sus comandos en la running config, así `show running-config` muestra cómo se hace.

**Descarga:** [`static-nat-pat-static-routing-beginner.pkt`](../../static-nat-pat-static-routing-beginner/static-nat-pat-static-routing-beginner.pkt) (12 dispositivos, 9 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 3.3 (Enrutamiento estático IPv4 e IPv6), 4.1 (NAT), 5.6 (Listas de control de acceso (ACL)).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| R2 | 1941 | Router |
| R3 | 1941 | Router |
| R4 | 1941 | Router |
| SW2 | 2960-24TT | Switch |
| WebSrv | Server-PT | Servidor |
| OutSrv2 | Server-PT | Servidor |
| OutPC1 | PC-PT | PC |
| PC2A | PC-PT | PC |
| PC2B | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. NAT estático: traduce el servidor web 192.168.1.10 a 203.0.113.10 y marca las interfaces inside y outside.
2. PAT: escribe una ACL extendida para 192.168.2.0/24 y úsala con `overload` en la interfaz outside.
3. Rutas estáticas: agrega en cada router una ruta hacia la LAN del otro router.
4. Encuentra cada parte en `show running-config` y ejecuta su verificación.

## Comprueba tu trabajo

1. NAT estático: `show ip nat translations` en su router muestra 192.168.1.10 traducida a 203.0.113.10.
2. PAT: haz ping hacia afuera desde un PC 192.168.2.x y luego ejecuta `show ip nat translations`.
3. Rutas estáticas: los dos PCs se hacen ping entre sí. Luego `show ip route` muestra las rutas `S`.

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> I am a beginner. Build one Cisco Packet Tracer file with three small labs side by side: (1) static NAT: a 1941 router maps a web server 192.168.1.10 to 203.0.113.10. (2) PAT: a 1941 router with an extended ACL lets 192.168.2.0/24 out on its outside address. (3) static routing between two 1941 routers, each with one PC. Keep every command in the running config so I can see them with show running-config, and tell me how to check each one. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=I%20am%20a%20beginner.%20Build%20one%20Cisco%20Packet%20Tracer%20file%20with%20three%20small%20labs%20side%20by%20side%3A%20%281%29%20static%20NAT%3A%20a%201941%20router%20maps%20a%20web%20server%20192.168.1.10%20to%20203.0.113.10.%20%282%29%20PAT%3A%20a%201941%20router%20with%20an%20extended%20ACL%20lets%20192.168.2.0%2F24%20out%20on%20its%20outside%20address.%20%283%29%20static%20routing%20between%20two%201941%20routers%2C%20each%20with%20one%20PC.%20Keep%20every%20command%20in%20the%20running%20config%20so%20I%20can%20see%20them%20with%20show%20running-config%2C%20and%20tell%20me%20how%20to%20check%20each%20one.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
