# 16. EtherChannel con LACP, capa 2 y capa 3: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/) · Español · [Português](../../pt/16-etherchannel-lacp-camada-2-e-camada-3/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, MLS1, MLS2, PC1, PC2](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/topology.png)

Un EtherChannel LACP de capa 2 en troncal une un 2960 con un 3560, y un EtherChannel LACP de capa 3 con su propia dirección une dos 3560.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 2.1.c (EtherChannel con LACP).

**v1.1, último día de examen 2 de febrero de 2027:** 2.4 (EtherChannel (LACP)).

## Qué aprendes

- Agrupar dos enlaces en un EtherChannel de capa 2 con LACP
- Montar un port-channel enrutado (capa 3) con dirección IP
- Leer `show etherchannel summary` y emparejar los modos LACP de los dos extremos

## Descarga

| Archivo | Qué es |
|---|---|
| [`etherchannel-lacp-layer-2-layer-3-start.pkt`](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/etherchannel-lacp-layer-2-layer-3-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`etherchannel-lacp-layer-2-layer-3-solution.pkt`](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/etherchannel-lacp-layer-2-layer-3-solution.pkt) | El laboratorio terminado |
| [`etherchannel-lacp-layer-2-layer-3-broken.pkt`](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/etherchannel-lacp-layer-2-layer-3-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20LACP%20EtherChannel%20lab%2C%20layer%202%20and%20layer%203.%20One%202960%20switch%20SW1%20and%20two%203560-24PS%20multilayer%20switches%20MLS1%20and%20MLS2.%20Layer%202%3A%20SW1%20G0%2F1%20and%20G0%2F2%20to%20MLS1%20G0%2F1%20and%20G0%2F2%20bundled%20as%20Port-channel%201%20with%20channel-group%201%20mode%20active%20on%20both%20sides%2C%20an%20802.1Q%20trunk.%20Layer%203%3A%20MLS1%20F0%2F23%20and%20F0%2F24%20to%20MLS2%20F0%2F23%20and%20F0%2F24%20bundled%20as%20Port-channel%202%20with%20no%20switchport%2C%2010.0.0.1%2F30%20on%20MLS1%20and%2010.0.0.2%2F30%20on%20MLS2%2C%20channel-group%202%20mode%20active%20on%20MLS1%20and%20mode%20passive%20on%20MLS2.%20VLAN%2010%20on%20SW1%20and%20MLS1%2C%20MLS1%20SVI%20Vlan10%20192.168.10.1%2F24%2C%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11.%20VLAN%2020%20on%20MLS2%2C%20MLS2%20SVI%20Vlan20%20192.168.20.1%2F24%2C%20PC2%20on%20MLS2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11.%20Both%20multilayer%20switches%20have%20ip%20routing%20and%20a%20static%20route%20to%20the%20other%27s%20LAN%20over%2010.0.0.0%2F30.%20PC1%20pings%20PC2.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=16-etherchannel-lacp-layer-2-layer-3-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-16: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| MLS1 | 3560-24PS | Layer 3 switch |
| MLS2 | 3560-24PS | Layer 3 switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En SW1 G0/1 y G0/2 y en MLS1 G0/1 y G0/2: `channel-group 1 mode active`, y luego haz troncal el Port-channel 1.
2. Crea la VLAN 10 en SW1 y MLS1, pon SW1 F0/1 en ella y da a MLS1 interface Vlan10 192.168.10.1/24.
3. En MLS1 y MLS2 F0/23 y F0/24: `no switchport`, y luego `channel-group 2 mode active` en MLS1 y `mode passive` en MLS2.
4. Da al Port-channel 2 `no switchport` y 10.0.0.1/30 en MLS1, 10.0.0.2/30 en MLS2.
5. En MLS2, crea la VLAN 20, pon F0/1 en ella y da a interface Vlan20 192.168.20.1/24.
6. Activa `ip routing` en los dos y añade una ruta estática a la otra LAN. Da a PC1 192.168.10.11/24 con puerta de enlace 192.168.10.1 y a PC2 192.168.20.11/24 con puerta de enlace 192.168.20.1, y haz ping de PC1 a PC2.

## Comprueba tu trabajo

1. En SW1: `show etherchannel summary`. Po1(SU) con el protocolo LACP y Gig0/1(P), Gig0/2(P).

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/check-1.png)

2. En MLS1: `show etherchannel summary`. Po1(SU) con Gig0/1(P) y Gig0/2(P), Po2(RU) con Fa0/23(P) y Fa0/24(P).

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/check-2.png)

