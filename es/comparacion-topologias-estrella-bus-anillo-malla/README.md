# Topologías en estrella, bus, anillo y malla comparadas: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../star-bus-ring-mesh-topology-comparison/) · Español · [Português](../../pt/comparacao-topologias-estrela-barramento-anel-malha/)

Cuatro redes separadas en un solo archivo, con cuatro PC en cada una y una etiqueta encima de cada red. La estrella es un switch. El bus es una línea de cuatro hubs, porque Packet Tracer no tiene un dispositivo de bus y un hub comparte un solo medio, igual que un bus. El anillo son cuatro switches en un lazo, y la malla son cuatro switches con un cable entre cada par. Ningún router las une, así que pruebas cada una por separado. La malla está en el borde derecho: desplázate a la derecha o aleja el zoom para verla completa.

**Descarga:** [`star-bus-ring-mesh-topology-comparison.pkt`](../../star-bus-ring-mesh-topology-comparison/star-bus-ring-mesh-topology-comparison.pkt) (29 dispositivos, 29 enlaces). Packet Tracer 9.0 o posterior.

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=For%20my%20project%20I%20need%20one%20Packet%20Tracer%20file%20that%20compares%20a%20star%2C%20a%20bus%2C%20a%20ring%20and%20a%20mesh%20network%20side%20by%20side%2C%20four%20PCs%20in%20each%2C%20with%20a%20label%20above%20each%20one%2C%20so%20I%20can%20ping%20inside%20each%20network%20and%20show%20what%20happens%20when%20a%20cable%20is%20cut%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=star-bus-ring-mesh-topology-comparison-top).

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-27: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301 v2.0:** 2.4 (Conectividad de capa 2 y 3 con show, ping y traceroute).

**CCNA 200-301 v1.1:** 1.13 (Conceptos de conmutación).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW-Star | 2960-24TT | Switch |
| Ring-SW1 | 2960-24TT | Switch |
| Ring-SW2 | 2960-24TT | Switch |
| Ring-SW3 | 2960-24TT | Switch |
| Ring-SW4 | 2960-24TT | Switch |
| Mesh-SW1 | 2960-24TT | Switch |
| Mesh-SW2 | 2960-24TT | Switch |
| Mesh-SW3 | 2960-24TT | Switch |
| Mesh-SW4 | 2960-24TT | Switch |
| Star-PC1 | PC-PT | PC |
| Star-PC2 | PC-PT | PC |
| Star-PC3 | PC-PT | PC |
| Star-PC4 | PC-PT | PC |
| Bus-PC1 | PC-PT | PC |
| Bus-PC2 | PC-PT | PC |
| Bus-PC3 | PC-PT | PC |
| Bus-PC4 | PC-PT | PC |
| Ring-PC1 | PC-PT | PC |
| Ring-PC2 | PC-PT | PC |
| Ring-PC3 | PC-PT | PC |
| Ring-PC4 | PC-PT | PC |
| Mesh-PC1 | PC-PT | PC |
| Mesh-PC2 | PC-PT | PC |
| Mesh-PC3 | PC-PT | PC |
| Mesh-PC4 | PC-PT | PC |
| Bus-H1 | Hub-PT | Hub |
| Bus-H2 | Hub-PT | Hub |
| Bus-H3 | Hub-PT | Hub |
| Bus-H4 | Hub-PT | Hub |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Arma la estrella: SW-Star con Star-PC1 a Star-PC4 en F0/1 a F0/4. Los PC van de 192.168.1.1 a 192.168.1.4, máscara 255.255.255.0.
2. Arma el bus: los hubs Bus-H1 a Bus-H4 cableados en línea, un PC en cada uno, de 192.168.2.1 a 192.168.2.4.
3. Arma el anillo: Ring-SW1 a Ring-SW4 cableados en un lazo, un PC en cada uno, de 192.168.3.1 a 192.168.3.4.
4. Arma la malla: Mesh-SW1 a Mesh-SW4 con los seis cables entre ellos, un PC en cada uno, de 192.168.4.1 a 192.168.4.4.
5. En los switches del anillo y de la malla, ejecuta `show spanning-tree` y anota qué puertos están bloqueados (BLK) antes de cortar nada.
6. Antes de cada corte, escribe qué PC esperas perder. Después borra el cable de un PC en la estrella, el cable entre Bus-H2 y Bus-H3 en el bus, y un cable entre switches en el anillo y en la malla, y compara.

## Comprueba tu trabajo

1. En cada una de las cuatro redes, haz ping desde cada PC a los otros tres: todos responden.
2. Borra el cable entre Ring-SW1 y Ring-SW2 y deja que spanning tree se estabilice (unos 30 segundos, o haz clic dos veces en Fast Forward Time). El puerto que estaba bloqueado se abre, Ring-PC1 hace ping a Ring-PC2 (192.168.3.2) y Ring-PC3 a Ring-PC4 (192.168.3.4).
3. Borra el cable entre Mesh-SW1 y Mesh-SW2 y espera igual. Un enlace bloqueado se abre, Mesh-PC1 hace ping a Mesh-PC2 (192.168.4.2) y Mesh-PC3 a Mesh-PC4 (192.168.4.4).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> For my project I need one Packet Tracer file that compares a star, a bus, a ring and a mesh network side by side, four PCs in each, with a label above each one, so I can ping inside each network and show what happens when a cable is cut.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=For%20my%20project%20I%20need%20one%20Packet%20Tracer%20file%20that%20compares%20a%20star%2C%20a%20bus%2C%20a%20ring%20and%20a%20mesh%20network%20side%20by%20side%2C%20four%20PCs%20in%20each%2C%20with%20a%20label%20above%20each%20one%2C%20so%20I%20can%20ping%20inside%20each%20network%20and%20show%20what%20happens%20when%20a%20cable%20is%20cut%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=star-bus-ring-mesh-topology-comparison-bottom), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

[Todos los laboratorios de Packet Tracer](../README.md)
