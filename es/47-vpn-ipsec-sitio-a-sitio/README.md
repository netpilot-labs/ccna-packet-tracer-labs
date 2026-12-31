# 47. Una VPN IPsec de sitio a sitio entre dos routers: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/) · Español · [Português](../../pt/47-vpn-ipsec-site-a-site/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, ISP, R2, SW1, SW2, PC1, PC2](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/topology.png)

Dos routers 2911 crean un túnel IPsec a través de un ISP que no conoce ninguna de las LAN: PC1 llega a PC2 solo por la VPN.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐⭐ · **Tiempo:** unos 45 minutos

**CCNA 200-301 v2.0:** 4.5 (VPN IPsec).

**v1.1, último día de examen 2 de febrero de 2027:** 5.5 (VPN IPsec).

## Qué aprendes

- Hacer coincidir una política ISAKMP y una clave compartida en dos extremos
- Elegir el tráfico que se protege con una lista de acceso en espejo
- Comprobar las dos fases con `show crypto isakmp sa` y `show crypto ipsec sa`

## Descarga

| Archivo | Qué es |
|---|---|
| [`site-to-site-ipsec-vpn-start.pkt`](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/site-to-site-ipsec-vpn-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`site-to-site-ipsec-vpn-solution.pkt`](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/site-to-site-ipsec-vpn-solution.pkt) | El laboratorio terminado |
| [`site-to-site-ipsec-vpn-broken.pkt`](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/site-to-site-ipsec-vpn-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20site-to-site%20IPsec%20VPN%20between%20two%20routers.%20Three%202911%20routers%20R1%2C%20ISP%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%2C%20R1%20G0%2F1%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW2%20G0%2F1%2C%20and%20PC2%20on%20SW2%20F0%2F1.%20Site%20A%20LAN%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Site%20B%20LAN%20192.168.2.0%2F24%20with%20R2%20G0%2F0%20at%20.1%20and%20PC2%20at%20.11.%20Each%20PC%20uses%20its%20router%20as%20the%20gateway.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20R2%20G0%2F1%20is%20198.51.100.1%2F30%20and%20ISP%20G0%2F1%20is%20198.51.100.2%2F30.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20R2%20a%20default%20route%20to%20198.51.100.2.%20ISP%20has%20no%20static%20routes%2C%20so%20it%20knows%20neither%20LAN.%20No%20NAT.%20On%20R1%20and%20R2%20the%20securityk9%20license%20is%20on.%20ISAKMP%20policy%2010%3A%20encryption%20aes%20256%2C%20hash%20sha%2C%20authentication%20pre-share%2C%20group%205%2C%20lifetime%2086400.%20Pre-shared%20key%20Vpnkey123%20for%20the%20other%20router%27s%20public%20address.%20Transform%20set%20VPN-SET%20esp-aes%20256%20esp-sha-hmac.%20Access%20list%20110%20permits%20ip%20from%20the%20own%20LAN%20to%20the%20other%20LAN.%20Crypto%20map%20VPN-MAP%2010%20ipsec-isakmp%20with%20the%20other%20router%20as%20peer%2C%20transform%20set%20VPN-SET%20and%20match%20address%20110%2C%20applied%20on%20G0%2F1.%20PC1%20pings%20PC2%20through%20the%20tunnel.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=47-site-to-site-ipsec-vpn-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-16: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| ISP | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona el sitio A 192.168.1.0/24 (R1 G0/0 .1, PC1 .11) y el sitio B 192.168.2.0/24 (R2 G0/0 .1, PC2 .11), cada PC con su router como puerta de enlace.
2. Direcciona los enlaces al ISP: R1 G0/1 203.0.113.1/30 a ISP G0/0 .2, y R2 G0/1 198.51.100.1/30 a ISP G0/1 .2. Rutas por defecto: R1 a 203.0.113.2, R2 a 198.51.100.2. ISP no lleva ninguna ruta estática.
3. Si R1 o R2 rechaza `crypto isakmp`: `license boot module c2900 technology-package securityk9`, acepta, guarda y haz `reload`.
4. En R1 y R2, `crypto isakmp policy 10` con `encryption aes 256`, `hash sha`, `authentication pre-share`, `group 5` y `lifetime 86400`. Luego `crypto isakmp key Vpnkey123 address` con la dirección pública del otro router.
5. En los dos: `crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac`, y la lista de acceso 110 que permite ip desde la LAN propia a la otra LAN.
6. En los dos: `crypto map VPN-MAP 10 ipsec-isakmp` con `set peer`, `set transform-set VPN-SET` y `match address 110`. En G0/1, `crypto map VPN-MAP`.

## Comprueba tu trabajo

1. En PC1, Command Prompt: `ping 192.168.2.11`, dos o tres veces. Los primeros pings se pierden mientras sube el túnel, después PC2 responde.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/check-1.png)

