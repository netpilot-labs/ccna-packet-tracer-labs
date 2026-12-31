# 26. OSPF en una LAN compartida: elección de DR y BDR y el router ID: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/) · Español · [Português](../../pt/26-ospf-eleicao-dr-bdr-router-id/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, R3, R4, SW1, SW2, SW3, PC1, PC4](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/topology.png)

Cuatro routers 2911 comparten una LAN Ethernet, y OSPF elige un DR y un BDR por prioridad de interfaz y router ID.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 3.3 (OSPFv2 y OSPFv3 de área única).

**v1.1, último día de examen 2 de febrero de 2027:** 3.4 (OSPFv2 de área única).

## Qué aprendes

- Fijar router IDs de OSPF y prioridades de interfaz
- Predecir los roles DR, BDR y DROTHER en una LAN compartida
- Leer los estados FULL y 2WAY en `show ip ospf neighbor`

## Descarga

| Archivo | Qué es |
|---|---|
| [`ospf-dr-bdr-election-router-id-start.pkt`](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/ospf-dr-bdr-election-router-id-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ospf-dr-bdr-election-router-id-solution.pkt`](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/ospf-dr-bdr-election-router-id-solution.pkt) | El laboratorio terminado |
| [`ospf-dr-bdr-election-router-id-broken.pkt`](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/ospf-dr-bdr-election-router-id-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20DR%20and%20BDR%20election%20on%20a%20shared%20LAN.%20Four%202911%20routers%20R1%2C%20R2%2C%20R3%20and%20R4%20on%20one%202960%20switch%20SW1%3A%20R1%20G0%2F0%20to%20SW1%20F0%2F1%2C%20R2%20G0%2F0%20to%20F0%2F2%2C%20R3%20G0%2F0%20to%20F0%2F3%20and%20R4%20G0%2F0%20to%20F0%2F4%2C%20LAN%2010.0.0.0%2F24%20with%20R1%20.1%2C%20R2%20.2%2C%20R3%20.3%20and%20R4%20.4.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC1%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.1.0%2F24%20%28R1%20.1%2C%20PC1%20.10%29.%20R4%20G0%2F1%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC4%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.4.0%2F24%20%28R4%20.1%2C%20PC4%20.10%29.%20Each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%2C%203.3.3.3%20and%204.4.4.4%20set%20with%20router-id.%20OSPF%20priority%20on%20G0%2F0%3A%20R1%20100%2C%20R2%2050%2C%20R3%20the%20default%201%20and%20R4%200%2C%20so%20R1%20is%20the%20DR%20and%20R2%20the%20BDR.%20PC1%20must%20ping%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=26-ospf-dr-bdr-election-router-id-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| R4 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN compartida en G0/0: R1 10.0.0.1/24, R2 .2, R3 .3, R4 .4.
2. Direcciona las LANs en G0/1: R1 192.168.1.1/24 y R4 192.168.4.1/24. Da a PC1 192.168.1.10 y a PC4 192.168.4.10 con puerta de enlace .1.
3. En cada router, `router ospf 1` con `router-id` de 1.1.1.1 a 4.4.4.4 y todas las interfaces en el área 0.
4. En G0/0, `ip ospf priority`: R1 100, R2 50, R3 se queda en 1, R4 0.
5. Haz ping de PC1 a PC4 y luego lee la tabla de vecinos en cada router.

## Comprueba tu trabajo

1. En R3: `show ip ospf neighbor`. 1.1.1.1 FULL/DR, 2.2.2.2 FULL/BDR y 4.4.4.4 2WAY/DROTHER. Los cuatro routers arrancan a la vez al abrir el archivo, así que a veces R3 llega primero a BDR y conserva el rol, porque OSPF no tiene preempt (segunda captura). Cierra el archivo sin guardar y ábrelo otra vez para repetir la elección.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/check-1b.png)

2. En R1: `show ip ospf interface g0/0`. Router ID 1.1.1.1, State DR y Priority 100. El Backup Designated Router es 2.2.2.2, o 3.3.3.3 cuando R3 llegó primero, como en esta captura.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/check-2.png)

3. En PC1, Desktop > Command Prompt: `ping 192.168.4.10`. Respuestas de PC4.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/check-3.png)

## Trampas comunes del examen

- Un router ID más alto no le quita el rol a un DR que ya está elegido.
- Los vecinos de una LAN compartida necesitan la misma máscara de subred, o nunca llegan a ser vecinos.

<details>
<summary>Pistas</summary>

- Gana la prioridad más alta. Si hay empate, gana el router ID más alto. Con prioridad 0 un router nunca es DR ni BDR.
- La elección no tiene preempt: un DR conserva el rol hasta que cae. Usa `clear ip ospf process` en todos los routers para repetirla.
- Dos DROTHER se quedan en 2WAY entre ellos. Es normal.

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
 ip address 10.0.0.1 255.255.255.0
 ip ospf priority 100
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.255 area 0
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
 ip address 10.0.0.2 255.255.255.0
 ip ospf priority 50
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 network 10.0.0.0 0.0.0.255 area 0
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
 ip address 10.0.0.3 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 network 10.0.0.0 0.0.0.255 area 0
!
end
```

**R4**

```
license boot module c2900 technology-package securityk9
!
hostname R4
!
interface GigabitEthernet0/0
 ip address 10.0.0.4 255.255.255.0
 ip ospf priority 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.4.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 4.4.4.4
 network 10.0.0.0 0.0.0.255 area 0
 network 192.168.4.0 0.0.0.255 area 0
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

**SW3**

```
hostname SW3
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** En R3, `show ip ospf neighbor` muestra 4.4.4.4 como DR o BDR. `show ip ospf interface g0/0` en R4 muestra Priority 255. **Corrección:** En R4 G0/0, `ip ospf priority 0`, y luego `clear ip ospf process` en cada router.

   ![Síntoma 1](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/fault-1.png)

   ![Síntoma 1](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/fault-1b.png)

2. **Síntoma:** Ningún router muestra 2.2.2.2 como vecino, y `show ip ospf neighbor` en R2 está vacío. `show ip interface g0/0` en R2 muestra 10.0.0.2/25. **Corrección:** En R2 G0/0, `ip address 10.0.0.2 255.255.255.0`.

   ![Síntoma 2](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../25-ospf-area-unica-punto-a-punto/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../27-ospf-ruta-por-defecto-interfaces-pasivas/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20DR%20and%20BDR%20election%20on%20a%20shared%20LAN.%20Four%202911%20routers%20R1%2C%20R2%2C%20R3%20and%20R4%20on%20one%202960%20switch%20SW1%3A%20R1%20G0%2F0%20to%20SW1%20F0%2F1%2C%20R2%20G0%2F0%20to%20F0%2F2%2C%20R3%20G0%2F0%20to%20F0%2F3%20and%20R4%20G0%2F0%20to%20F0%2F4%2C%20LAN%2010.0.0.0%2F24%20with%20R1%20.1%2C%20R2%20.2%2C%20R3%20.3%20and%20R4%20.4.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC1%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.1.0%2F24%20%28R1%20.1%2C%20PC1%20.10%29.%20R4%20G0%2F1%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC4%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.4.0%2F24%20%28R4%20.1%2C%20PC4%20.10%29.%20Each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%2C%203.3.3.3%20and%204.4.4.4%20set%20with%20router-id.%20OSPF%20priority%20on%20G0%2F0%3A%20R1%20100%2C%20R2%2050%2C%20R3%20the%20default%201%20and%20R4%200%2C%20so%20R1%20is%20the%20DR%20and%20R2%20the%20BDR.%20PC1%20must%20ping%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=26-ospf-dr-bdr-election-router-id-bottom).
