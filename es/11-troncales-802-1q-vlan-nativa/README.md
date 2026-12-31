# 11. Troncales: 802.1Q, VLANs permitidas y la VLAN nativa: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/) · Español · [Português](../../pt/11-trunks-802-1q-vlan-nativa/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, SW2, PC-A1, PC-B1, PC-A2, PC-B2](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/topology.png)

Dos switches 2960 llevan dos VLANs por un troncal 802.1Q estático con la VLAN nativa 99 y una lista de VLANs permitidas recortada.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 2.1.b (Troncales 802.1Q), 2.4 (Conectividad de capa 2 y 3 con show, ping y traceroute).

**v1.1, último día de examen 2 de febrero de 2027:** 2.1 (VLANs), 2.2 (Troncales y 802.1Q).

## Qué aprendes

- Montar un troncal 802.1Q estático y apagar DTP
- Fijar la VLAN nativa y las VLANs permitidas en los dos extremos
- Detectar un desacuerdo de VLAN nativa y una VLAN que falta en un troncal

## Descarga

| Archivo | Qué es |
|---|---|
| [`trunks-802-1q-native-vlan-start.pkt`](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/trunks-802-1q-native-vlan-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`trunks-802-1q-native-vlan-solution.pkt`](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/trunks-802-1q-native-vlan-solution.pkt) | El laboratorio terminado |
| [`trunks-802-1q-native-vlan-broken.pkt`](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/trunks-802-1q-native-vlan-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20802.1Q%20trunk%20lab.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2099%20NATIVE%20on%20both%20switches.%20PC-A1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC-B1%20on%20SW1%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC-A2%20on%20SW2%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC-B2%20on%20SW2%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20G0%2F1%20on%20both%20switches%20is%20a%20static%20802.1Q%20trunk%20with%20switchport%20nonegotiate%2C%20native%20VLAN%2099%20and%20allowed%20VLANs%2010%2C%2020%20and%2099.%20PC-A1%20pings%20PC-A2%20and%20PC-B1%20pings%20PC-B2%20across%20the%20trunk.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=11-trunks-802-1q-native-vlan-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC-A1 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En los dos switches, crea la VLAN 10 SALES, la VLAN 20 ENG y la VLAN 99 NATIVE.
2. Pon F0/1 en la VLAN 10 y F0/2 en la VLAN 20 en los dos switches.
3. Haz de G0/1 un troncal en los dos switches: `switchport mode trunk`, `switchport nonegotiate`, VLAN nativa 99, VLANs permitidas 10, 20 y 99.
4. Da a PC-A1 y PC-A2 192.168.10.11 y .12, a PC-B1 y PC-B2 192.168.20.11 y .12, todos /24.
5. Haz ping de PC-A1 a PC-A2 y de PC-B1 a PC-B2.

## Comprueba tu trabajo

1. En PC-A1, Desktop > Command Prompt: `ping 192.168.10.12`. En PC-B1: `ping 192.168.20.12`. Respuesta de PC-A2 y de PC-B2.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/check-1b.png)

2. En SW1: `show interfaces trunk`. Gig0/1 en modo on, encapsulación 802.1q, trunking, VLAN nativa 99, VLANs 10, 20 y 99 permitidas y activas.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/check-2.png)

3. En SW2: `show interfaces g0/1 switchport`. Administrative Mode: trunk, Negotiation of Trunking: Off, Trunking Native Mode VLAN: 99 (NATIVE).

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/check-3.png)

## Trampas comunes del examen

- Un desacuerdo de VLAN nativa no tira el troncal: deja un mensaje de CDP y mezcla tramas sin etiqueta entre dos VLANs.
- `switchport trunk allowed vlan 10,99` reemplaza la lista. Usa `allowed vlan add 20` para añadir una VLAN.

<details>
<summary>Pistas</summary>

- Configura el troncal en los dos extremos: un lado en trunk y el otro en access no es un troncal.
- `switchport nonegotiate` corta las tramas DTP, así que primero fija el modo trunk a mano.
- Compara `show interfaces trunk` en los dos switches línea por línea: la VLAN nativa y la lista permitida deben coincidir.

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
vlan 99
 name NATIVE
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
!
end
```

**SW2**

```
hostname SW2
!
vlan 10
 name SALES
vlan 20
 name ENG
vlan 99
 name NATIVE
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** SW1 y SW2 muestran %CDP-4-NATIVE_VLAN_MISMATCH en G0/1, y `show interfaces trunk` en SW2 muestra la VLAN nativa 1. **Corrección:** En SW2 G0/1, `switchport trunk native vlan 99`.

   ![Síntoma 1](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/fault-1.png)

2. **Síntoma:** PC-A1 hace ping a PC-A2, pero PC-B1 no llega a PC-B2. `show interfaces trunk` en SW1 solo permite las VLANs 10 y 99. **Corrección:** En SW1 G0/1, `switchport trunk allowed vlan 10,20,99`.

   ![Síntoma 2](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/fault-2.png)

   ![Síntoma 2](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../10-vlans-puertos-de-acceso-datos-y-voz/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../12-enrutamiento-inter-vlan-router-on-a-stick/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20802.1Q%20trunk%20lab.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2099%20NATIVE%20on%20both%20switches.%20PC-A1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC-B1%20on%20SW1%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC-A2%20on%20SW2%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC-B2%20on%20SW2%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20G0%2F1%20on%20both%20switches%20is%20a%20static%20802.1Q%20trunk%20with%20switchport%20nonegotiate%2C%20native%20VLAN%2099%20and%20allowed%20VLANs%2010%2C%2020%20and%2099.%20PC-A1%20pings%20PC-A2%20and%20PC-B1%20pings%20PC-B2%20across%20the%20trunk.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=11-trunks-802-1q-native-vlan-bottom).
