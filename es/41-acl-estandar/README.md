# 41. ACL estándar: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/41-standard-acl/) · Español · [Português](../../pt/41-acl-padrao/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, SW1, SW2, SW3, SRV1, PC1, PC2, PC3](../../4-network-services-and-security/41-standard-acl/images/topology.png)

Una ACL estándar con nombre en R2 decide qué hosts llegan a la LAN del servidor: PC1 entra, PC2 y la segunda LAN no.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 4.6 (Listas de control de acceso IPv4).

**v1.1, último día de examen 2 de febrero de 2027:** 5.6 (Listas de control de acceso).

## Qué aprendes

- Escribir una ACL estándar con nombre, con una línea de host y una wildcard
- Colocarla cerca del destino y en la dirección correcta
- Leer los contadores de `show access-lists`

## Descarga

| Archivo | Qué es |
|---|---|
| [`standard-acl-start.pkt`](../../4-network-services-and-security/41-standard-acl/standard-acl-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`standard-acl-solution.pkt`](../../4-network-services-and-security/41-standard-acl/standard-acl-solution.pkt) | El laboratorio terminado |
| [`standard-acl-broken.pkt`](../../4-network-services-and-security/41-standard-acl/standard-acl-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20standard%20access%20lists.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20one%20server%20SRV1.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%2C%20R1%20G0%2F2%20to%20R2%20G0%2F0%2C%20and%20R2%20G0%2F1%20to%20SW3%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%20and%20SRV1%20on%20SW3%20F0%2F1.%20LAN%201%20is%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%2C%20PC1%20at%20.11%20and%20PC2%20at%20.12.%20LAN%202%20is%20192.168.2.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC3%20at%20.11.%20The%20server%20LAN%20is%20192.168.3.0%2F24%20with%20R2%20G0%2F1%20at%20.1%20and%20SRV1%20at%20.10.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20The%20link%20R1%20to%20R2%20is%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29.%20R1%20has%20a%20static%20route%20to%20192.168.3.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20On%20R2%20a%20named%20standard%20access%20list%20TO-SERVERS%20has%20two%20lines%2C%20deny%20host%20192.168.1.12%20and%20then%20permit%20192.168.1.0%200.0.0.255%2C%20and%20is%20applied%20outbound%20on%20R2%20G0%2F1.%20So%20PC1%20reaches%20SRV1%2C%20PC2%20and%20PC3%20do%20not%2C%20and%20the%20three%20PCs%20reach%20each%20other.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=41-standard-acl-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-16: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona las LAN: LAN 1 192.168.1.0/24 (R1 G0/0 .1, PC1 .11, PC2 .12), LAN 2 192.168.2.0/24 (R1 G0/1 .1, PC3 .11), LAN del servidor 192.168.3.0/24 (R2 G0/1 .1, SRV1 .10). La puerta de enlace de cada host es la dirección LAN de su router.
2. Direcciona el enlace 10.0.12.0/30: R1 G0/2 .1, R2 G0/0 .2.
3. En R1, `ip route 192.168.3.0 255.255.255.0 10.0.12.2`. En R2, `ip route 192.168.1.0 255.255.255.0 10.0.12.1` e `ip route 192.168.2.0 255.255.255.0 10.0.12.1`. Comprueba que cada PC hace ping a SRV1 antes de filtrar.
4. En R2, `ip access-list standard TO-SERVERS`, luego `deny host 192.168.1.12` y `permit 192.168.1.0 0.0.0.255`.
5. En R2 G0/1, `ip access-group TO-SERVERS out`.

## Comprueba tu trabajo

1. En PC1 y después en PC2, Desktop > Command Prompt: `ping 192.168.3.10`. PC1 recibe respuestas. PC2 recibe Destination host unreachable de 10.0.12.2.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/41-standard-acl/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/41-standard-acl/images/check-1b.png)

2. En PC3: `ping 192.168.3.10`, luego `ping 192.168.1.11`. El ping a SRV1 falla: ninguna línea permite la LAN 2. PC1 responde, porque ese tráfico nunca cruza R2.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/41-standard-acl/images/check-2.png)

3. En R2: `show access-lists`. TO-SERVERS con `deny host 192.168.1.12` primero y luego el permit de 192.168.1.0, cada línea con sus coincidencias.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/41-standard-acl/images/check-3.png)

## Trampas comunes del examen

- Toda ACL termina con un `deny any` oculto. Por eso PC3 queda bloqueado sin una línea propia.
- Una ACL estándar va cerca del destino. Cerca del origen dejaría al host sin acceso a todo.

<details>
<summary>Pistas</summary>

- Una ACL estándar solo mira la dirección de origen.
- Las líneas se leen desde arriba y decide la primera que coincide.
- Outbound en G0/1 son los paquetes que R2 envía hacia SRV1.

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
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
ip route 192.168.3.0 255.255.255.0 10.0.12.2
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
ip access-list standard TO-SERVERS
 deny host 192.168.1.12
 permit 192.168.1.0 0.0.0.255
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.3.1 255.255.255.0
 ip access-group TO-SERVERS out
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.2.0 255.255.255.0 10.0.12.1
```

**SW1**

```
hostname SW1
```

**SW2**

```
hostname SW2
```

**SW3**

```
hostname SW3
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** Ningún PC hace ping a SRV1. `show ip interface g0/1` en R2 muestra TO-SERVERS como lista de entrada (inbound). **Corrección:** En R2 G0/1, `no ip access-group TO-SERVERS in` e `ip access-group TO-SERVERS out`.

   ![Síntoma 1](../../4-network-services-and-security/41-standard-acl/images/fault-1.png)

   ![Síntoma 1](../../4-network-services-and-security/41-standard-acl/images/fault-1b.png)

2. **Síntoma:** Tras ese arreglo PC2 sigue haciendo ping a SRV1. `show access-lists` en R2 deniega el host 192.168.1.21. **Corrección:** En R2, dentro de `ip access-list standard TO-SERVERS`, `no 10` y `10 deny host 192.168.1.12`.

   ![Síntoma 2](../../4-network-services-and-security/41-standard-acl/images/fault-2.png)

   ![Síntoma 2](../../4-network-services-and-security/41-standard-acl/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../55-registros-dns-a-aaaa-cname/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../42-acl-extendida/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20standard%20access%20lists.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20one%20server%20SRV1.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%2C%20R1%20G0%2F2%20to%20R2%20G0%2F0%2C%20and%20R2%20G0%2F1%20to%20SW3%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%20and%20SRV1%20on%20SW3%20F0%2F1.%20LAN%201%20is%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%2C%20PC1%20at%20.11%20and%20PC2%20at%20.12.%20LAN%202%20is%20192.168.2.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC3%20at%20.11.%20The%20server%20LAN%20is%20192.168.3.0%2F24%20with%20R2%20G0%2F1%20at%20.1%20and%20SRV1%20at%20.10.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20The%20link%20R1%20to%20R2%20is%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29.%20R1%20has%20a%20static%20route%20to%20192.168.3.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20On%20R2%20a%20named%20standard%20access%20list%20TO-SERVERS%20has%20two%20lines%2C%20deny%20host%20192.168.1.12%20and%20then%20permit%20192.168.1.0%200.0.0.255%2C%20and%20is%20applied%20outbound%20on%20R2%20G0%2F1.%20So%20PC1%20reaches%20SRV1%2C%20PC2%20and%20PC3%20do%20not%2C%20and%20the%20three%20PCs%20reach%20each%20other.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=41-standard-acl-bottom).
