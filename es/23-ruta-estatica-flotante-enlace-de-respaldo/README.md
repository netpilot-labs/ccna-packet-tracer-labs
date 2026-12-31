# 23. Una ruta estática flotante como enlace de respaldo: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/23-floating-static-route-backup-link/) · Español · [Português](../../pt/23-rota-estatica-flutuante-enlace-de-backup/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, SW1, SW2, PC1, PC2](../../3-ip-routing/23-floating-static-route-backup-link/images/topology.png)

Dos routers 2911 unidos por dos enlaces: las rutas estáticas usan el principal, y las rutas estáticas flotantes con distancia administrativa 10 toman el relevo cuando cae.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐⭐ · **Tiempo:** unos 25 minutos

**CCNA 200-301 v2.0:** 3.1 (Tabla de enrutamiento), 3.2 (Rutas estáticas IPv4 e IPv6).

**v1.1, último día de examen 2 de febrero de 2027:** 3.2 (Decisiones de reenvío), 3.3 (Rutas estáticas IPv4 e IPv6).

## Qué aprendes

- Crear una ruta de respaldo con una distancia administrativa más alta
- Ver que la ruta flotante entra en la tabla solo cuando sale la ruta principal
- Comprobar los dos sentidos de un camino de respaldo

## Descarga

| Archivo | Qué es |
|---|---|
| [`floating-static-route-backup-link-start.pkt`](../../3-ip-routing/23-floating-static-route-backup-link/floating-static-route-backup-link-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`floating-static-route-backup-link-solution.pkt`](../../3-ip-routing/23-floating-static-route-backup-link/floating-static-route-backup-link-solution.pkt) | El laboratorio terminado |
| [`floating-static-route-backup-link-broken.pkt`](../../3-ip-routing/23-floating-static-route-backup-link/floating-static-route-backup-link-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20floating%20static%20route%20as%20a%20backup%20link.%20Two%202911%20routers%20R1%20and%20R2%20joined%20by%20two%20links%3A%20the%20primary%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.1.0%2F30%20and%20the%20backup%20R1%20G0%2F1%20to%20R2%20G0%2F1%20on%2010.0.2.0%2F30%2C%20R1%20.1%20and%20R2%20.2%20on%20both.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20Each%20router%20has%20a%20static%20route%20to%20the%20other%20LAN%20over%20the%20primary%20link%20and%20a%20floating%20static%20route%20to%20it%20over%20the%20backup%20link%20with%20administrative%20distance%2010.%20When%20the%20primary%20link%20goes%20down%2C%20PC1%20must%20still%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=23-floating-static-route-backup-link-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona el enlace principal (G0/0) con 10.0.1.1/30 en R1 y 10.0.1.2/30 en R2, y el enlace de respaldo (G0/1) con 10.0.2.1/30 y 10.0.2.2/30.
2. Direcciona las LANs en G0/2: R1 192.168.1.1/24, R2 192.168.2.1/24. Da a PC1 192.168.1.10 y a PC2 192.168.2.10 con puerta de enlace .1.
3. En R1, `ip route 192.168.2.0 255.255.255.0 10.0.1.2` y `ip route 192.168.2.0 255.255.255.0 10.0.2.2 10`.
4. En R2, `ip route 192.168.1.0 255.255.255.0 10.0.1.1` y `ip route 192.168.1.0 255.255.255.0 10.0.2.1 10`.
5. Apaga R1 G0/0, vuelve a hacer ping de PC1 a PC2 y luego levanta otra vez G0/0.

## Comprueba tu trabajo

1. En R1: `show ip route static`. Solo S 192.168.2.0/24 [1/0] via 10.0.1.2. La ruta flotante no está en la tabla.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/23-floating-static-route-backup-link/images/check-1.png)

2. En R1: `interface g0/0` y luego `shutdown`, y otra vez `show ip route static`. S 192.168.2.0/24 [10/0] via 10.0.2.2.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/23-floating-static-route-backup-link/images/check-2.png)

3. Con G0/0 aún apagada, en PC1, Desktop > Command Prompt: `ping 192.168.2.10`. Luego `no shutdown` en R1 G0/0. Respuestas de PC2 por el enlace de respaldo. Después de `no shutdown` vuelve la ruta [1/0]. Los primeros pings pueden fallar mientras los routers aprenden las direcciones MAC (ARP): repite el ping.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/23-floating-static-route-backup-link/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/23-floating-static-route-backup-link/images/check-3b.png)

## Trampas comunes del examen

- Una ruta flotante nunca aparece en `show ip route` mientras la principal está activa. Búscala en la configuración en ejecución.
- Una ruta de respaldo en un solo router solo da tráfico en un sentido cuando falla la principal.

<details>
<summary>Pistas</summary>

- El número después del siguiente salto es la distancia administrativa. Tiene que ser mayor que la de la ruta principal.
- `show running-config | include ip route` muestra la ruta flotante aunque no esté en la tabla.
- Apagar un extremo de un enlace también tira el otro extremo, así que los dos routers cambian.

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
 description Primary to R2
 ip address 10.0.1.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 description Backup to R2
 ip address 10.0.2.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 description LAN
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
ip route 192.168.2.0 255.255.255.0 10.0.1.2
ip route 192.168.2.0 255.255.255.0 10.0.2.2 10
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
 description Primary to R1
 ip address 10.0.1.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 description Backup to R1
 ip address 10.0.2.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 description LAN
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.1.1
ip route 192.168.1.0 255.255.255.0 10.0.2.1 10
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

1. **Síntoma:** En R1, `show ip route static` muestra 192.168.2.0/24 [10/0] via 10.0.2.2 con el enlace principal activo. **Corrección:** En R1, `no ip route 192.168.2.0 255.255.255.0 10.0.1.2 250` y `ip route 192.168.2.0 255.255.255.0 10.0.1.2`.

   ![Síntoma 1](../../3-ip-routing/23-floating-static-route-backup-link/images/fault-1.png)

2. **Síntoma:** Apaga R2 G0/0: PC1 ya no hace ping a PC2, y `show ip route` en R2 no tiene ruta a 192.168.1.0/24. **Corrección:** En R2, `ip route 192.168.1.0 255.255.255.0 10.0.2.1 10`, y luego `no shutdown` en G0/0.

   ![Síntoma 2](../../3-ip-routing/23-floating-static-route-backup-link/images/fault-2.png)

   ![Síntoma 2](../../3-ip-routing/23-floating-static-route-backup-link/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../22-rutas-estaticas-ipv4-red-host-por-defecto/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../24-enrutamiento-estatico-ipv6-slaac/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20floating%20static%20route%20as%20a%20backup%20link.%20Two%202911%20routers%20R1%20and%20R2%20joined%20by%20two%20links%3A%20the%20primary%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.1.0%2F30%20and%20the%20backup%20R1%20G0%2F1%20to%20R2%20G0%2F1%20on%2010.0.2.0%2F30%2C%20R1%20.1%20and%20R2%20.2%20on%20both.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20Each%20router%20has%20a%20static%20route%20to%20the%20other%20LAN%20over%20the%20primary%20link%20and%20a%20floating%20static%20route%20to%20it%20over%20the%20backup%20link%20with%20administrative%20distance%2010.%20When%20the%20primary%20link%20goes%20down%2C%20PC1%20must%20still%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=23-floating-static-route-backup-link-bottom).