3. En PC1, Desktop > Command Prompt: `ping 192.168.20.11`. Respuesta de PC2. El primer ping o los dos primeros pueden perderse.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/check-3.png)

## Trampas comunes del examen

- `mode on` fuerza el grupo sin LACP, así que nunca se forma con un lado que usa LACP.
- Un puerto en (s) suspended o (I) stand-alone en `show etherchannel summary` no lleva tráfico del grupo.

<details>
<summary>Pistas</summary>

- La S de (SU) es capa 2, la R de (RU) es capa 3, la U es en uso.
- Pon `no switchport` en los puertos miembro antes del channel-group para un grupo de capa 3.
- active con active o active con passive forman el grupo. En switches reales, passive con passive nunca.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**SW1**

```
hostname SW1
!
vlan 10
 name USERS10
interface Port-channel1
 switchport mode trunk
interface GigabitEthernet0/1
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface GigabitEthernet0/2
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
!
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
!
end
```

**MLS1**

```
hostname MLS1
!
ip routing
!
vlan 10
 name USERS10
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Port-channel2
 no switchport
 ip address 10.0.0.1 255.255.255.252
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface GigabitEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface FastEthernet0/23
 no switchport
 no ip address
 channel-group 2 mode active
 no shutdown
interface FastEthernet0/24
 no switchport
 no ip address
 channel-group 2 mode active
 no shutdown
!
!
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
ip route 192.168.20.0 255.255.255.0 10.0.0.2
!
end
```

**MLS2**

```
hostname MLS2
!
ip routing
!
vlan 20
 name USERS20
interface Port-channel2
 no switchport
 ip address 10.0.0.2 255.255.255.252
interface FastEthernet0/23
 no switchport
 no ip address
 channel-group 2 mode passive
 no shutdown
interface FastEthernet0/24
 no switchport
 no ip address
 channel-group 2 mode passive
 no shutdown
!
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 20
 no shutdown
!
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
ip route 192.168.10.0 255.255.255.0 10.0.0.1
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `show etherchannel summary` en SW1 muestra Gig0/1(P) pero no Gig0/2. En MLS1, Gig0/2 está en (I), stand-alone. **Corrección:** En SW1 G0/2, `channel-group 1 mode active` (estaba en mode on).

   ![Síntoma 1](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/fault-1.png)

2. **Síntoma:** PC1 no hace ping a PC2. `show etherchannel summary` en MLS1 todavía muestra Po2(RU), pero MLS1 no llega a 10.0.0.2. **Corrección:** En MLS2 interface Port-channel 2, `ip address 10.0.0.2 255.255.255.252` (era 10.0.0.6, en otra subred).

   ![Síntoma 2](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/fault-2.png)

   ![Síntoma 2](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../53-root-guard-y-storm-control/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../18-telefonos-ip-vlan-de-voz/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20LACP%20EtherChannel%20lab%2C%20layer%202%20and%20layer%203.%20One%202960%20switch%20SW1%20and%20two%203560-24PS%20multilayer%20switches%20MLS1%20and%20MLS2.%20Layer%202%3A%20SW1%20G0%2F1%20and%20G0%2F2%20to%20MLS1%20G0%2F1%20and%20G0%2F2%20bundled%20as%20Port-channel%201%20with%20channel-group%201%20mode%20active%20on%20both%20sides%2C%20an%20802.1Q%20trunk.%20Layer%203%3A%20MLS1%20F0%2F23%20and%20F0%2F24%20to%20MLS2%20F0%2F23%20and%20F0%2F24%20bundled%20as%20Port-channel%202%20with%20no%20switchport%2C%2010.0.0.1%2F30%20on%20MLS1%20and%2010.0.0.2%2F30%20on%20MLS2%2C%20channel-group%202%20mode%20active%20on%20MLS1%20and%20mode%20passive%20on%20MLS2.%20VLAN%2010%20on%20SW1%20and%20MLS1%2C%20MLS1%20SVI%20Vlan10%20192.168.10.1%2F24%2C%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11.%20VLAN%2020%20on%20MLS2%2C%20MLS2%20SVI%20Vlan20%20192.168.20.1%2F24%2C%20PC2%20on%20MLS2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11.%20Both%20multilayer%20switches%20have%20ip%20routing%20and%20a%20static%20route%20to%20the%20other%27s%20LAN%20over%2010.0.0.0%2F30.%20PC1%20pings%20PC2.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=16-etherchannel-lacp-layer-2-layer-3-bottom).
