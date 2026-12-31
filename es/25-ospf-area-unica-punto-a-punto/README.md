# 25. OSPF de área única: vecinos en enlaces punto a punto: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/25-ospf-single-area-point-to-point/) · Español · [Português](../../pt/25-ospf-area-unica-ponto-a-ponto/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, R3, SW1, SW3, PC1, PC3](../../3-ip-routing/25-ospf-single-area-point-to-point/images/topology.png)

Tres routers 2911 en línea con OSPF de área única, enlaces punto a punto entre ellos, router IDs fijos e interfaces LAN pasivas.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 3.3 (OSPFv2 y OSPFv3 de área única).

**v1.1, último día de examen 2 de febrero de 2027:** 3.4 (OSPFv2 de área única).

## Qué aprendes

- Activar OSPFv2 en el área 0 y fijar el router ID
- Poner los enlaces Ethernet entre routers en punto a punto para que no se elija DR
- Leer `show ip ospf neighbor` y las rutas O en `show ip route`

## Descarga

| Archivo | Qué es |
|---|---|
| [`ospf-single-area-point-to-point-start.pkt`](../../3-ip-routing/25-ospf-single-area-point-to-point/ospf-single-area-point-to-point-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ospf-single-area-point-to-point-solution.pkt`](../../3-ip-routing/25-ospf-single-area-point-to-point/ospf-single-area-point-to-point-solution.pkt) | El laboratorio terminado |
| [`ospf-single-area-point-to-point-broken.pkt`](../../3-ip-routing/25-ospf-single-area-point-to-point/ospf-single-area-point-to-point-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20single-area%20OSPF%20on%20point-to-point%20links.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%2C%20ip%20ospf%20network%20point-to-point%20on%20all%20four%20router-to-router%20interfaces%2C%20and%20the%20two%20LAN%20interfaces%20passive.%20PC1%20must%20ping%20PC3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=25-ospf-single-area-point-to-point-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona los enlaces: R1 G0/0 10.0.12.1/30 y R2 G0/0 10.0.12.2/30, R2 G0/1 10.0.23.1/30 y R3 G0/0 10.0.23.2/30.
2. Direcciona las LANs en G0/2: R1 192.168.1.1/24, R3 192.168.3.1/24. Da a PC1 192.168.1.10 y a PC3 192.168.3.10 con puerta de enlace .1.
3. En cada router, `router ospf 1` con el router ID 1.1.1.1, 2.2.2.2 o 3.3.3.3, y cada interfaz en el área 0: `ip ospf 1 area 0` en la interfaz (el archivo de la solución) o una línea `network` bajo `router ospf 1` (el archivo con fallas). Las dos formas hacen lo mismo.
4. En las cuatro interfaces entre routers, `ip ospf network point-to-point`. Pon pasivas R1 G0/2 y R3 G0/2.
5. Haz ping de PC1 a PC3.

## Comprueba tu trabajo

1. En R2: `show ip ospf neighbor`. 1.1.1.1 y 3.3.3.3 en estado FULL/ - (sin DR ni BDR en un enlace punto a punto).

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/25-ospf-single-area-point-to-point/images/check-1.png)

2. En R1: `show ip route ospf`. O 10.0.23.0/30 y O 192.168.3.0/24 via 10.0.12.2.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/25-ospf-single-area-point-to-point/images/check-2.png)

3. En PC1, Desktop > Command Prompt: `ping 192.168.3.10`. Respuestas de PC3. Los primeros pings pueden fallar mientras los routers aprenden las direcciones MAC (ARP): repite el ping.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/25-ospf-single-area-point-to-point/images/check-3.png)

## Trampas comunes del examen

- Los dos extremos de un enlace tienen que usar el mismo tipo de red, o las rutas pueden fallar aunque el vecino esté en FULL.
- Una interfaz pasiva sigue anunciando su red. Solo deja de enviar hellos.

<details>
<summary>Pistas</summary>

- Los vecinos tienen que coincidir en área, subred, temporizadores hello y dead, y tipo de red.
- `show ip ospf interface g0/0` muestra el tipo de red, los temporizadores y el área.
- Reinicia el proceso con `clear ip ospf process` después de cambiar un router ID.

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
 ip address 10.0.12.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.1.1 255.255.255.0
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/2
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
 ip address 10.0.12.2 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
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
 ip address 10.0.23.2 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.0
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 passive-interface GigabitEthernet0/2
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW3**

```
hostname SW3
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `show ip ospf neighbor` en R1 está vacío y PC1 no hace ping a PC3. `show ip ospf interface g0/0` en R2 muestra Hello 5. **Corrección:** En R2 G0/0, `no ip ospf hello-interval 5` (vuelve a 10, como en R1).

   ![Síntoma 1](../../3-ip-routing/25-ospf-single-area-point-to-point/images/fault-1.png)

   ![Síntoma 1](../../3-ip-routing/25-ospf-single-area-point-to-point/images/fault-1b.png)

   ![Síntoma 1](../../3-ip-routing/25-ospf-single-area-point-to-point/images/fault-1c.png)

2. **Síntoma:** `show ip ospf neighbor` en R3 está vacío, y R2 no muestra ningún vecino en G0/1. En R3, `show ip ospf interface g0/0` dice Area 1. **Corrección:** En R3, bajo `router ospf 1`, pon 10.0.23.0 0.0.0.3 en el área 0 en lugar del área 1.

   ![Síntoma 2](../../3-ip-routing/25-ospf-single-area-point-to-point/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../24-enrutamiento-estatico-ipv6-slaac/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../26-ospf-eleccion-dr-bdr-router-id/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20single-area%20OSPF%20on%20point-to-point%20links.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%2C%20ip%20ospf%20network%20point-to-point%20on%20all%20four%20router-to-router%20interfaces%2C%20and%20the%20two%20LAN%20interfaces%20passive.%20PC1%20must%20ping%20PC3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=25-ospf-single-area-point-to-point-bottom).
