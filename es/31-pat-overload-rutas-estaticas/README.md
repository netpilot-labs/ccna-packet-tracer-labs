# 31. PAT (NAT overload) hacia internet: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/31-pat-overload-static-routing/) · Español · [Português](../../pt/31-pat-overload-rotas-estaticas/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, ISP, SW1, SW2, SRV-WEB, PC1, PC2, PC3](../../4-network-services-and-security/31-pat-overload-static-routing/images/topology.png)

Dos LANs, una de ellas detrás de un segundo router, comparten la única dirección pública de R1 para abrir un servidor web del lado de internet.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 3.2 (Rutas estáticas IPv4 e IPv6), 4.3 (NAT y PAT).

**v1.1, último día de examen 2 de febrero de 2027:** 3.3 (Rutas estáticas IPv4 e IPv6), 4.1 (NAT).

## Qué aprendes

- Traducir muchos hosts privados a una dirección pública con PAT
- Unir una LAN detrás de un segundo router con rutas estáticas y por defecto
- Distinguir una falla de NAT de una falla de enrutamiento

## Descarga

| Archivo | Qué es |
|---|---|
| [`pat-overload-static-routing-start.pkt`](../../4-network-services-and-security/31-pat-overload-static-routing/pat-overload-static-routing-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`pat-overload-static-routing-solution.pkt`](../../4-network-services-and-security/31-pat-overload-static-routing/pat-overload-static-routing-solution.pkt) | El laboratorio terminado |
| [`pat-overload-static-routing-broken.pkt`](../../4-network-services-and-security/31-pat-overload-static-routing/pat-overload-static-routing-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20PAT%20%28NAT%20overload%29%20with%20static%20routing.%20Three%202911%20routers%20R1%2C%20R2%20and%20ISP%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20a%20server%20SRV-WEB.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20PC1%20is%20192.168.1.11%20and%20PC2%20is%20192.168.1.12%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F2%20is%2010.0.0.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.0.2%2F30.%20R2%20G0%2F1%20is%20192.168.2.1%2F24%20and%20PC3%20is%20192.168.2.11%20with%20the%20gateway%20192.168.2.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20a%20static%20route%20to%20192.168.2.0%2F24%20through%2010.0.0.2.%20R2%20has%20a%20default%20route%20to%2010.0.0.1.%20ISP%20has%20no%20route%20to%20any%20private%20network.%20On%20R1%2C%20PAT%20overloads%20the%20G0%2F1%20address%20for%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%20and%20192.168.2.0%200.0.0.255.%20G0%2F0%20and%20G0%2F2%20are%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Every%20PC%20must%20open%20the%20web%20page%20of%20SRV-WEB.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=31-pat-overload-static-routing-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| ISP | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN 1, 192.168.1.0/24: R1 G0/0 .1, PC1 .11 y PC2 .12, puerta de enlace 192.168.1.1. Direcciona la LAN 2, 192.168.2.0/24: R2 G0/1 .1 y PC3 .11, puerta de enlace 192.168.2.1.
2. Direcciona los enlaces: R1 G0/2 10.0.0.1/30 a R2 G0/0 10.0.0.2/30, y R1 G0/1 203.0.113.1/30 a ISP G0/0 203.0.113.2/30. ISP G0/1 es 198.51.100.1/24 y SRV-WEB 198.51.100.10, puerta de enlace 198.51.100.1.
3. En R1, `ip route 0.0.0.0 0.0.0.0 203.0.113.2` e `ip route 192.168.2.0 255.255.255.0 10.0.0.2`. En R2, `ip route 0.0.0.0 0.0.0.0 10.0.0.1`. ISP no lleva ruta a las redes privadas.
4. En R1, `access-list 1 permit 192.168.1.0 0.0.0.255` y `access-list 1 permit 192.168.2.0 0.0.0.255`.
5. En R1, `ip nat inside` en G0/0 y G0/2, `ip nat outside` en G0/1, e `ip nat inside source list 1 interface g0/1 overload`.

## Comprueba tu trabajo

1. En PC1 y PC3, Desktop > Web Browser: `http://198.51.100.10`. La página de SRV-WEB se abre en los dos.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/31-pat-overload-static-routing/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/31-pat-overload-static-routing/images/check-1b.png)

