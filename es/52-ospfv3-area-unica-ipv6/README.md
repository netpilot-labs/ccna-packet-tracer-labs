# 52. OSPFv3 en un área con IPv6: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/52-ospfv3-single-area-ipv6/) · Español · [Português](../../pt/52-ospfv3-area-unica-ipv6/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, R3, SW1, SW2, PC1, PC2](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/topology.png)

Tres routers usan OSPFv2 para IPv4 y OSPFv3 para IPv6 al mismo tiempo en el área 0, para que compares los dos línea por línea.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐⭐ · **Tiempo:** unos 40 minutos

**CCNA 200-301 v2.0:** 1.4 (Direccionamiento y prefijos IPv6), 3.3 (OSPFv2 y OSPFv3 de área única).

**v1.1, último día de examen 2 de febrero de 2027:** 1.8 (Direccionamiento y prefijo IPv6), 3.4 (OSPFv2 de área única).

## Qué aprendes

- Activar OSPFv3 en cada interfaz con `ipv6 ospf 1 area 0`
- Poner un router ID en un proceso que no tiene dirección IPv4 propia
- Leer `show ipv6 ospf neighbor` y `show ipv6 route` junto a sus versiones de IPv4

## Descarga

| Archivo | Qué es |
|---|---|
| [`ospfv3-single-area-ipv6-start.pkt`](../../3-ip-routing/52-ospfv3-single-area-ipv6/ospfv3-single-area-ipv6-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ospfv3-single-area-ipv6-solution.pkt`](../../3-ip-routing/52-ospfv3-single-area-ipv6/ospfv3-single-area-ipv6-solution.pkt) | El laboratorio terminado |
| [`ospfv3-single-area-ipv6-broken.pkt`](../../3-ip-routing/52-ospfv3-single-area-ipv6/ospfv3-single-area-ipv6-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPFv3%20on%20an%20IPv6%20network%2C%20with%20OSPFv2%20beside%20it.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3%20in%20a%20line%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F2%20to%20R3%20G0%2F1.%20Two%202960%20switches%3A%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R3%20G0%2F0%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1.%20ipv6%20unicast-routing%20on%20every%20router.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%202001%3Adb8%3A1%3A%3A1%2F64%2C%20R3%20G0%2F0%20is%20192.168.3.1%2F24%20and%202001%3Adb8%3A3%3A%3A1%2F64.%20The%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20and%202001%3Adb8%3A12%3A%3A%2F64%20with%20R1%20on%20.1%20and%20%3A%3A1%20and%20R2%20on%20.2%20and%20%3A%3A2.%20The%20R2%20to%20R3%20link%20is%2010.0.23.0%2F30%20and%202001%3Adb8%3A23%3A%3A%2F64%20with%20R2%20on%20.1%20and%20%3A%3A2%20and%20R3%20on%20.2%20and%20%3A%3A3.%20OSPFv2%20process%201%20runs%20in%20area%200%20with%20network%20statements%20under%20router%20ospf%201.%20OSPFv3%20process%201%20runs%20in%20area%200%20with%20ipv6%20ospf%201%20area%200%20on%20every%20router%20interface.%20The%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%20are%20set%20in%20both%20processes.%20PC1%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1%20and%202001%3Adb8%3A1%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A1%3A%3A1.%20PC2%20is%20192.168.3.10%20with%20the%20gateway%20192.168.3.1%20and%202001%3Adb8%3A3%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A3%3A%3A1.%20PC1%20pings%20PC2%20over%20IPv4%20and%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=52-ospfv3-single-area-ipv6-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-16: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En cada router, activa `ipv6 unicast-routing`.
2. Da direcciones a los enlaces: R1 G0/1 10.0.12.1/30 y 2001:db8:12::1/64, R2 G0/1 10.0.12.2/30 y 2001:db8:12::2/64, R2 G0/2 10.0.23.1/30 y 2001:db8:23::2/64, R3 G0/1 10.0.23.2/30 y 2001:db8:23::3/64. Activa cada interfaz.
3. Da direcciones a las LAN: R1 G0/0 192.168.1.1/24 y 2001:db8:1::1/64, R3 G0/0 192.168.3.1/24 y 2001:db8:3::1/64. Activa las dos.
4. Configura el proceso 1 de OSPFv2 con sentencias `network` en el área 0 para cada red, con los router ID 1.1.1.1, 2.2.2.2 y 3.3.3.3.
5. Crea `ipv6 router ospf 1` con los mismos router ID y añade `ipv6 ospf 1 area 0` a cada interfaz de los routers.
6. Da a PC1 192.168.1.10/24 y 2001:db8:1::10/64 con las puertas de enlace 192.168.1.1 y 2001:db8:1::1. Da a PC2 192.168.3.10/24 y 2001:db8:3::10/64 con las puertas de enlace 192.168.3.1 y 2001:db8:3::1.
7. Haz ping de PC1 a PC2 por IPv4 y después por IPv6.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ping 2001:db8:3::10`. Respuesta de PC2. El primer ping puede fallar.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/check-1.png)

