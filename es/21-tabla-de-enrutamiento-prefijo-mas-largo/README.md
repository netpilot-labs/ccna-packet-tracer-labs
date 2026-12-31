# 21. Leer la tabla de enrutamiento: códigos, AD, métrica y coincidencia del prefijo más largo: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/21-routing-table-longest-prefix-match/) · Español · [Português](../../pt/21-tabela-de-roteamento-prefixo-mais-longo/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, R3, SW1, SW2, SW3, PC1, PC2, PC3](../../3-ip-routing/21-routing-table-longest-prefix-match/images/topology.png)

Tres routers 2911 donde un destino coincide con dos rutas: una /24 de OSPF por R2 y una /16 estática por R3. Gana el prefijo más largo, sea cual sea la distancia administrativa.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 3.1 (Tabla de enrutamiento).

**v1.1, último día de examen 2 de febrero de 2027:** 3.1 (Tabla de enrutamiento), 3.2 (Decisiones de reenvío).

## Qué aprendes

- Leer los códigos, la distancia administrativa y la métrica en `show ip route`
- Predecir qué ruta toma un paquete cuando coinciden dos rutas: gana el prefijo más largo
- Seguir un camino salto a salto con `tracert`

## Descarga

| Archivo | Qué es |
|---|---|
| [`routing-table-longest-prefix-match-start.pkt`](../../3-ip-routing/21-routing-table-longest-prefix-match/routing-table-longest-prefix-match-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`routing-table-longest-prefix-match-solution.pkt`](../../3-ip-routing/21-routing-table-longest-prefix-match/routing-table-longest-prefix-match-solution.pkt) | El laboratorio terminado |
| [`routing-table-longest-prefix-match-broken.pkt`](../../3-ip-routing/21-routing-table-longest-prefix-match/routing-table-longest-prefix-match-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20reading%20the%20routing%20table%20and%20longest%20prefix%20match.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R1%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%20with%20one%20PC%20on%20the%20switch%20F0%2F1%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%2C%20R2%20LAN%2010.1.1.0%2F24%20with%20PC2%20at%2010.1.1.10%2C%20R3%20LAN%2010.1.2.0%2F24%20with%20PC3%20at%2010.1.2.10.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20R1%20and%20R2%20run%20OSPF%20process%201%20area%200%20on%20the%2010.0.12.0%2F30%20link%20and%20their%20LANs.%20R1%20has%20the%20static%20route%2010.1.0.0%2F16%20via%2010.0.13.2%20and%20R3%20the%20static%20route%20192.168.1.0%2F24%20via%2010.0.13.1.%20PC1%20must%20reach%20PC2%20through%20R2%20and%20PC3%20through%20R3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=21-routing-table-longest-prefix-match-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona los enlaces: R1 G0/0 10.0.12.1/30 y R2 G0/0 10.0.12.2/30, R1 G0/1 10.0.13.1/30 y R3 G0/0 10.0.13.2/30.
2. Direcciona las LANs en G0/2: R1 192.168.1.1/24, R2 10.1.1.1/24, R3 10.1.2.1/24. Da a PC1 192.168.1.10, a PC2 10.1.1.10 y a PC3 10.1.2.10, cada uno con el .1 de su router como puerta de enlace.
3. Activa OSPF proceso 1 área 0 en R1 y R2 para 10.0.12.0/30 y sus LANs.
4. En R1, `ip route 10.1.0.0 255.255.0.0 10.0.13.2`. En R3, `ip route 192.168.1.0 255.255.255.0 10.0.13.1`.
5. Antes de probar, anota qué camino esperas que tome PC1 hacia 10.1.1.10 y hacia 10.1.2.10.

## Comprueba tu trabajo

1. En R1: `show ip route`. Rutas C y L para cada red conectada, O 10.1.1.0/24 [110/2] via 10.0.12.2 y S 10.1.0.0/16 [1/0] via 10.0.13.2.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/21-routing-table-longest-prefix-match/images/check-1.png)

