# Práctica de troubleshooting de VLAN con tres fallas plantadas: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../vlan-trunk-gateway-troubleshooting-practice/) · Español · [Português](../../pt/pratica-troubleshooting-vlan-trunk-gateway/)

Un router 2911, dos switches, dos VLAN y seis PC, con tres fallas plantadas a propósito. Nada en el archivo dice dónde están. El prompt de más abajo nombra los tipos de falla, así que sáltalo si quieres empezar a ciegas. PC6 está en el borde derecho: desplázate a la derecha o aleja el zoom para verlo.

**Descarga:** [`vlan-trunk-gateway-troubleshooting-practice.pkt`](../../vlan-trunk-gateway-troubleshooting-practice/vlan-trunk-gateway-troubleshooting-practice.pkt) (9 dispositivos, 8 enlaces). Packet Tracer 9.0 o posterior.

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Make%20me%20a%20Packet%20Tracer%20troubleshooting%20practice%20lab%3A%20one%20router%2C%20two%20switches%2C%20two%20VLANs%20and%20six%20PCs%2C%20with%20exactly%20three%20faults%20planted%20on%20purpose%3A%20a%20PC%20port%20in%20the%20wrong%20VLAN%2C%20a%20VLAN%20missing%20from%20the%20trunk%20between%20the%20switches%2C%20and%20a%20PC%20with%20the%20wrong%20default%20gateway.%20Do%20not%20show%20the%20faults%20in%20the%20file.%20Give%20me%20the%20answer%20key%20here%20in%20the%20chat%2C%20with%20the%20commands%20that%20fix%20each%20one%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=vlan-trunk-gateway-troubleshooting-practice-top).

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-27: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301 v2.0:** 1.6 (Conectividad de clientes cableados e inalámbricos), 2.4 (Conectividad de capa 2 y 3 con show, ping y traceroute).

**CCNA 200-301 v1.1:** 1.10 (Ajustes IP del cliente), 2.1 (VLANs), 2.2 (Troncales y 802.1Q).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| PC5 | PC-PT | PC |
| PC6 | PC-PT | PC |

Todos los dispositivos están configurados, con 3 fallas plantadas. Las respuestas están plegadas al final de esta página.

## Tareas

Abre el archivo y:

1. Lee el plan. La VLAN 10 Sales es 192.168.10.0/24: PC1 .11, PC3 .13 y PC5 .15. La VLAN 20 Engineering es 192.168.20.0/24: PC2 .12, PC4 .14 y PC6 .16. El gateway es .1 en cada una, en R1. PC1 a PC3 están en SW1 y PC4 a PC6 en SW2.
2. Desde cada PC, haz ping a un PC de la otra VLAN y a uno de la suya. Anota qué pings fallan antes de cambiar nada.
3. En SW1 y SW2, ejecuta `show vlan brief` y compara el puerto de cada PC con el plan.
4. En los dos switches, ejecuta `show interfaces trunk` y lee las VLAN permitidas.
5. En cada PC, ejecuta `ipconfig` y compara la dirección y el gateway con el plan.
6. Corrige una falla a la vez y repite los pings después de cada corrección.

## Comprueba tu trabajo

1. Antes de corregir: PC1 hace ping a PC2 (192.168.20.12), aunque el primer intento puede fallar. PC3, PC4, PC5 y PC6 no llegan a la otra VLAN. PC5 sí hace ping a PC1 (192.168.10.11).
2. Después de tus tres correcciones: PC3 hace ping a PC2 (192.168.20.12), PC4 a PC5 (192.168.10.15), PC5 a PC2 y PC6 a PC1 (192.168.10.11). PC1 sigue haciendo ping a PC2.

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Make me a Packet Tracer troubleshooting practice lab: one router, two switches, two VLANs and six PCs, with exactly three faults planted on purpose: a PC port in the wrong VLAN, a VLAN missing from the trunk between the switches, and a PC with the wrong default gateway. Do not show the faults in the file. Give me the answer key here in the chat, with the commands that fix each one.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Make%20me%20a%20Packet%20Tracer%20troubleshooting%20practice%20lab%3A%20one%20router%2C%20two%20switches%2C%20two%20VLANs%20and%20six%20PCs%2C%20with%20exactly%20three%20faults%20planted%20on%20purpose%3A%20a%20PC%20port%20in%20the%20wrong%20VLAN%2C%20a%20VLAN%20missing%20from%20the%20trunk%20between%20the%20switches%2C%20and%20a%20PC%20with%20the%20wrong%20default%20gateway.%20Do%20not%20show%20the%20faults%20in%20the%20file.%20Give%20me%20the%20answer%20key%20here%20in%20the%20chat%2C%20with%20the%20commands%20that%20fix%20each%20one%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=vlan-trunk-gateway-troubleshooting-practice-bottom), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC3 no llega a PC2. El puerto Fa0/3 de SW1 está en la VLAN 20, pero PC3 tiene una dirección de la VLAN 10. **Corrección:** En SW1 Fa0/3, `switchport access vlan 10`.

2. **Síntoma:** PC4 y PC6 no llegan a la VLAN 10. El trunk entre SW1 y SW2 solo permite la VLAN 10. **Corrección:** `switchport trunk allowed vlan add 20` en SW1 G0/2 y en SW2 G0/1.

3. **Síntoma:** PC5 hace ping a PC1 en su propia VLAN, pero a nada en la VLAN 20. Su gateway predeterminado es 192.168.10.254. **Corrección:** En PC5, Desktop > IP Configuration, pon el gateway predeterminado 192.168.10.1.

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

[Todos los laboratorios de Packet Tracer](../README.md)
