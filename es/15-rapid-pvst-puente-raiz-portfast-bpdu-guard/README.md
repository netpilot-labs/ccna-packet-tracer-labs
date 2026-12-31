# 15. Rapid PVST+: puente raíz, roles de puerto, PortFast y BPDU guard: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/) · Español · [Português](../../pt/15-rapid-pvst-root-bridge-portfast-bpdu-guard/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, SW2, SW3, PC1, PC2, PC3, PC4](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/topology.png)

Tres switches 2960 en bucle usan Rapid PVST+ con un puente raíz distinto por VLAN, y cada puerto de PC tiene PortFast y BPDU guard.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐⭐ · **Tiempo:** unos 40 minutos

**CCNA 200-301 v2.0:** 2.5 (Rapid PVST+).

**v1.1, último día de examen 2 de febrero de 2027:** 2.5 (Rapid PVST+).

## Qué aprendes

- Elegir el puente raíz de cada VLAN con la prioridad
- Leer los roles root, designated y alternate en `show spanning-tree`
- Proteger los puertos de acceso con PortFast y BPDU guard

## Descarga

| Archivo | Qué es |
|---|---|
| [`rapid-pvst-root-bridge-portfast-bpdu-guard-start.pkt`](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/rapid-pvst-root-bridge-portfast-bpdu-guard-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`rapid-pvst-root-bridge-portfast-bpdu-guard-solution.pkt`](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/rapid-pvst-root-bridge-portfast-bpdu-guard-solution.pkt) | El laboratorio terminado |
| [`rapid-pvst-root-bridge-portfast-bpdu-guard-broken.pkt`](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/rapid-pvst-root-bridge-portfast-bpdu-guard-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20Rapid%20PVST%2B%20lab.%20Three%202960%20switches%20in%20a%20triangle%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW3%20G0%2F1%2C%20SW2%20G0%2F2%20to%20SW3%20G0%2F2%2C%20every%20link%20an%20802.1Q%20trunk.%20VLAN%2010%20%28192.168.10.0%2F24%29%20and%20VLAN%2020%20%28192.168.20.0%2F24%29%20on%20all%20three.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20root%20for%20VLAN%2010%20with%20priority%204096%20and%20SW2%20is%20root%20for%20VLAN%2020%20with%20priority%204096.%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC3%20on%20SW3%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC4%20on%20SW3%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20Every%20PC%20port%20is%20an%20access%20port%20with%20spanning-tree%20portfast%20and%20spanning-tree%20bpduguard%20enable.%20PC1%20pings%20PC3%20and%20PC2%20pings%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=15-rapid-pvst-root-bridge-portfast-bpdu-guard-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Cablea el triángulo y haz troncal cada enlace entre switches.
2. Crea la VLAN 10 y la VLAN 20 en los tres switches y pon el puerto de cada PC en su VLAN.
3. Configura `spanning-tree mode rapid-pvst` en cada switch.
4. Haz a SW1 raíz de la VLAN 10 y a SW2 raíz de la VLAN 20 con prioridad 4096.
5. En cada puerto de PC, `spanning-tree portfast` y `spanning-tree bpduguard enable`.
6. Da a PC1 192.168.10.11, a PC3 192.168.10.12, a PC2 192.168.20.11 y a PC4 192.168.20.12, todos /24, y haz ping de PC1 a PC3 y de PC2 a PC4.

## Comprueba tu trabajo

1. En SW3: `show spanning-tree vlan 10`. Spanning tree enabled protocol rstp, root ID con prioridad 4106 y la MAC de SW1, un puerto root y uno alternate (Altn BLK).

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/check-1.png)

2. En SW2: `show spanning-tree vlan 20`. This bridge is the root, prioridad 4116, los dos puertos troncales designated en forwarding.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/check-2.png)

3. En PC1, Desktop > Command Prompt: `ping 192.168.10.12`. En PC2: `ping 192.168.20.12`. Respuesta de PC3 y de PC4.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/check-3b.png)

## Trampas comunes del examen

- `spanning-tree vlan 10 root primary` fija la prioridad una sola vez. Un switch con una prioridad menor después igual toma la raíz.
- BPDU guard pasa el puerto a err-disabled cuando llega una BPDU. PortFast solo no lo hace.

<details>
<summary>Pistas</summary>

- Gana el bridge ID más bajo: primero la prioridad y luego la MAC más baja.
- A la prioridad que pones se le suma el número de VLAN, así que 4096 aparece como 4106 en la VLAN 10.
- El puerto bloqueado queda en el switch más lejano de la raíz, en el camino con mayor costo o bridge ID.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**SW1**

```
hostname SW1
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
vlan 10
 name VLAN10
vlan 20
 name VLAN20
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

**SW2**

```
hostname SW2
spanning-tree mode rapid-pvst
spanning-tree vlan 20 priority 4096
spanning-tree vlan 10 priority 8192
vlan 10
 name VLAN10
vlan 20
 name VLAN20
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
```

**SW3**

```
hostname SW3
spanning-tree mode rapid-pvst
vlan 10
 name VLAN10
vlan 20
 name VLAN20
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `show spanning-tree vlan 10` en todos los switches muestra a SW3 como raíz, y el puerto bloqueado cambió de sitio. **Corrección:** En SW3, `no spanning-tree vlan 10 priority 0` (SW3 tomó la raíz con prioridad 0).

   ![Síntoma 1](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/fault-1.png)

   ![Síntoma 1](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/fault-1b.png)

2. **Síntoma:** `show spanning-tree` en SW1 dice protocol ieee, mientras SW2 y SW3 dicen rstp. **Corrección:** En SW1, `spanning-tree mode rapid-pvst`.

   ![Síntoma 2](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../14-cdp-lldp-descubrimiento-de-vecinos/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../53-root-guard-y-storm-control/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20Rapid%20PVST%2B%20lab.%20Three%202960%20switches%20in%20a%20triangle%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW3%20G0%2F1%2C%20SW2%20G0%2F2%20to%20SW3%20G0%2F2%2C%20every%20link%20an%20802.1Q%20trunk.%20VLAN%2010%20%28192.168.10.0%2F24%29%20and%20VLAN%2020%20%28192.168.20.0%2F24%29%20on%20all%20three.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20root%20for%20VLAN%2010%20with%20priority%204096%20and%20SW2%20is%20root%20for%20VLAN%2020%20with%20priority%204096.%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC3%20on%20SW3%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC4%20on%20SW3%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20Every%20PC%20port%20is%20an%20access%20port%20with%20spanning-tree%20portfast%20and%20spanning-tree%20bpduguard%20enable.%20PC1%20pings%20PC3%20and%20PC2%20pings%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=15-rapid-pvst-root-bridge-portfast-bpdu-guard-bottom).