2. En PC1, Desktop > Command Prompt: `tracert 10.1.1.10`. El segundo salto es 10.0.12.2 (R2): la /24 gana a la /16, aunque la distancia 110 de OSPF es mayor que el 1 de la ruta estática.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/21-routing-table-longest-prefix-match/images/check-2.png)

3. En PC1: `tracert 10.1.2.10`. El segundo salto es 10.0.13.2 (R3): solo la /16 coincide con 10.1.2.10.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/21-routing-table-longest-prefix-match/images/check-3.png)

## Trampas comunes del examen

- Una distancia administrativa más baja no gana a un prefijo más largo.
- Las rutas L son las direcciones propias del router como /32, no redes a las que se pueda enrutar.

<details>
<summary>Pistas</summary>

- La distancia administrativa solo desempata rutas al mismo prefijo con la misma longitud. Un prefijo más largo es otra ruta.
- En `[110/2]` el primer número es la distancia administrativa y el segundo la métrica.
- `show ip route ospf` y `show ip route static` muestran un origen a la vez.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
interface GigabitEthernet0/0
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 10.0.13.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 192.168.1.1 255.255.255.0
 no shutdown
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
ip route 10.1.0.0 255.255.0.0 10.0.13.2
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 10.1.1.1 255.255.255.0
 no shutdown
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.1.1.0 0.0.0.255 area 0
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
interface GigabitEthernet0/0
 ip address 10.0.13.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 10.1.2.1 255.255.255.0
 no shutdown
ip route 192.168.1.0 255.255.255.0 10.0.13.1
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

1. **Síntoma:** En R1, `show ip route` no tiene ruta O para 10.1.1.0/24, y `tracert 10.1.1.10` desde PC1 muestra 192.168.1.1 y luego solo `Request timed out.`: los paquetes siguen ahora la /16 hacia R3, que no tiene ruta de vuelta a PC1 hasta que corrijas la falla 2. **Corrección:** En R2, agrega `network 10.1.1.0 0.0.0.255 area 0` bajo `router ospf 1`.

   ![Síntoma 1](../../3-ip-routing/21-routing-table-longest-prefix-match/images/fault-1.png)

   ![Síntoma 1](../../3-ip-routing/21-routing-table-longest-prefix-match/images/fault-1b.png)

2. **Síntoma:** PC1 no hace ping a PC3, y R1 sí. En R3, `show ip route static` muestra 192.168.10.0/24 y ninguna ruta a 192.168.1.0/24. **Corrección:** En R3, `no ip route 192.168.10.0 255.255.255.0 10.0.13.1` y `ip route 192.168.1.0 255.255.255.0 10.0.13.1`.

   ![Síntoma 2](../../3-ip-routing/21-routing-table-longest-prefix-match/images/fault-2.png)

   ![Síntoma 2](../../3-ip-routing/21-routing-table-longest-prefix-match/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../20-proyecto-campus-vlans-hsrp-etherchannel-dhcp/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../22-rutas-estaticas-ipv4-red-host-por-defecto/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20reading%20the%20routing%20table%20and%20longest%20prefix%20match.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R1%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%20with%20one%20PC%20on%20the%20switch%20F0%2F1%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%2C%20R2%20LAN%2010.1.1.0%2F24%20with%20PC2%20at%2010.1.1.10%2C%20R3%20LAN%2010.1.2.0%2F24%20with%20PC3%20at%2010.1.2.10.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20R1%20and%20R2%20run%20OSPF%20process%201%20area%200%20on%20the%2010.0.12.0%2F30%20link%20and%20their%20LANs.%20R1%20has%20the%20static%20route%2010.1.0.0%2F16%20via%2010.0.13.2%20and%20R3%20the%20static%20route%20192.168.1.0%2F24%20via%2010.0.13.1.%20PC1%20must%20reach%20PC2%20through%20R2%20and%20PC3%20through%20R3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=21-routing-table-longest-prefix-match-bottom).
