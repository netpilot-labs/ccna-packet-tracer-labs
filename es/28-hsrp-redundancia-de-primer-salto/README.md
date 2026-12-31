# 28. Redundancia de primer salto con HSRP: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/28-hsrp-first-hop-redundancy/) · Español · [Português](../../pt/28-hsrp-redundancia-de-primeiro-salto/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, R3, SW1, SW2, SRV1, PC1, PC2](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/topology.png)

Dos routers 2911 comparten la dirección de la puerta de enlace de la LAN con HSRP, así que los PCs siguen llegando al servidor cuando cae el enlace LAN del router activo.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 3.4 (Estado de la redundancia de primer salto (HSRP y VRRP)).

**v1.1, último día de examen 2 de febrero de 2027:** 3.5 (Redundancia de primer salto).

## Qué aprendes

- Configurar un grupo HSRP con IP virtual, prioridad y preempt
- Leer los roles activo y standby en `show standby brief`
- Hacer caer la puerta de enlace y ver cómo el router standby toma el relevo

## Descarga

| Archivo | Qué es |
|---|---|
| [`hsrp-first-hop-redundancy-start.pkt`](../../3-ip-routing/28-hsrp-first-hop-redundancy/hsrp-first-hop-redundancy-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`hsrp-first-hop-redundancy-solution.pkt`](../../3-ip-routing/28-hsrp-first-hop-redundancy/hsrp-first-hop-redundancy-solution.pkt) | El laboratorio terminado |
| [`hsrp-first-hop-redundancy-broken.pkt`](../../3-ip-routing/28-hsrp-first-hop-redundancy/hsrp-first-hop-redundancy-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20first%20hop%20redundancy%20with%20HSRP.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F1%20to%202960%20switch%20SW1%20G0%2F1%20and%20R2%20G0%2F1%20to%20SW1%20G0%2F2%2C%20LAN%20192.168.1.0%2F24%20with%20R1%20at%20.2%20and%20R2%20at%20.3.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20PC2%20on%20SW1%20F0%2F2%20at%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20HSRP%20group%201%20on%20R1%20G0%2F1%20and%20R2%20G0%2F1%20with%20the%20virtual%20address%20192.168.1.1%3A%20R1%20priority%20110%20with%20preempt%20is%20active%2C%20R2%20keeps%20the%20default%20priority%20100%20with%20preempt.%20R1%20G0%2F0%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F0%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20server%20SRV1%20on%20SW2%20F0%2F1%20at%20172.16.0.10%2C%20gateway%20172.16.0.1%20%28R3%29%2C%20running%20a%20web%20page.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20every%20interface%20with%20network%20statements.%20R2%20G0%2F1%20has%20OSPF%20cost%2010%2C%20so%20R3%20sends%20the%20return%20traffic%20through%20R1.%20The%20PCs%20must%20reach%20SRV1%20through%20R1%2C%20and%20through%20R2%20when%20R1%20G0%2F1%20is%20shut%20down.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=28-hsrp-first-hop-redundancy-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN: R1 G0/1 192.168.1.2/24 y R2 G0/1 192.168.1.3/24. Da a PC1 192.168.1.10 y a PC2 192.168.1.11, los dos con la puerta de enlace 192.168.1.1.
2. En R1 y R2 G0/1, `standby 1 ip 192.168.1.1` y `standby 1 preempt`. En R1, `standby 1 priority 110`.
3. Direcciona los uplinks: R1 G0/0 10.0.13.1/30 a R3 G0/0 .2, R2 G0/0 10.0.23.1/30 a R3 G0/1 .2. R3 G0/2 172.16.0.1/24 y SRV1 172.16.0.10 con puerta de enlace 172.16.0.1 y su servicio HTTP activo.
4. Activa OSPF proceso 1 área 0 en todas las interfaces de R1, R2 y R3. En R2 G0/1, `ip ospf cost 10`, para que R3 mande el tráfico de vuelta por R1 mientras está activo.
5. Apaga R1 G0/1 y vuelve a hacer ping de PC1 a SRV1.

## Comprueba tu trabajo

1. En R1: `show standby brief`. Gig0/1 grupo 1, prioridad 110, P (preempt), estado Active, standby 192.168.1.3, IP virtual 192.168.1.1.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-1.png)

2. En PC1, Desktop > Command Prompt: `tracert 172.16.0.10`. El primer salto es 192.168.1.2 (R1).

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-2.png)

3. En R1: `interface g0/1` y luego `shutdown`. En PC1: `ping 172.16.0.10`. En R2: `show standby brief`. Luego `no shutdown` en R1 G0/1. Los primeros pings se pierden (seis en nuestra prueba, así que ejecuta `ping` dos veces), luego vuelven las respuestas, y R2 está Active. Con preempt, R1 recupera el rol activo unos 40 segundos después de `no shutdown`.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-3b.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-3c.png)

## Trampas comunes del examen

- La prioridad por defecto de HSRP es 100. Si hay empate gana la IP de interfaz más alta, aquí R2.
- Un número de grupo distinto da dos routers activos, uno por grupo.

<details>
<summary>Pistas</summary>

