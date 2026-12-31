# 27. OSPF: una ruta por defecto, interfaces pasivas y costo: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/27-ospf-default-route-passive-interfaces/) · Español · [Português](../../pt/27-ospf-rota-padrao-interfaces-passivas/)

![Espacio de trabajo de Packet Tracer del laboratorio: ISP, R1, R2, R3, SW2, SW3, PC2, PC3](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/topology.png)

Un router de borde pasa a OSPF su ruta por defecto hacia el ISP, las interfaces LAN son pasivas y un costo de interfaz manda el tráfico de un router por el camino largo.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 3.1 (Tabla de enrutamiento), 3.3 (OSPFv2 y OSPFv3 de área única).

**v1.1, último día de examen 2 de febrero de 2027:** 3.1 (Tabla de enrutamiento), 3.4 (OSPFv2 de área única).

## Qué aprendes

- Anunciar una ruta por defecto en OSPF con `default-information originate`
- Cortar los hellos de OSPF en las interfaces LAN con `passive-interface`
- Cambiar el camino que elige OSPF con `ip ospf cost`

## Descarga

| Archivo | Qué es |
|---|---|
| [`ospf-default-route-passive-interfaces-start.pkt`](../../3-ip-routing/27-ospf-default-route-passive-interfaces/ospf-default-route-passive-interfaces-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ospf-default-route-passive-interfaces-solution.pkt`](../../3-ip-routing/27-ospf-default-route-passive-interfaces/ospf-default-route-passive-interfaces-solution.pkt) | El laboratorio terminado |
| [`ospf-default-route-passive-interfaces-broken.pkt`](../../3-ip-routing/27-ospf-default-route-passive-interfaces/ospf-default-route-passive-interfaces-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20with%20a%20default%20route%2C%20passive%20interfaces%20and%20cost.%20Four%202911%20routers%20ISP%2C%20R1%2C%20R2%20and%20R3.%20ISP%20G0%2F0%20to%20R1%20G0%2F0%20on%20203.0.113.0%2F30%20%28ISP%20.1%2C%20R1%20.2%29.%20ISP%20has%20Loopback0%208.8.8.8%2F32%20and%20the%20static%20route%20192.168.0.0%2F16%20via%20203.0.113.2.%20R1%20G0%2F1%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%2C%20R1%20G0%2F2%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20their%2010.0.x.x%20links%20and%20LANs%20but%20not%20toward%20the%20ISP%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3.%20R1%20has%20a%20static%20default%20route%20via%20203.0.113.1%20and%20advertises%20it%20into%20OSPF%20with%20default-information%20originate.%20R2%20G0%2F2%20and%20R3%20G0%2F2%20are%20passive%20interfaces.%20R2%20G0%2F0%20has%20OSPF%20cost%20100%2C%20so%20R2%20reaches%20R1%20through%20R3.%20PC2%20and%20PC3%20must%20ping%208.8.8.8.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=27-ospf-default-route-passive-interfaces-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP | 2911 | Router |
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona ISP G0/0 203.0.113.1/30 y R1 G0/0 203.0.113.2/30. En ISP, Loopback0 8.8.8.8/32 e `ip route 192.168.0.0 255.255.0.0 203.0.113.2`.
2. Direcciona el triángulo: R1 G0/1 10.0.12.1/30 a R2 G0/0 .2, R1 G0/2 10.0.13.1/30 a R3 G0/0 .2, R2 G0/1 10.0.23.1/30 a R3 G0/1 .2. R2 G0/2 192.168.2.1/24 y R3 G0/2 192.168.3.1/24. PC2 192.168.2.10 y PC3 192.168.3.10, puerta de enlace .1.
3. Activa OSPF proceso 1 área 0 en R1, R2 y R3 (router IDs 1.1.1.1, 2.2.2.2, 3.3.3.3) para sus enlaces 10.0.x.x y sus LANs, no para el enlace al ISP.
4. En R1, `ip route 0.0.0.0 0.0.0.0 203.0.113.1` y `default-information originate`. En R2 y R3, `passive-interface g0/2`.
5. En R2 G0/0, `ip ospf cost 100`. Haz ping a 8.8.8.8 desde los dos PCs.

## Comprueba tu trabajo

1. En R2: `show ip route`. O*E2 0.0.0.0/0 via 10.0.23.2 (por R3, no por el enlace directo a R1) y Gateway of last resort 10.0.23.2.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/check-1.png)

2. En R2: `show ip protocols`. Passive Interface(s): GigabitEthernet0/2, y los vecinos 1.1.1.1 y 3.3.3.3 en Routing Information Sources.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/check-2.png)

3. En PC2, Desktop > Command Prompt: `ping 8.8.8.8`. En PC3: `ping 8.8.8.8`. Respuestas de 8.8.8.8 en los dos.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/check-3b.png)

## Trampas comunes del examen

- Una interfaz pasiva en un enlace entre routers corta esa adyacencia sin avisar.
- La ruta por defecto llega como ruta externa, O*E2, no como O.

<details>
<summary>Pistas</summary>

- `default-information originate` solo anuncia una ruta por defecto que el router ya tiene en su tabla.
- El costo de OSPF se fija por interfaz, en el lado que envía el tráfico.
- `show ip ospf interface brief` muestra el costo y el número de vecinos de cada interfaz.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
!
interface Loopback0
 ip address 8.8.8.8 255.255.255.255
!
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
!
ip route 192.168.0.0 255.255.0.0 203.0.113.2
!
end
```

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.13.1 255.255.255.252
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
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
 ip ospf cost 100
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 passive-interface GigabitEthernet0/2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.2.0 0.0.0.255 area 0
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
 ip address 192.168.3.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 passive-interface GigabitEthernet0/2
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.255 area 0
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW3**

```
hostname SW3
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC2 y PC3 no hacen ping a 8.8.8.8, y R2 y R3 muestran Gateway of last resort is not set, aunque todas las LANs se alcanzan entre sí. **Corrección:** En R1, bajo `router ospf 1`, `default-information originate`.

   ![Síntoma 1](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/fault-1.png)

   ![Síntoma 1](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/fault-1b.png)

2. **Síntoma:** `show ip ospf neighbor` en R3 muestra solo 1.1.1.1, y R2 envía el tráfico para 192.168.3.0/24 por R1. `show ip protocols` en R3 muestra GigabitEthernet0/1 como pasiva. **Corrección:** En R3, bajo `router ospf 1`, `no passive-interface g0/1` y `passive-interface g0/2`.

   ![Síntoma 2](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/fault-2.png)

   ![Síntoma 2](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../26-ospf-eleccion-dr-bdr-router-id/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../52-ospfv3-area-unica-ipv6/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20with%20a%20default%20route%2C%20passive%20interfaces%20and%20cost.%20Four%202911%20routers%20ISP%2C%20R1%2C%20R2%20and%20R3.%20ISP%20G0%2F0%20to%20R1%20G0%2F0%20on%20203.0.113.0%2F30%20%28ISP%20.1%2C%20R1%20.2%29.%20ISP%20has%20Loopback0%208.8.8.8%2F32%20and%20the%20static%20route%20192.168.0.0%2F16%20via%20203.0.113.2.%20R1%20G0%2F1%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%2C%20R1%20G0%2F2%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20their%2010.0.x.x%20links%20and%20LANs%20but%20not%20toward%20the%20ISP%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3.%20R1%20has%20a%20static%20default%20route%20via%20203.0.113.1%20and%20advertises%20it%20into%20OSPF%20with%20default-information%20originate.%20R2%20G0%2F2%20and%20R3%20G0%2F2%20are%20passive%20interfaces.%20R2%20G0%2F0%20has%20OSPF%20cost%20100%2C%20so%20R2%20reaches%20R1%20through%20R3.%20PC2%20and%20PC3%20must%20ping%208.8.8.8.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=27-ospf-default-route-passive-interfaces-bottom).