2. Justo después, en R1: `show ip nat translations`. Entradas TCP de 192.168.1.11 y 192.168.2.11, las dos con la dirección inside global 203.0.113.1 y la dirección externa 198.51.100.10:80.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/31-pat-overload-static-routing/images/check-2.png)

3. En R1: `show ip route static`. S 192.168.2.0/24 [1/0] via 10.0.0.2 y S* 0.0.0.0/0 [1/0] via 203.0.113.2.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/31-pat-overload-static-routing/images/check-3.png)

## Trampas comunes del examen

- Sin `overload`, solo un host interno a la vez podría usar la única dirección pública.
- Una lista de acceso para NAT elige qué se traduce. No bloquea nada.

<details>
<summary>Pistas</summary>

- PAT distingue a los hosts por el número de puerto.
- Una LAN detrás de otro router necesita su propia línea en la lista de acceso e `ip nat inside` en el enlace hacia ella.
- Prueba primero de LAN a LAN y luego el lado de internet.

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
 ip nat inside
 no shutdown
!
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
 no shutdown
!
ip nat inside source list 1 interface GigabitEthernet0/1 overload
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
ip route 192.168.2.0 255.255.255.0 10.0.0.2
!
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.2.0 0.0.0.255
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
 ip address 10.0.0.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.0.1
!
end
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
!
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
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

1. **Síntoma:** PC1 y PC2 no abren 198.51.100.10, y R1 sí le hace ping. `show access-lists` en R1 muestra la wildcard 0.0.0.7, que termina en 192.168.1.7. **Corrección:** En R1, quita esa línea y agrega `access-list 1 permit 192.168.1.0 0.0.0.255`.

   ![Síntoma 1](../../4-network-services-and-security/31-pat-overload-static-routing/images/fault-1.png)

   ![Síntoma 1](../../4-network-services-and-security/31-pat-overload-static-routing/images/fault-1b.png)

2. **Síntoma:** PC3 no hace ping a 192.168.1.1, aunque sí a R2. En R1, `show ip route static` lista 192.168.20.0/24 y ninguna ruta a 192.168.2.0/24. **Corrección:** En R1, `no ip route 192.168.20.0 255.255.255.0 10.0.0.2` e `ip route 192.168.2.0 255.255.255.0 10.0.0.2`.

   ![Síntoma 2](../../4-network-services-and-security/31-pat-overload-static-routing/images/fault-2.png)

   ![Síntoma 2](../../4-network-services-and-security/31-pat-overload-static-routing/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../30-nat-estatico-y-pool-nat/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../35-servidores-dns-web-y-correo/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20PAT%20%28NAT%20overload%29%20with%20static%20routing.%20Three%202911%20routers%20R1%2C%20R2%20and%20ISP%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20a%20server%20SRV-WEB.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20PC1%20is%20192.168.1.11%20and%20PC2%20is%20192.168.1.12%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F2%20is%2010.0.0.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.0.2%2F30.%20R2%20G0%2F1%20is%20192.168.2.1%2F24%20and%20PC3%20is%20192.168.2.11%20with%20the%20gateway%20192.168.2.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20a%20static%20route%20to%20192.168.2.0%2F24%20through%2010.0.0.2.%20R2%20has%20a%20default%20route%20to%2010.0.0.1.%20ISP%20has%20no%20route%20to%20any%20private%20network.%20On%20R1%2C%20PAT%20overloads%20the%20G0%2F1%20address%20for%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%20and%20192.168.2.0%200.0.0.255.%20G0%2F0%20and%20G0%2F2%20are%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Every%20PC%20must%20open%20the%20web%20page%20of%20SRV-WEB.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=31-pat-overload-static-routing-bottom).
