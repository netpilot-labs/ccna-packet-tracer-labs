# 10. VLANs: puertos de acceso para datos y voz: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/) · Español · [Português](../../pt/10-vlans-portas-de-acesso-dados-e-voz/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, PC-S1, PC-S2, PC-E1, PC-E2](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/topology.png)

Un switch 2960 separa cuatro PCs en dos VLANs, con una VLAN de voz en cada puerto de PC lista para un teléfono IP.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐ · **Tiempo:** unos 25 minutos

**CCNA 200-301 v2.0:** 2.2.a (Puertos para PC e impresoras), 2.2.c (Puertos para teléfonos IP).

**v1.1, último día de examen 2 de febrero de 2027:** 2.1 (VLANs).

## Qué aprendes

- Crear VLANs con nombre y poner puertos de acceso en ellas
- Añadir una VLAN de voz a un puerto de acceso junto a su VLAN de datos
- Leer `show vlan brief` y `show interfaces switchport` para encontrar un puerto en el lugar equivocado

## Descarga

| Archivo | Qué es |
|---|---|
| [`vlans-access-ports-data-voice-start.pkt`](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/vlans-access-ports-data-voice-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`vlans-access-ports-data-voice-solution.pkt`](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/vlans-access-ports-data-voice-solution.pkt) | El laboratorio terminado |
| [`vlans-access-ports-data-voice-broken.pkt`](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/vlans-access-ports-data-voice-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLAN%20lab%20with%20access%20ports%20for%20data%20and%20voice.%20One%202960%20switch%20SW1%20and%20four%20PCs.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2050%20VOICE.%20PC-S1%20and%20PC-S2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20192.168.10.11%20and%20.12%2C%20PC-E1%20and%20PC-E2%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20192.168.20.11%20and%20.12.%20F0%2F1%20to%20F0%2F4%20are%20static%20access%20ports%20with%20switchport%20voice%20vlan%2050.%20Every%20unused%20port%20from%20F0%2F5%20to%20F0%2F24%20and%20G0%2F1%20to%20G0%2F2%20is%20shut%20down.%20PCs%20in%20the%20same%20VLAN%20ping%20each%20other%2C%20and%20PCs%20in%20different%20VLANs%20cannot.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=10-vlans-access-ports-data-voice-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| PC-S1 | PC-PT | PC |
| PC-S2 | PC-PT | PC |
| PC-E1 | PC-PT | PC |
| PC-E2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En SW1, crea la VLAN 10 SALES, la VLAN 20 ENG y la VLAN 50 VOICE.
2. Haz de F0/1 a F0/4 puertos de acceso estáticos: F0/1 y F0/2 en la VLAN 10, F0/3 y F0/4 en la VLAN 20.
3. Añade `switchport voice vlan 50` de F0/1 a F0/4.
4. Apaga todos los puertos sin uso: de F0/5 a F0/24, G0/1 y G0/2.
5. Da a PC-S1 y PC-S2 192.168.10.11 y .12, a PC-E1 y PC-E2 192.168.20.11 y .12, todos /24.
6. Haz ping dentro de cada VLAN y luego prueba un ping entre VLANs.

## Comprueba tu trabajo

1. En PC-S1, Desktop > Command Prompt: `ping 192.168.10.12` y luego `ping 192.168.20.11`. Respuesta de PC-S2. El ping a PC-E1 falla: no hay router entre las VLANs.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/check-1.png)

2. En SW1: `show vlan brief`. La VLAN 10 SALES con Fa0/1 y Fa0/2, la VLAN 20 ENG con Fa0/3 y Fa0/4, y la VLAN 50 VOICE en la lista.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/check-2.png)

3. En SW1: `show interfaces f0/1 switchport`. Administrative Mode: static access, Access Mode VLAN: 10 (SALES), Voice VLAN: 50.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/check-3.png)

## Trampas comunes del examen

- Un puerto que aparece en la VLAN 1 en `show vlan brief` nunca se movió, diga lo que diga la dirección de su PC.
- Un puerto apagado no aparece como faltante en `show vlan brief`: revisa `show interfaces status` y busca disabled.

<details>
<summary>Pistas</summary>

- `interface range f0/1 - 2` configura los dos puertos a la vez.
- La línea de VLAN de voz no cambia la VLAN de acceso: un puerto lleva las dos.
- Un PC de la VLAN 10 nunca responde a uno de la VLAN 20 sin un router, aunque las direcciones sean correctas.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**SW1**

```
hostname SW1
!
vlan 10
 name SALES
vlan 20
 name ENG
vlan 50
 name VOICE
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 50
 spanning-tree portfast
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 50
 spanning-tree portfast
!
interface FastEthernet0/5
 shutdown
interface FastEthernet0/6
 shutdown
interface FastEthernet0/7
 shutdown
interface FastEthernet0/8
 shutdown
interface FastEthernet0/9
 shutdown
interface FastEthernet0/10
 shutdown
interface FastEthernet0/11
 shutdown
interface FastEthernet0/12
 shutdown
interface FastEthernet0/13
 shutdown
interface FastEthernet0/14
 shutdown
interface FastEthernet0/15
 shutdown
interface FastEthernet0/16
 shutdown
interface FastEthernet0/17
 shutdown
interface FastEthernet0/18
 shutdown
interface FastEthernet0/19
 shutdown
interface FastEthernet0/20
 shutdown
interface FastEthernet0/21
 shutdown
interface FastEthernet0/22
 shutdown
interface FastEthernet0/23
 shutdown
interface FastEthernet0/24
 shutdown
!
interface GigabitEthernet0/1
 shutdown
interface GigabitEthernet0/2
 shutdown
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC-S1 no hace ping a PC-S2, aunque los dos tienen direcciones 192.168.10.x. **Corrección:** En SW1 F0/2, `switchport access vlan 10` (estaba en la VLAN 20).

   ![Síntoma 1](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/fault-1.png)

2. **Síntoma:** `show interfaces f0/3 switchport` muestra Voice VLAN: none, así que un teléfono en ese puerto caería en la VLAN de datos. **Corrección:** En SW1 F0/3, `switchport voice vlan 50`.

   ![Síntoma 2](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/fault-2.png)

3. **Síntoma:** PC-E2 no hace ping a PC-E1, y `show interfaces status` muestra Fa0/4 disabled. **Corrección:** En SW1 F0/4, `no shutdown`.

   ![Síntoma 3](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/fault-3.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../56-diagnostico-de-conectividad-de-clientes/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../11-troncales-802-1q-vlan-nativa/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLAN%20lab%20with%20access%20ports%20for%20data%20and%20voice.%20One%202960%20switch%20SW1%20and%20four%20PCs.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2050%20VOICE.%20PC-S1%20and%20PC-S2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20192.168.10.11%20and%20.12%2C%20PC-E1%20and%20PC-E2%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20192.168.20.11%20and%20.12.%20F0%2F1%20to%20F0%2F4%20are%20static%20access%20ports%20with%20switchport%20voice%20vlan%2050.%20Every%20unused%20port%20from%20F0%2F5%20to%20F0%2F24%20and%20G0%2F1%20to%20G0%2F2%20is%20shut%20down.%20PCs%20in%20the%20same%20VLAN%20ping%20each%20other%2C%20and%20PCs%20in%20different%20VLANs%20cannot.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=10-vlans-access-ports-data-voice-bottom).
