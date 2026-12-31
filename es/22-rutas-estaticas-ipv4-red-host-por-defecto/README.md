# 22. Rutas estáticas IPv4: rutas de red, de host y por defecto: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/22-ipv4-static-default-host-routes/) · Español · [Português](../../pt/22-rotas-estaticas-ipv4-rede-host-padrao/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, R3, SW1, SW2, SW3, SRV1, PC1, PC2](../../3-ip-routing/22-ipv4-static-default-host-routes/images/topology.png)

Tres routers 2911 en línea sin protocolo de enrutamiento: un router stub con solo una ruta por defecto, una ruta de host a un servidor y rutas de red de vuelta.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 3.2 (Rutas estáticas IPv4 e IPv6).

**v1.1, último día de examen 2 de febrero de 2027:** 3.3 (Rutas estáticas IPv4 e IPv6).

## Qué aprendes

- Escribir rutas estáticas de red, de host (/32) y por defecto
- Elegir una ruta por defecto para una red stub con una sola salida
- Leer las entradas S y S* en `show ip route`

## Descarga

| Archivo | Qué es |
|---|---|
| [`ipv4-static-default-host-routes-start.pkt`](../../3-ip-routing/22-ipv4-static-default-host-routes/ipv4-static-default-host-routes-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ipv4-static-default-host-routes-solution.pkt`](../../3-ip-routing/22-ipv4-static-default-host-routes/ipv4-static-default-host-routes-solution.pkt) | El laboratorio terminado |
| [`ipv4-static-default-host-routes-broken.pkt`](../../3-ip-routing/22-ipv4-static-default-host-routes/ipv4-static-default-host-routes-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv4%20static%20routes%3A%20network%2C%20host%20and%20default%20routes.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%20on%20SW1%20F0%2F1%2C%20R2%20LAN%20192.168.2.0%2F24%20with%20PC2%20at%20192.168.2.10%20on%20SW2%20F0%2F1%2C%20R3%20LAN%20203.0.113.0%2F24%20with%20server%20SRV1%20at%20203.0.113.10%20on%20SW3%20F0%2F1%20running%20a%20web%20page.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20host%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20No%20dynamic%20routing.%20R1%20has%20only%20a%20default%20route%20via%2010.0.12.2.%20R2%20has%20the%20network%20route%20192.168.1.0%2F24%20via%2010.0.12.1%20and%20the%20host%20route%20203.0.113.10%2F32%20via%2010.0.23.2%2C%20and%20no%20other%20route%20into%20203.0.113.0%2F24.%20R3%20has%20the%20network%20routes%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20via%2010.0.23.1.%20PC1%20and%20PC2%20must%20ping%20each%20other%20and%20open%20SRV1%27s%20web%20page.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=22-ipv4-static-default-host-routes-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona los enlaces: R1 G0/0 10.0.12.1/30 y R2 G0/0 10.0.12.2/30, R2 G0/1 10.0.23.1/30 y R3 G0/0 10.0.23.2/30.
2. Direcciona las LANs en G0/2: R1 192.168.1.1/24, R2 192.168.2.1/24, R3 203.0.113.1/24. Da a PC1 192.168.1.10, a PC2 192.168.2.10 y a SRV1 203.0.113.10, cada uno con el .1 de su router como puerta de enlace, y activa el servicio HTTP de SRV1.
3. En R1, una ruta por defecto: `ip route 0.0.0.0 0.0.0.0 10.0.12.2`.
4. En R2, la ruta de red a 192.168.1.0/24 por 10.0.12.1 y, hacia la LAN de R3, solo la ruta de host `ip route 203.0.113.10 255.255.255.255 10.0.23.2`.
5. En R3, rutas de red a 192.168.1.0/24 y 192.168.2.0/24 por 10.0.23.1. Luego haz ping y abre la página de SRV1 desde los dos PCs.

## Comprueba tu trabajo

1. En R1: `show ip route`. S* 0.0.0.0/0 [1/0] via 10.0.12.2 y Gateway of last resort is 10.0.12.2.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/22-ipv4-static-default-host-routes/images/check-1.png)

2. En R2: `show ip route static`. S 192.168.1.0/24 [1/0] via 10.0.12.1 y S 203.0.113.10/32 [1/0] via 10.0.23.2.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/22-ipv4-static-default-host-routes/images/check-2.png)

3. En PC1, Desktop > Web Browser: `http://203.0.113.10`. En PC2, Command Prompt: `ping 192.168.1.10`. Se abre la página web de SRV1, y PC1 responde a PC2. Los primeros pings pueden fallar mientras los routers aprenden las direcciones MAC (ARP): repite el ping.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/22-ipv4-static-default-host-routes/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/22-ipv4-static-default-host-routes/images/check-3b.png)

## Trampas comunes del examen

- R2 no tiene ruta a 203.0.113.1, solo a .10, así que `ping 203.0.113.1` desde R2 falla. Es la ruta de host haciendo su trabajo.
- Una ruta por defecto en un router en medio de la red puede crear un bucle de tráfico entre dos routers.

<details>
<summary>Pistas</summary>

- Una ruta de host usa la máscara 255.255.255.255.
- Una ruta estática solo sirve en un sentido: cada router del camino necesita una ruta de vuelta.
- `show ip route` muestra el gateway of last resort cuando hay una ruta por defecto en la tabla.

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
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.2
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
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
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 203.0.113.10 255.255.255.255 10.0.23.2
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
!
interface GigabitEthernet0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 203.0.113.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.23.1
ip route 192.168.2.0 255.255.255.0 10.0.23.1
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

1. **Síntoma:** PC1 hace ping a su puerta de enlace y a 10.0.12.2, pero a nada más allá de R2. En R1, `show ip route` dice Gateway of last resort is not set. **Corrección:** En R1, `ip route 0.0.0.0 0.0.0.0 10.0.12.2`.

   ![Síntoma 1](../../3-ip-routing/22-ipv4-static-default-host-routes/images/fault-1.png)

   ![Síntoma 1](../../3-ip-routing/22-ipv4-static-default-host-routes/images/fault-1b.png)

2. **Síntoma:** PC2 no hace ping ni abre 203.0.113.10. En R2, `show ip route static` muestra 203.0.113.100/32. **Corrección:** En R2, `no ip route 203.0.113.100 255.255.255.255 10.0.23.2` y `ip route 203.0.113.10 255.255.255.255 10.0.23.2`.

   ![Síntoma 2](../../3-ip-routing/22-ipv4-static-default-host-routes/images/fault-2.png)

   ![Síntoma 2](../../3-ip-routing/22-ipv4-static-default-host-routes/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../21-tabla-de-enrutamiento-prefijo-mas-largo/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../23-ruta-estatica-flotante-enlace-de-respaldo/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv4%20static%20routes%3A%20network%2C%20host%20and%20default%20routes.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%20on%20SW1%20F0%2F1%2C%20R2%20LAN%20192.168.2.0%2F24%20with%20PC2%20at%20192.168.2.10%20on%20SW2%20F0%2F1%2C%20R3%20LAN%20203.0.113.0%2F24%20with%20server%20SRV1%20at%20203.0.113.10%20on%20SW3%20F0%2F1%20running%20a%20web%20page.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20host%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20No%20dynamic%20routing.%20R1%20has%20only%20a%20default%20route%20via%2010.0.12.2.%20R2%20has%20the%20network%20route%20192.168.1.0%2F24%20via%2010.0.12.1%20and%20the%20host%20route%20203.0.113.10%2F32%20via%2010.0.23.2%2C%20and%20no%20other%20route%20into%20203.0.113.0%2F24.%20R3%20has%20the%20network%20routes%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20via%2010.0.23.1.%20PC1%20and%20PC2%20must%20ping%20each%20other%20and%20open%20SRV1%27s%20web%20page.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=22-ipv4-static-default-host-routes-bottom).