2. En R1: `show crypto isakmp sa`. Una línea con 198.51.100.1 en estado QM_IDLE, ACTIVE.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/check-2.png)

3. En R1: `show crypto ipsec sa`. Paquetes encapsulados y desencapsulados, ambos mayores que cero, entre 192.168.1.0 y 192.168.2.0.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/check-3.png)

## Trampas comunes del examen

- La fase 1 (ISAKMP) debe coincidir en cifrado, hash, autenticación y grupo. El transform set es de la fase 2.
- Con PAT en la misma interfaz, el tráfico de la VPN tiene que quedar fuera de la lista de acceso de NAT.

<details>
<summary>Pistas</summary>

- El túnel empieza solo cuando hay tráfico que coincide con la lista 110: envía antes un ping.
- Las dos listas de acceso son la imagen en espejo una de la otra.
- La búsqueda de ruta va antes que el crypto map, así que cada router necesita su ruta por defecto.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
hostname R1
license boot module c2900 technology-package securityk9
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key Vpnkey123 address 198.51.100.1
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 198.51.100.1
 set transform-set VPN-SET
 match address 110
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 crypto map VPN-MAP
 no shutdown
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.2 255.255.255.252
 no shutdown
```

**R2**

```
hostname R2
license boot module c2900 technology-package securityk9
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key Vpnkey123 address 203.0.113.1
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 203.0.113.1
 set transform-set VPN-SET
 match address 110
interface GigabitEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.252
 crypto map VPN-MAP
 no shutdown
ip route 0.0.0.0 0.0.0.0 198.51.100.2
```

**SW1**

```
hostname SW1
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 switchport mode access
 no shutdown
```

**SW2**

```
hostname SW2
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 switchport mode access
 no shutdown
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC1 no hace ping a PC2 y `show crypto isakmp sa` en R1 no tiene línea QM_IDLE. `show crypto isakmp policy` muestra el grupo Diffie-Hellman 2 en R2 y el 5 en R1. **Corrección:** En R2, `crypto isakmp policy 10`, `group 5`.

   ![Síntoma 1](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/fault-1.png)

   ![Síntoma 1](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/fault-1b.png)

2. **Síntoma:** Tras ese arreglo el ping sigue fallando. `show access-lists` en R2 tiene 192.168.10.0 como destino en la lista 110. **Corrección:** En R2, `no access-list 110` y `access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255`.

   ![Síntoma 2](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../44-dhcp-snooping-servidor-intruso/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../39-proyecto-granja-de-servidores-dhcp-dns-web-ftp-correo/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20site-to-site%20IPsec%20VPN%20between%20two%20routers.%20Three%202911%20routers%20R1%2C%20ISP%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%2C%20R1%20G0%2F1%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW2%20G0%2F1%2C%20and%20PC2%20on%20SW2%20F0%2F1.%20Site%20A%20LAN%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Site%20B%20LAN%20192.168.2.0%2F24%20with%20R2%20G0%2F0%20at%20.1%20and%20PC2%20at%20.11.%20Each%20PC%20uses%20its%20router%20as%20the%20gateway.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20R2%20G0%2F1%20is%20198.51.100.1%2F30%20and%20ISP%20G0%2F1%20is%20198.51.100.2%2F30.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20R2%20a%20default%20route%20to%20198.51.100.2.%20ISP%20has%20no%20static%20routes%2C%20so%20it%20knows%20neither%20LAN.%20No%20NAT.%20On%20R1%20and%20R2%20the%20securityk9%20license%20is%20on.%20ISAKMP%20policy%2010%3A%20encryption%20aes%20256%2C%20hash%20sha%2C%20authentication%20pre-share%2C%20group%205%2C%20lifetime%2086400.%20Pre-shared%20key%20Vpnkey123%20for%20the%20other%20router%27s%20public%20address.%20Transform%20set%20VPN-SET%20esp-aes%20256%20esp-sha-hmac.%20Access%20list%20110%20permits%20ip%20from%20the%20own%20LAN%20to%20the%20other%20LAN.%20Crypto%20map%20VPN-MAP%2010%20ipsec-isakmp%20with%20the%20other%20router%20as%20peer%2C%20transform%20set%20VPN-SET%20and%20match%20address%20110%2C%20applied%20on%20G0%2F1.%20PC1%20pings%20PC2%20through%20the%20tunnel.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=47-site-to-site-ipsec-vpn-bottom).
