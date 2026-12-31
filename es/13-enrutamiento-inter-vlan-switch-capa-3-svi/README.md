# 13. Enrutamiento inter-VLAN en un switch de capa 3 con SVIs: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/) · Español · [Português](../../pt/13-roteamento-entre-vlans-switch-camada-3-svi/)

![Espacio de trabajo de Packet Tracer del laboratorio: MLS1, SW1, PC1, PC2, PC3, PC4, PC5](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/topology.png)

Un switch multicapa 3560 enruta entre tres VLANs con SVIs, una en sus propios puertos y dos por un troncal hacia un 2960.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 2.1.a (Interfaces de capa 2 y capa 3), 2.1.d (Interfaces virtuales de switch (SVI)), 2.4 (Conectividad de capa 2 y 3 con show, ping y traceroute).

**v1.1, último día de examen 2 de febrero de 2027:** 2.1 (VLANs), 3.1 (Tabla de enrutamiento).

## Qué aprendes

- Activar el enrutamiento en un switch multicapa con `ip routing`
- Crear SVIs como puerta de enlace de cada VLAN
- Montar un troncal en un 3560, que pide antes su encapsulación

## Descarga

| Archivo | Qué es |
|---|---|
| [`layer-3-switch-svi-inter-vlan-routing-start.pkt`](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/layer-3-switch-svi-inter-vlan-routing-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`layer-3-switch-svi-inter-vlan-routing-solution.pkt`](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/layer-3-switch-svi-inter-vlan-routing-solution.pkt) | El laboratorio terminado |
| [`layer-3-switch-svi-inter-vlan-routing-broken.pkt`](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/layer-3-switch-svi-inter-vlan-routing-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20inter-VLAN%20routing%20on%20a%20layer%203%20switch.%20One%203560-24PS%20multilayer%20switch%20MLS1%20and%20one%202960%20switch%20SW1%20joined%20MLS1%20G0%2F1%20to%20SW1%20G0%2F1%20as%20an%20802.1Q%20trunk%20%28switchport%20trunk%20encapsulation%20dot1q%20on%20MLS1%29.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2030%20IT%20%28192.168.30.0%2F24%29%20on%20both%20switches.%20MLS1%20has%20ip%20routing%20and%20SVIs%20Vlan10%2C%20Vlan20%20and%20Vlan30%20at%20.1%20in%20each%20VLAN.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20.11%20and%20.12%2C%20PC3%20and%20PC4%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20.11%20and%20.12%2C%20PC5%20on%20MLS1%20F0%2F1%20in%20VLAN%2030%20at%20.11%2C%20each%20with%20its%20VLAN%27s%20.1%20as%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=13-layer-3-switch-svi-inter-vlan-routing-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| MLS1 | 3560-24PS | Layer 3 switch |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| PC5 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En MLS1 y SW1, crea la VLAN 10 SALES, la VLAN 20 ENG y la VLAN 30 IT.
2. En SW1, pon F0/1 y F0/2 en la VLAN 10 y F0/3 y F0/4 en la VLAN 20. En MLS1, pon F0/1 en la VLAN 30.
3. Haz de MLS1 G0/1 y SW1 G0/1 un troncal (en MLS1: primero `switchport trunk encapsulation dot1q`).
4. En MLS1, `ip routing` y las interfaces Vlan10, Vlan20 y Vlan30 con la dirección .1 de cada VLAN.
5. Da a cada PC su dirección .11 o .12 y el .1 de su VLAN como puerta de enlace, y haz ping entre VLANs.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ping 192.168.20.12` y `ping 192.168.30.11`. Respuesta de PC4 y de PC5. El primer ping puede fallar mientras se resuelve ARP.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/check-1.png)

2. En MLS1: `show ip route`. Rutas C para 192.168.10.0/24, 192.168.20.0/24 y 192.168.30.0/24 en Vlan10, Vlan20 y Vlan30.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/check-2.png)

3. En MLS1: `show ip interface brief`. Vlan10, Vlan20 y Vlan30 up/up con 192.168.10.1, 192.168.20.1 y 192.168.30.1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/check-3.png)

## Trampas comunes del examen

- Un PC que hace ping a su puerta de enlace pero a ninguna otra VLAN apunta a que el enrutamiento está apagado, no a una dirección mal puesta.
- `show ip route` en un switch sin `ip routing` no muestra ninguna ruta conectada.

<details>
<summary>Pistas</summary>

- Una SVI sigue caída hasta que su VLAN existe y tiene un puerto activo, local o en un troncal.
- Sin `ip routing`, el 3560 responde al ping de cada SVI pero no enruta nada.
- `switchport mode trunk` en un 3560 falla hasta fijar la encapsulación.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**MLS1**

```
hostname MLS1
ip routing
vlan 10
 name SALES
vlan 20
 name ENG
vlan 30
 name IT
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 30
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface Vlan30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
```

**SW1**

```
hostname SW1
vlan 10
 name SALES
vlan 20
 name ENG
vlan 30
 name IT
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC1, PC2 y PC5 hacen ping a su puerta de enlace, pero ninguno llega a otra VLAN. `show ip route` en MLS1 no tiene rutas C. **Corrección:** En MLS1, `ip routing`.

   ![Síntoma 1](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/fault-1.png)

   ![Síntoma 1](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/fault-1b.png)

2. **Síntoma:** PC3 y PC4 no hacen ping a 192.168.20.1, y `show ip interface brief` muestra Vlan20 administratively down. **Corrección:** En MLS1 interface Vlan20, `no shutdown`.

   ![Síntoma 2](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../12-enrutamiento-inter-vlan-router-on-a-stick/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../14-cdp-lldp-descubrimiento-de-vecinos/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20inter-VLAN%20routing%20on%20a%20layer%203%20switch.%20One%203560-24PS%20multilayer%20switch%20MLS1%20and%20one%202960%20switch%20SW1%20joined%20MLS1%20G0%2F1%20to%20SW1%20G0%2F1%20as%20an%20802.1Q%20trunk%20%28switchport%20trunk%20encapsulation%20dot1q%20on%20MLS1%29.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2030%20IT%20%28192.168.30.0%2F24%29%20on%20both%20switches.%20MLS1%20has%20ip%20routing%20and%20SVIs%20Vlan10%2C%20Vlan20%20and%20Vlan30%20at%20.1%20in%20each%20VLAN.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20.11%20and%20.12%2C%20PC3%20and%20PC4%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20.11%20and%20.12%2C%20PC5%20on%20MLS1%20F0%2F1%20in%20VLAN%2030%20at%20.11%2C%20each%20with%20its%20VLAN%27s%20.1%20as%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=13-layer-3-switch-svi-inter-vlan-routing-bottom).
