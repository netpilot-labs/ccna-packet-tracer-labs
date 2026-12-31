# 14. CDP y LLDP: mapea una red que no ves: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/) · Español · [Português](../../pt/14-cdp-lldp-descoberta-de-vizinhos/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, SW1, SW2, PC1](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/topology.png)

Dos routers, dos switches y un PC en una subred, mapeados desde la línea de comandos con CDP y LLDP.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐ · **Tiempo:** unos 20 minutos

**CCNA 200-301 v2.0:** 2.3 (CDP y LLDP frente a la documentación).

**v1.1, último día de examen 2 de febrero de 2027:** 2.3 (CDP y LLDP).

## Qué aprendes

- Leer `show cdp neighbors` y `show cdp neighbors detail` para dibujar una topología
- Activar LLDP y leer `show lldp neighbors`
- Apagar CDP en un equipo o en un solo puerto y ver qué desaparece

## Descarga

| Archivo | Qué es |
|---|---|
| [`cdp-lldp-neighbor-discovery-start.pkt`](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/cdp-lldp-neighbor-discovery-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`cdp-lldp-neighbor-discovery-solution.pkt`](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/cdp-lldp-neighbor-discovery-solution.pkt) | El laboratorio terminado |
| [`cdp-lldp-neighbor-discovery-broken.pkt`](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/cdp-lldp-neighbor-discovery-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20CDP%20and%20LLDP%20neighbor%20discovery%20lab.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%20and%20one%20PC%20PC1%2C%20all%20in%20192.168.1.0%2F24.%20R1%20G0%2F0%20%28192.168.1.1%29%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20R2%20G0%2F0%20%28192.168.1.2%29%20to%20SW2%20F0%2F24%2C%20PC1%20%28192.168.1.100%2C%20gateway%20192.168.1.1%29%20on%20SW1%20F0%2F1.%20SW1%20interface%20Vlan1%20192.168.1.11%20and%20SW2%20interface%20Vlan1%20192.168.1.12.%20CDP%20runs%20on%20every%20device%20and%20lldp%20run%20is%20set%20on%20R1%2C%20R2%2C%20SW1%20and%20SW2.%20PC1%20must%20ping%20every%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=14-cdp-lldp-neighbor-discovery-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Cablea y direcciona los equipos: R1 G0/0 192.168.1.1, R2 G0/0 192.168.1.2, SW1 Vlan1 .11, SW2 Vlan1 .12, PC1 .100 con puerta de enlace .1.
2. Deja CDP activo en todo (viene activo por defecto).
3. Ejecuta `lldp run` en R1, R2, SW1 y SW2.
4. Sin mirar el área de trabajo, dibuja la topología con `show cdp neighbors` en SW1 y SW2.
5. Encuentra la dirección de R2 desde SW2 con `show cdp neighbors detail`.

## Comprueba tu trabajo

1. En SW1: `show cdp neighbors`. R1 en Gig 0/1 (puerto Gig 0/0) y SW2 en Gig 0/2 (puerto Gig 0/1).

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/check-1.png)

2. En SW2: `show cdp neighbors detail`. R2 en Fas 0/24 con la dirección IP 192.168.1.2 y su versión de IOS.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/check-2.png)

3. En R1: `show lldp neighbors`. SW1 en Gig0/0 con su puerto Gig0/1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/check-3.png)

## Trampas comunes del examen

- `no cdp run` apaga CDP en todo el equipo, `no cdp enable` en una interfaz.
- Un PC no envía CDP, así que nunca aparece en la lista de vecinos de un switch.

<details>
<summary>Pistas</summary>

- CDP y LLDP solo ven equipos conectados directamente. SW1 nunca muestra a R2.
- `show cdp neighbors` da primero el puerto local y al final el puerto del vecino.
- Los vecinos pueden tardar hasta un minuto en aparecer después de un cambio.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
cdp run
lldp run
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
cdp run
lldp run
interface GigabitEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
```

**SW1**

```
hostname SW1
cdp run
lldp run
interface Vlan1
 ip address 192.168.1.11 255.255.255.0
 no shutdown
ip default-gateway 192.168.1.1
```

**SW2**

```
hostname SW2
cdp run
lldp run
interface Vlan1
 ip address 192.168.1.12 255.255.255.0
 no shutdown
ip default-gateway 192.168.1.1
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `show cdp neighbors` en SW2 no muestra a R2, aunque R2 responde al ping. **Corrección:** En R2, `cdp run`.

   ![Síntoma 1](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/fault-1.png)

2. **Síntoma:** SW1 y SW2 no se ven en `show cdp neighbors`, aunque PC1 hace ping a SW2. **Corrección:** En SW1 G0/2, `cdp enable`.

   ![Síntoma 2](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/fault-2.png)

   ![Síntoma 2](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/fault-2b.png)

3. **Síntoma:** `show lldp neighbors` en SW1 muestra SW2 pero no R1. **Corrección:** En R1, `lldp run`.

   ![Síntoma 3](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/fault-3.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../13-enrutamiento-inter-vlan-switch-capa-3-svi/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../15-rapid-pvst-puente-raiz-portfast-bpdu-guard/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20CDP%20and%20LLDP%20neighbor%20discovery%20lab.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%20and%20one%20PC%20PC1%2C%20all%20in%20192.168.1.0%2F24.%20R1%20G0%2F0%20%28192.168.1.1%29%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20R2%20G0%2F0%20%28192.168.1.2%29%20to%20SW2%20F0%2F24%2C%20PC1%20%28192.168.1.100%2C%20gateway%20192.168.1.1%29%20on%20SW1%20F0%2F1.%20SW1%20interface%20Vlan1%20192.168.1.11%20and%20SW2%20interface%20Vlan1%20192.168.1.12.%20CDP%20runs%20on%20every%20device%20and%20lldp%20run%20is%20set%20on%20R1%2C%20R2%2C%20SW1%20and%20SW2.%20PC1%20must%20ping%20every%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=14-cdp-lldp-neighbor-discovery-bottom).
