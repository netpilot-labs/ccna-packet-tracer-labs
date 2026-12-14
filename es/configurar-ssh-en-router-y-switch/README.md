# SSH en un router y un switch: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../ssh-router-switch-configuration/) · Español · [Português](../../pt/configurar-ssh-roteador-e-switch/)

Un router 1941 y un switch 2960 con solo SSH versión 2, un usuario local admin, un enable secret y una VLAN de administración, accesibles desde un PC de administración.

**Descarga:** [`ssh-router-switch-configuration.pkt`](../../ssh-router-switch-configuration/ssh-router-switch-configuration.pkt) (3 dispositivos, 2 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 2.8 (Acceso de administración a dispositivos), 4.8 (Acceso remoto por SSH), 5.3 (Contraseñas locales).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| S1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Coloca R1 (.1), S1 (.2) y el PC de administración (.10) en la VLAN de administración 99, 192.168.99.0/24.
2. En los dos dispositivos, configura el hostname, el dominio netlab.local y genera llaves RSA de 1024 bits.
3. Activa `ip ssh version 2`, agrega el usuario local admin y el enable secret.
4. Permite solo SSH en las líneas VTY con `login local` y un tiempo de espera de 5 minutos.
5. Inicia sesión por SSH en los dos dispositivos desde el PC.

## Comprueba tu trabajo

1. En el PC, Command Prompt: `ssh -l admin 192.168.99.1` y `ssh -l admin 192.168.99.2` inician sesión los dos.
2. En R1: `show ip ssh` muestra la versión 2.0.

Guía paso a paso (en inglés): [SSH on a router and a switch en el blog de NetPilot](https://netpilot.io/blog/configure-ssh-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Build a Cisco Packet Tracer SSH lab: a 1941 router R1 and a 2960 switch S1 with a management VLAN 99 (192.168.99.0/24, R1 .1, S1 .2) and an admin PC .10. On both devices: hostname, domain netlab.local, RSA keys 1024 bits generated, ip ssh version 2, local user admin secret Admin123, enable secret Enable123, VTY lines SSH only with login local, and a timeout of 5 minutes. The PC logs in to both by SSH. Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20SSH%20lab%3A%20a%201941%20router%20R1%20and%20a%202960%20switch%20S1%20with%20a%20management%20VLAN%2099%20%28192.168.99.0%2F24%2C%20R1%20.1%2C%20S1%20.2%29%20and%20an%20admin%20PC%20.10.%20On%20both%20devices%3A%20hostname%2C%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%20generated%2C%20ip%20ssh%20version%202%2C%20local%20user%20admin%20secret%20Admin123%2C%20enable%20secret%20Enable123%2C%20VTY%20lines%20SSH%20only%20with%20login%20local%2C%20and%20a%20timeout%20of%205%20minutes.%20The%20PC%20logs%20in%20to%20both%20by%20SSH.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