- Los dos routers necesitan el mismo número de grupo y la misma IP virtual.
- Los PCs usan la IP virtual como puerta de enlace, nunca la dirección propia de un router.
- Sin preempt, un router con prioridad más alta no recupera el rol activo.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 10.0.13.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.2 255.255.255.0
 standby version 1
 standby 1 ip 192.168.1.1
 standby 1 priority 110
 standby 1 preempt
 no shutdown
!
router ospf 1
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.23.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.3 255.255.255.0
 ip ospf cost 10
 standby version 1
 standby 1 ip 192.168.1.1
 standby 1 priority 100
 standby 1 preempt
 no shutdown
!
router ospf 1
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
!
end
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
!
interface GigabitEthernet0/0
 ip address 10.0.13.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 172.16.0.1 255.255.255.0
 no shutdown
!
router ospf 1
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 172.16.0.0 0.0.0.255 area 0
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
interface FastEthernet0/2
 switchport mode access
interface FastEthernet0/3
 switchport mode access
interface FastEthernet0/4
 switchport mode access
interface FastEthernet0/5
 switchport mode access
interface FastEthernet0/6
 switchport mode access
interface FastEthernet0/7
 switchport mode access
interface FastEthernet0/8
 switchport mode access
interface FastEthernet0/9
 switchport mode access
interface FastEthernet0/10
 switchport mode access
interface FastEthernet0/11
 switchport mode access
interface FastEthernet0/12
 switchport mode access
interface FastEthernet0/13
 switchport mode access
interface FastEthernet0/14
 switchport mode access
interface FastEthernet0/15
 switchport mode access
interface FastEthernet0/16
 switchport mode access
interface FastEthernet0/17
 switchport mode access
interface FastEthernet0/18
 switchport mode access
interface FastEthernet0/19
 switchport mode access
interface FastEthernet0/20
 switchport mode access
interface FastEthernet0/21
 switchport mode access
interface FastEthernet0/22
 switchport mode access
interface FastEthernet0/23
 switchport mode access
interface FastEthernet0/24
 switchport mode access
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
interface FastEthernet0/2
 switchport mode access
interface FastEthernet0/3
 switchport mode access
interface FastEthernet0/4
 switchport mode access
interface FastEthernet0/5
 switchport mode access
interface FastEthernet0/6
 switchport mode access
interface FastEthernet0/7
 switchport mode access
interface FastEthernet0/8
 switchport mode access
interface FastEthernet0/9
 switchport mode access
interface FastEthernet0/10
 switchport mode access
interface FastEthernet0/11
 switchport mode access
interface FastEthernet0/12
 switchport mode access
interface FastEthernet0/13
 switchport mode access
interface FastEthernet0/14
 switchport mode access
interface FastEthernet0/15
 switchport mode access
interface FastEthernet0/16
 switchport mode access
interface FastEthernet0/17
 switchport mode access
interface FastEthernet0/18
 switchport mode access
interface FastEthernet0/19
 switchport mode access
interface FastEthernet0/20
 switchport mode access
interface FastEthernet0/21
 switchport mode access
interface FastEthernet0/22
 switchport mode access
interface FastEthernet0/23
 switchport mode access
interface FastEthernet0/24
 switchport mode access
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `show standby brief` en R2 muestra el grupo 2 en estado Active, y R1 muestra el grupo 1 Active sin router standby. **Corrección:** En R2 G0/1, `no standby 2` y `standby 1 ip 192.168.1.1` con `standby 1 preempt`.

   ![Síntoma 1](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/fault-1.png)

   ![Síntoma 1](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/fault-1b.png)

2. **Síntoma:** En PC2, `ipconfig` muestra la puerta de enlace 192.168.1.2. Apaga R1 G0/1 y PC2 pierde SRV1 mientras PC1 no (una vez corregida la falla 1). **Corrección:** En PC2, pon la puerta de enlace 192.168.1.1.

   ![Síntoma 2](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../52-ospfv3-area-unica-ipv6/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../29-proyecto-tres-sedes-ospf-nat-acl-ssh/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20first%20hop%20redundancy%20with%20HSRP.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F1%20to%202960%20switch%20SW1%20G0%2F1%20and%20R2%20G0%2F1%20to%20SW1%20G0%2F2%2C%20LAN%20192.168.1.0%2F24%20with%20R1%20at%20.2%20and%20R2%20at%20.3.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20PC2%20on%20SW1%20F0%2F2%20at%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20HSRP%20group%201%20on%20R1%20G0%2F1%20and%20R2%20G0%2F1%20with%20the%20virtual%20address%20192.168.1.1%3A%20R1%20priority%20110%20with%20preempt%20is%20active%2C%20R2%20keeps%20the%20default%20priority%20100%20with%20preempt.%20R1%20G0%2F0%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F0%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20server%20SRV1%20on%20SW2%20F0%2F1%20at%20172.16.0.10%2C%20gateway%20172.16.0.1%20%28R3%29%2C%20running%20a%20web%20page.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20every%20interface%20with%20network%20statements.%20R2%20G0%2F1%20has%20OSPF%20cost%2010%2C%20so%20R3%20sends%20the%20return%20traffic%20through%20R1.%20The%20PCs%20must%20reach%20SRV1%20through%20R1%2C%20and%20through%20R2%20when%20R1%20G0%2F1%20is%20shut%20down.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=28-hsrp-first-hop-redundancy-bottom).