2. En R2: `show ipv6 ospf neighbor`. Dos vecinos, 1.1.1.1 por G0/1 y 3.3.3.3 por G0/2, los dos en FULL.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/check-2.png)

3. En R1: `show ipv6 route`. Una ruta O a 2001:DB8:3::/64, con un siguiente salto que empieza por FE80.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/check-3.png)

## Trampas comunes del examen

- El router ID de OSPFv3 sigue siendo un número de 32 bits escrito como una dirección IPv4, también en un router que solo usa IPv6.
- OSPFv2 y OSPFv3 son dos procesos: un vecino en uno no dice nada del otro.

<details>
<summary>Pistas</summary>

- OSPFv3 no tiene comando `network`: cada interfaz entra con su propia línea `ipv6 ospf`.
- Los vecinos de OSPFv3 hablan desde sus direcciones link-local, por eso el siguiente salto es una dirección FE80.
- Si IPv4 funciona e IPv6 no, compara primero `show ip ospf neighbor` con `show ipv6 ospf neighbor`.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 ipv6 address 2001:db8:1::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 ipv6 address 2001:db8:12::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 1.1.1.1
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
ipv6 unicast-routing
!
interface GigabitEthernet0/1
 ip address 10.0.12.2 255.255.255.252
 ipv6 address 2001:db8:12::2/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.23.1 255.255.255.252
 ipv6 address 2001:db8:23::2/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 2.2.2.2
!
end
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 ip address 192.168.3.1 255.255.255.0
 ipv6 address 2001:db8:3::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.2 255.255.255.252
 ipv6 address 2001:db8:23::3/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 network 192.168.3.0 0.0.0.255 area 0
 network 10.0.23.0 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 3.3.3.3
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW2**

```
hostname SW2
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC1 hace ping a PC2 por IPv4 pero no por IPv6. En R2, `show ip ospf neighbor` muestra R1 y R3, y `show ipv6 ospf neighbor` solo muestra R1. **Corrección:** En R2 G0/2, `no ipv6 ospf hello-interval 5`, para que los dos extremos usen 10 segundos.

   ![Síntoma 1](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/fault-1.png)

   ![Síntoma 1](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/fault-1b.png)

2. **Síntoma:** Después de esa corrección IPv6 sigue fallando. En R3, `show ipv6 route` no tiene 2001:DB8:1::/64. **Corrección:** En R1 G0/0, `ipv6 ospf 1 area 0`.

   ![Síntoma 2](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../27-ospf-ruta-por-defecto-interfaces-pasivas/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../28-hsrp-redundancia-de-primer-salto/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPFv3%20on%20an%20IPv6%20network%2C%20with%20OSPFv2%20beside%20it.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3%20in%20a%20line%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F2%20to%20R3%20G0%2F1.%20Two%202960%20switches%3A%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R3%20G0%2F0%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1.%20ipv6%20unicast-routing%20on%20every%20router.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%202001%3Adb8%3A1%3A%3A1%2F64%2C%20R3%20G0%2F0%20is%20192.168.3.1%2F24%20and%202001%3Adb8%3A3%3A%3A1%2F64.%20The%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20and%202001%3Adb8%3A12%3A%3A%2F64%20with%20R1%20on%20.1%20and%20%3A%3A1%20and%20R2%20on%20.2%20and%20%3A%3A2.%20The%20R2%20to%20R3%20link%20is%2010.0.23.0%2F30%20and%202001%3Adb8%3A23%3A%3A%2F64%20with%20R2%20on%20.1%20and%20%3A%3A2%20and%20R3%20on%20.2%20and%20%3A%3A3.%20OSPFv2%20process%201%20runs%20in%20area%200%20with%20network%20statements%20under%20router%20ospf%201.%20OSPFv3%20process%201%20runs%20in%20area%200%20with%20ipv6%20ospf%201%20area%200%20on%20every%20router%20interface.%20The%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%20are%20set%20in%20both%20processes.%20PC1%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1%20and%202001%3Adb8%3A1%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A1%3A%3A1.%20PC2%20is%20192.168.3.10%20with%20the%20gateway%20192.168.3.1%20and%202001%3Adb8%3A3%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A3%3A%3A1.%20PC1%20pings%20PC2%20over%20IPv4%20and%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=52-ospfv3-single-area-ipv6-bottom).
