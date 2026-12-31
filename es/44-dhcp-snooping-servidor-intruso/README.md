# 44. DHCP snooping contra un servidor DHCP intruso: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/44-dhcp-snooping/) · Español · [Português](../../pt/44-dhcp-snooping-servidor-intruso/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SW2, SRV-ROGUE, PC1, PC2, PC3, PC4](../../4-network-services-and-security/44-dhcp-snooping/images/topology.png)

Un servidor intruso en la LAN se ofrece como puerta de enlace. DHCP snooping en dos switches 2960 deja pasar solo las ofertas del router real.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 4.7.a (DHCP snooping).

**v1.1, último día de examen 2 de febrero de 2027:** 5.7 (Seguridad de capa 2).

## Qué aprendes

- Activar DHCP snooping en una VLAN y elegir los puertos de confianza
- Leer la tabla de bindings que el switch crea con las concesiones reales
- Reconocer un host que tomó su dirección de un servidor intruso

## Descarga

| Archivo | Qué es |
|---|---|
| [`dhcp-snooping-start.pkt`](../../4-network-services-and-security/44-dhcp-snooping/dhcp-snooping-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`dhcp-snooping-solution.pkt`](../../4-network-services-and-security/44-dhcp-snooping/dhcp-snooping-solution.pkt) | El laboratorio terminado |
| [`dhcp-snooping-broken.pkt`](../../4-network-services-and-security/44-dhcp-snooping/dhcp-snooping-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DHCP%20snooping%20against%20a%20rogue%20DHCP%20server.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20four%20PCs%20PC1%20to%20PC4%20and%20one%20server%20SRV-ROGUE.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%2C%20PC4%20on%20SW2%20F0%2F2%20and%20SRV-ROGUE%20on%20SW2%20F0%2F10.%20Everything%20is%20in%20VLAN%2010%20LAN%2C%20192.168.10.0%2F24%3A%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%20is%20an%20802.1Q%20trunk%20that%20allows%20VLAN%2010%2C%20every%20other%20used%20switch%20port%20is%20an%20access%20port%20in%20VLAN%2010.%20R1%20G0%2F0%20is%20192.168.10.1%20and%20R1%20is%20the%20real%20DHCP%20server%3A%20pool%20LAN10%2C%20network%20192.168.10.0%2F24%2C%20gateway%20192.168.10.1%2C%20DNS%208.8.8.8%2C%20and%20192.168.10.1%20to%20192.168.10.99%20excluded.%20SRV-ROGUE%20at%20192.168.10.66%20runs%20a%20DHCP%20pool%20for%20192.168.10.0%2F24%20that%20starts%20at%20192.168.10.200%20and%20hands%20out%20itself%2C%20192.168.10.66%2C%20as%20the%20gateway%20and%20DNS%20server.%20The%20four%20PCs%20use%20DHCP.%20On%20SW1%20and%20SW2%3A%20ip%20dhcp%20snooping%2C%20ip%20dhcp%20snooping%20vlan%2010%20and%20no%20ip%20dhcp%20snooping%20information%20option.%20Trusted%20ports%3A%20SW1%20G0%2F1%20and%20SW2%20G0%2F1%20only.%20The%20PC%20ports%20and%20SW2%20F0%2F10%20stay%20untrusted%20with%20ip%20dhcp%20snooping%20limit%20rate%2010.%20Every%20PC%20gets%20its%20address%20from%20R1%2C%20never%20from%20SRV-ROGUE.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=44-dhcp-snooping-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV-ROGUE | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En SW1 y SW2, crea la VLAN 10 LAN y pon en ella todos los puertos usados como puertos de acceso, menos SW1 G0/2 a SW2 G0/1, un trunk 802.1Q que permite la VLAN 10.
2. Da a R1 G0/0 192.168.10.1/24. En R1: `ip dhcp excluded-address 192.168.10.1 192.168.10.99` y el pool LAN10 con la red 192.168.10.0/24, puerta de enlace 192.168.10.1 y DNS 8.8.8.8.
3. Da a SRV-ROGUE 192.168.10.66/24 y un pool DHCP que empieza en 192.168.10.200 con él mismo, 192.168.10.66, como puerta de enlace y servidor DNS.
4. En SW1 y SW2: `ip dhcp snooping`, `ip dhcp snooping vlan 10` y `no ip dhcp snooping information option`.
5. `ip dhcp snooping trust` solo en SW1 G0/1 y SW2 G0/1. `ip dhcp snooping limit rate 10` en los puertos de los PCs y en SW2 F0/10.
6. Pon PC1 a PC4 en DHCP, o en Static y de nuevo en DHCP si ya tienen una dirección.

## Comprueba tu trabajo

1. En PC1 y PC3, Desktop > Command Prompt: `ipconfig /all`. Cada uno tiene una dirección 192.168.10.x desde .100, puerta de enlace 192.168.10.1 y servidor DHCP 192.168.10.1.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/44-dhcp-snooping/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/44-dhcp-snooping/images/check-1b.png)

