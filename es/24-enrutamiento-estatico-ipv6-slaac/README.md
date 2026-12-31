# 24. Enrutamiento estático IPv6 y SLAAC: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/24-ipv6-static-routing-slaac/) · Español · [Português](../../pt/24-roteamento-estatico-ipv6-slaac/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, SW1, SW2, PC1, PC2, PC3, PC4](../../3-ip-routing/24-ipv6-static-routing-slaac/images/topology.png)

Dos routers 1941 enrutan IPv6 entre dos LANs con rutas estáticas, y cada PC toma su dirección y su puerta de enlace por SLAAC.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 1.4 (Direccionamiento y prefijos IPv6), 3.2 (Rutas estáticas IPv4 e IPv6).

**v1.1, último día de examen 2 de febrero de 2027:** 1.8 (Direccionamiento y prefijo IPv6), 3.3 (Rutas estáticas IPv4 e IPv6).

## Qué aprendes

- Activar el enrutamiento IPv6 y direccionar las interfaces del router con direcciones globales y link-local
- Dejar que los hosts formen su propia dirección con SLAAC
- Escribir rutas estáticas IPv6 y leer `show ipv6 route`

## Descarga

| Archivo | Qué es |
|---|---|
| [`ipv6-static-routing-slaac-start.pkt`](../../3-ip-routing/24-ipv6-static-routing-slaac/ipv6-static-routing-slaac-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ipv6-static-routing-slaac-solution.pkt`](../../3-ip-routing/24-ipv6-static-routing-slaac/ipv6-static-routing-slaac-solution.pkt) | El laboratorio terminado |
| [`ipv6-static-routing-slaac-broken.pkt`](../../3-ip-routing/24-ipv6-static-routing-slaac/ipv6-static-routing-slaac-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv6%20static%20routing%20and%20SLAAC.%20Two%201941%20routers%20R1%20and%20R2%20with%20ipv6%20unicast-routing%2C%20joined%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%202001%3Adb8%3A12%3A%3A%2F64%20%28R1%202001%3Adb8%3A12%3A%3A1%2C%20R2%202001%3Adb8%3A12%3A%3A2%29.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20with%20R1%20at%202001%3Adb8%3A1%3A%3A1.%20R2%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A2%3A%3A%2F64%20with%20R2%20at%202001%3Adb8%3A2%3A%3A1.%20Link-local%20fe80%3A%3A1%20on%20both%20R1%20interfaces%20and%20fe80%3A%3A2%20on%20both%20R2%20interfaces.%20Every%20PC%20takes%20its%20IPv6%20address%20and%20gateway%20by%20SLAAC.%20R1%20has%20the%20static%20route%202001%3Adb8%3A2%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A2%20and%20R2%20the%20static%20route%202001%3Adb8%3A1%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A1.%20Every%20PC%20must%20ping%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=24-ipv6-static-routing-slaac-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| R2 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En R1 y R2, `ipv6 unicast-routing`.
2. Direcciona el enlace: R1 G0/0 2001:db8:12::1/64 y R2 G0/0 2001:db8:12::2/64.
3. Direcciona las LANs en G0/1: R1 2001:db8:1::1/64, R2 2001:db8:2::1/64. Pon la link-local fe80::1 en las dos interfaces de R1 y fe80::2 en las dos de R2.
4. En R1, `ipv6 route 2001:db8:2::/64 2001:db8:12::2`. En R2, `ipv6 route 2001:db8:1::/64 2001:db8:12::1`.
5. En cada PC, Desktop > IP Configuration > IPv6 Configuration: Automatic. Luego haz ping de una LAN a la otra.

## Comprueba tu trabajo

1. En PC3, Desktop > Command Prompt: `ipconfig`. Una dirección IPv6 en 2001:db8:2::/64 y la puerta de enlace FE80::2.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/24-ipv6-static-routing-slaac/images/check-1.png)

2. En R1: `show ipv6 route`. S 2001:DB8:2::/64 [1/0] via 2001:DB8:12::2. El 1941 de Packet Tracer no acepta `show ipv6 route static`, así que lee la tabla completa.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/24-ipv6-static-routing-slaac/images/check-2.png)

3. En PC1: `ping` a la dirección de PC3 que da su `ipconfig`. Respuestas de PC3.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/24-ipv6-static-routing-slaac/images/check-3.png)

## Trampas comunes del examen

- El siguiente salto de una ruta estática IPv6 tiene que ser la dirección de un vecino en un enlace conectado.
- Cada router del camino necesita `ipv6 unicast-routing`, no solo el primero.

<details>
<summary>Pistas</summary>

- Sin `ipv6 unicast-routing` un router no envía Router Advertisements, así que los hosts con SLAAC no reciben prefijo ni puerta de enlace.
- La puerta de enlace de un host con SLAAC es la dirección link-local del router, no la global.
- Si un PC no muestra dirección, ponlo en Static y otra vez en Automatic.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c1900 technology-package securityk9
!
hostname R1
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:12::1/64
 no shutdown
interface GigabitEthernet0/1
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:1::1/64
 no shutdown
ipv6 route 2001:db8:2::/64 2001:db8:12::2
```

**R2**

```
license boot module c1900 technology-package securityk9
!
hostname R2
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:12::2/64
 no shutdown
interface GigabitEthernet0/1
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:2::1/64
 no shutdown
ipv6 route 2001:db8:1::/64 2001:db8:12::1
```

**SW1**

```
hostname SW1
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 no shutdown
interface FastEthernet0/1
 spanning-tree portfast
!
interface FastEthernet0/2
 spanning-tree portfast
!
interface GigabitEthernet0/1
 spanning-tree portfast
!
```

**SW2**

```
hostname SW2
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 no shutdown
interface FastEthernet0/1
 spanning-tree portfast
!
interface FastEthernet0/2
 spanning-tree portfast
!
interface GigabitEthernet0/1
 spanning-tree portfast
!
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC3 y PC4 no reciben dirección 2001:db8:2:: ni puerta de enlace, y PC1 y PC2 sí. **Corrección:** En R2, `ipv6 unicast-routing`. Luego pon PC3 y PC4 otra vez en Automatic.

   ![Síntoma 1](../../3-ip-routing/24-ipv6-static-routing-slaac/images/fault-1.png)

   ![Síntoma 1](../../3-ip-routing/24-ipv6-static-routing-slaac/images/fault-1b.png)

   ![Síntoma 1](../../3-ip-routing/24-ipv6-static-routing-slaac/images/fault-1c.png)

2. **Síntoma:** R1 hace ping a 2001:db8:12::2 pero no a 2001:db8:2::1. `show ipv6 route` en R1 muestra el siguiente salto 2001:DB8:12::3. **Corrección:** En R1, `no ipv6 route 2001:db8:2::/64 2001:db8:12::3` y `ipv6 route 2001:db8:2::/64 2001:db8:12::2`.

   ![Síntoma 2](../../3-ip-routing/24-ipv6-static-routing-slaac/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../23-ruta-estatica-flotante-enlace-de-respaldo/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../25-ospf-area-unica-punto-a-punto/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv6%20static%20routing%20and%20SLAAC.%20Two%201941%20routers%20R1%20and%20R2%20with%20ipv6%20unicast-routing%2C%20joined%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%202001%3Adb8%3A12%3A%3A%2F64%20%28R1%202001%3Adb8%3A12%3A%3A1%2C%20R2%202001%3Adb8%3A12%3A%3A2%29.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20with%20R1%20at%202001%3Adb8%3A1%3A%3A1.%20R2%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A2%3A%3A%2F64%20with%20R2%20at%202001%3Adb8%3A2%3A%3A1.%20Link-local%20fe80%3A%3A1%20on%20both%20R1%20interfaces%20and%20fe80%3A%3A2%20on%20both%20R2%20interfaces.%20Every%20PC%20takes%20its%20IPv6%20address%20and%20gateway%20by%20SLAAC.%20R1%20has%20the%20static%20route%202001%3Adb8%3A2%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A2%20and%20R2%20the%20static%20route%202001%3Adb8%3A1%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A1.%20Every%20PC%20must%20ping%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=24-ipv6-static-routing-slaac-bottom).
