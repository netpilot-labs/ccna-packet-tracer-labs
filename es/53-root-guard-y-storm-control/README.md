# 53. Root guard y storm control: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/53-root-guard-storm-control/) · Español · [Português](../../pt/53-root-guard-e-storm-control/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, SW2, SW3, PC1, PC2, PC3](../../2-switching-and-network-access/53-root-guard-storm-control/images/topology.png)

Tres switches en línea: root guard impide que el último se convierta en la raíz de spanning tree, y storm control limita los broadcasts en los puertos de los PCs.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 2.5.d (Root guard y BPDU guard), 4.7.c (Storm control).

**v1.1, último día de examen 2 de febrero de 2027:** 2.5 (Rapid PVST+).

## Qué aprendes

- Poner root guard en el puerto correcto, el que nunca debe llevar a la raíz
- Ver un puerto pasar a root-inconsistent y volver solo
- Limitar el tráfico de broadcast en un puerto de acceso con `storm-control broadcast level`

## Descarga

| Archivo | Qué es |
|---|---|
| [`root-guard-storm-control-start.pkt`](../../2-switching-and-network-access/53-root-guard-storm-control/root-guard-storm-control-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`root-guard-storm-control-solution.pkt`](../../2-switching-and-network-access/53-root-guard-storm-control/root-guard-storm-control-solution.pkt) | El laboratorio terminado |
| [`root-guard-storm-control-broken.pkt`](../../2-switching-and-network-access/53-root-guard-storm-control/root-guard-storm-control-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20switch%20protection%20lab%20with%20root%20guard%20and%20storm%20control.%20Three%202960%20switches%20in%20a%20line%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%20and%20SW2%20G0%2F2%20to%20SW3%20G0%2F1%2C%20both%20links%20802.1Q%20trunks.%20VLAN%2010%20USERS%20%28192.168.10.0%2F24%29%20on%20all%20three%20switches.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20the%20root%20for%20VLAN%2010%20with%20priority%204096.%20SW2%20G0%2F2%20has%20spanning-tree%20guard%20root.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20at%20192.168.10.12%20and%20PC3%20on%20SW3%20F0%2F1%20at%20192.168.10.13.%20Every%20PC%20port%20is%20an%20access%20port%20in%20VLAN%2010%20with%20spanning-tree%20portfast%2C%20spanning-tree%20bpduguard%20enable%20and%20storm-control%20broadcast%20level%2010.%20Every%20PC%20pings%20the%20other%20two.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=53-root-guard-storm-control-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En los tres switches, crea la VLAN 10 USERS y pon `spanning-tree mode rapid-pvst`.
2. Haz de SW1 G0/1, SW2 G0/1, SW2 G0/2 y SW3 G0/1 troncales 802.1Q.
3. Haz de SW1 la raíz de la VLAN 10 con prioridad 4096.
4. En SW2 G0/2, el puerto hacia SW3, añade `spanning-tree guard root`.
5. Haz de F0/1 en cada switch un puerto de acceso en la VLAN 10 con PortFast, BPDU guard y `storm-control broadcast level 10`.
6. Da a PC1 192.168.10.11, a PC2 192.168.10.12 y a PC3 192.168.10.13, todos /24, y haz ping entre ellos.
7. Intenta tomar el control: en SW3, `spanning-tree vlan 10 priority 0`. Mira SW2 G0/2 y deshazlo con `no spanning-tree vlan 10 priority`.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ping 192.168.10.12` y después `ping 192.168.10.13`. Respuesta de PC2 y de PC3.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/53-root-guard-storm-control/images/check-1.png)

2. En SW2: `show spanning-tree vlan 10`. La raíz tiene prioridad 4106 (4096 más la VLAN 10) y se llega a ella por G0/1. G0/2 es un puerto designado en forwarding.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/53-root-guard-storm-control/images/check-2.png)

3. En SW3, en modo de configuración: `spanning-tree vlan 10 priority 0`. Después en SW2: `show spanning-tree vlan 10`. SW2 registra `%SPANTREE-2-ROOTGUARDBLOCK` para el puerto 0/2, G0/2 pasa a BLK y SW1 sigue siendo la raíz. Packet Tracer 9.0.1 deja vacía aquí la lista de `show spanning-tree inconsistentports`, donde un switch real muestra G0/2. Deshazlo en SW3 con `no spanning-tree vlan 10 priority`.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/53-root-guard-storm-control/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/53-root-guard-storm-control/images/check-3b.png)

## Trampas comunes del examen

- BPDU guard apaga un puerto con cualquier BPDU. Root guard deja pasar las BPDU y solo bloquea cuando una anuncia una raíz mejor.
- `storm-control broadcast level 100` no pone ningún límite.

<details>
<summary>Pistas</summary>

- Root guard va en los puertos que se alejan de la raíz, nunca en el puerto que lleva a ella.
- Un puerto root-inconsistent no necesita `shutdown` y `no shutdown`: se recupera cuando dejan de llegar las BPDU mejores.
- La prioridad del bridge ID aparece con el número de VLAN sumado: 4096 pasa a 4106 en la VLAN 10.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**SW1**

```
hostname SW1
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 4096
vlan 10
 name USERS
interface GigabitEthernet0/1
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 storm-control broadcast level 10
```

**SW2**

```
hostname SW2
spanning-tree mode rapid-pvst
vlan 10
 name USERS
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
 spanning-tree guard root
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 storm-control broadcast level 10
```

**SW3**

```
hostname SW3
spanning-tree mode rapid-pvst
vlan 10
 name USERS
interface GigabitEthernet0/1
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 storm-control broadcast level 10
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** SW2 dice que es la raíz de la VLAN 10, y `show spanning-tree inconsistentports` en SW2 muestra G0/1. En Packet Tracer 9.0.1 PC1 sigue haciendo ping a PC2 y a PC3 a través del puerto bloqueado. En switches reales esos pings fallan. **Corrección:** En SW2, `no spanning-tree guard root` en G0/1 y `spanning-tree guard root` en G0/2.

   ![Síntoma 1](../../2-switching-and-network-access/53-root-guard-storm-control/images/fault-1.png)

   ![Síntoma 1](../../2-switching-and-network-access/53-root-guard-storm-control/images/fault-1b.png)

2. **Síntoma:** En SW2, `show running-config` no tiene ninguna línea de storm-control en F0/1. Packet Tracer no muestra `storm-control broadcast level 100`, que es no tener límite, así que una tormenta de broadcast de PC2 nunca se descarta. **Corrección:** En SW2 F0/1, `storm-control broadcast level 10`.

   ![Síntoma 2](../../2-switching-and-network-access/53-root-guard-storm-control/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../15-rapid-pvst-puente-raiz-portfast-bpdu-guard/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../16-etherchannel-lacp-capa-2-y-capa-3/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20switch%20protection%20lab%20with%20root%20guard%20and%20storm%20control.%20Three%202960%20switches%20in%20a%20line%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%20and%20SW2%20G0%2F2%20to%20SW3%20G0%2F1%2C%20both%20links%20802.1Q%20trunks.%20VLAN%2010%20USERS%20%28192.168.10.0%2F24%29%20on%20all%20three%20switches.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20the%20root%20for%20VLAN%2010%20with%20priority%204096.%20SW2%20G0%2F2%20has%20spanning-tree%20guard%20root.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20at%20192.168.10.12%20and%20PC3%20on%20SW3%20F0%2F1%20at%20192.168.10.13.%20Every%20PC%20port%20is%20an%20access%20port%20in%20VLAN%2010%20with%20spanning-tree%20portfast%2C%20spanning-tree%20bpduguard%20enable%20and%20storm-control%20broadcast%20level%2010.%20Every%20PC%20pings%20the%20other%20two.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=53-root-guard-storm-control-bottom).