2. En SW2: `show ip dhcp snooping binding`. PC3 en FastEthernet0/1 y PC4 en FastEthernet0/2, cada uno con su dirección MAC, su dirección IP y la VLAN 10.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/44-dhcp-snooping/images/check-2.png)

3. En SW1: `show ip dhcp snooping`. Snooping está activo en la VLAN 10, la inserción de la opción 82 está desactivada y GigabitEthernet0/1 es el puerto de confianza.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/44-dhcp-snooping/images/check-3.png)

## Trampas comunes del examen

- `ip dhcp snooping` solo no hace nada: también necesita `ip dhcp snooping vlan`.
- Con snooping activo, todo puerto carece de confianza hasta que digas lo contrario, también el uplink.

<details>
<summary>Pistas</summary>

- La confianza sigue el camino al servidor real: en cada switch, el puerto hacia R1.
- Las ofertas y confirmaciones que entran por un puerto sin confianza se descartan.
- Un binding aparece solo con una concesión tomada después de activar snooping.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip dhcp excluded-address 192.168.10.1 192.168.10.99
!
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
!
vlan 10
 name LAN
!
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
!
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping trust
 no shutdown
!
interface GigabitEthernet0/2
 switchport mode trunk
 switchport trunk allowed vlan 10
 no shutdown
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
end
```

**SW2**

```
hostname SW2
!
vlan 10
 name LAN
!
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10
 ip dhcp snooping trust
 no shutdown
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
interface FastEthernet0/10
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC1 y PC2 no reciben concesión y quedan en 169.254.x.x. `show ip dhcp snooping` en SW1 no muestra ningún puerto de confianza. **Corrección:** En SW1 G0/1, `ip dhcp snooping trust`. Luego renueva PC1 y PC2.

   ![Síntoma 1](../../4-network-services-and-security/44-dhcp-snooping/images/fault-1.png)

   ![Síntoma 1](../../4-network-services-and-security/44-dhcp-snooping/images/fault-1b.png)

2. **Síntoma:** PC3 y PC4 reciben una dirección desde 192.168.10.200 con la puerta de enlace 192.168.10.66. **Corrección:** En SW2 F0/10, `no ip dhcp snooping trust`. Luego renueva PC3 y PC4.

   ![Síntoma 2](../../4-network-services-and-security/44-dhcp-snooping/images/fault-2.png)

   ![Síntoma 2](../../4-network-services-and-security/44-dhcp-snooping/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../43-port-security-seguridad-de-puertos/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../47-vpn-ipsec-sitio-a-sitio/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DHCP%20snooping%20against%20a%20rogue%20DHCP%20server.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20four%20PCs%20PC1%20to%20PC4%20and%20one%20server%20SRV-ROGUE.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%2C%20PC4%20on%20SW2%20F0%2F2%20and%20SRV-ROGUE%20on%20SW2%20F0%2F10.%20Everything%20is%20in%20VLAN%2010%20LAN%2C%20192.168.10.0%2F24%3A%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%20is%20an%20802.1Q%20trunk%20that%20allows%20VLAN%2010%2C%20every%20other%20used%20switch%20port%20is%20an%20access%20port%20in%20VLAN%2010.%20R1%20G0%2F0%20is%20192.168.10.1%20and%20R1%20is%20the%20real%20DHCP%20server%3A%20pool%20LAN10%2C%20network%20192.168.10.0%2F24%2C%20gateway%20192.168.10.1%2C%20DNS%208.8.8.8%2C%20and%20192.168.10.1%20to%20192.168.10.99%20excluded.%20SRV-ROGUE%20at%20192.168.10.66%20runs%20a%20DHCP%20pool%20for%20192.168.10.0%2F24%20that%20starts%20at%20192.168.10.200%20and%20hands%20out%20itself%2C%20192.168.10.66%2C%20as%20the%20gateway%20and%20DNS%20server.%20The%20four%20PCs%20use%20DHCP.%20On%20SW1%20and%20SW2%3A%20ip%20dhcp%20snooping%2C%20ip%20dhcp%20snooping%20vlan%2010%20and%20no%20ip%20dhcp%20snooping%20information%20option.%20Trusted%20ports%3A%20SW1%20G0%2F1%20and%20SW2%20G0%2F1%20only.%20The%20PC%20ports%20and%20SW2%20F0%2F10%20stay%20untrusted%20with%20ip%20dhcp%20snooping%20limit%20rate%2010.%20Every%20PC%20gets%20its%20address%20from%20R1%2C%20never%20from%20SRV-ROGUE.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=44-dhcp-snooping-bottom).
