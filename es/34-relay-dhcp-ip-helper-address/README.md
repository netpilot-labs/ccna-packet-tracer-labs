# 34. Relay DHCP con ip helper-address: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/) · Español · [Português](../../pt/34-relay-dhcp-ip-helper-address/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, SW1, SW2, SW3, SRV-DHCP, PC1, PC2, PC3](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/topology.png)

Un servidor DHCP a dos routers de distancia atiende a dos LANs, porque R1 le reenvía como unicast el broadcast de cada PC.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor y relay).

**v1.1, último día de examen 2 de febrero de 2027:** 4.3 (DHCP y DNS), 4.6 (Cliente y relay DHCP).

## Qué aprendes

- Reenviar peticiones DHCP entre routers con `ip helper-address`
- Crear en el servidor un pool por cada LAN remota
- Revisar los dos sentidos: la petición de ida y la oferta de vuelta

## Descarga

| Archivo | Qué es |
|---|---|
| [`dhcp-relay-ip-helper-start.pkt`](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/dhcp-relay-ip-helper-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`dhcp-relay-ip-helper-solution.pkt`](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/dhcp-relay-ip-helper-solution.pkt) | El laboratorio terminado |
| [`dhcp-relay-ip-helper-broken.pkt`](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/dhcp-relay-ip-helper-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20DHCP%20relay%20with%20ip%20helper-address.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20a%20server%20SRV-DHCP%20and%20three%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW3%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW3%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20R1%20G0%2F2%20is%20192.168.2.1%2F24%2C%20R1%20G0%2F1%20is%2010.0.12.1%2F30%2C%20R2%20G0%2F0%20is%2010.0.12.2%2F30%20and%20R2%20G0%2F1%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%20with%20the%20gateway%20192.168.100.1.%20R1%20has%20a%20static%20route%20to%20192.168.100.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20SRV-DHCP%20has%20pool%20LAN1%20for%20192.168.1.0%2F24%20%28gateway%20192.168.1.1%2C%20first%20address%20192.168.1.100%2C%2050%20users%29%20and%20pool%20LAN2%20for%20192.168.2.0%2F24%20%28gateway%20192.168.2.1%2C%20first%20address%20192.168.2.100%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20R1%20G0%2F0%20and%20R1%20G0%2F2%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20three%20PCs%20use%20DHCP.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=34-dhcp-relay-ip-helper-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV-DHCP | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona R1: G0/0 192.168.1.1/24, G0/2 192.168.2.1/24 y G0/1 10.0.12.1/30. Direcciona R2: G0/0 10.0.12.2/30 y G0/1 192.168.100.1/24. SRV-DHCP es 192.168.100.10 con la puerta de enlace 192.168.100.1.
2. En R1, `ip route 192.168.100.0 255.255.255.0 10.0.12.2`. En R2, `ip route 192.168.1.0 255.255.255.0 10.0.12.1` e `ip route 192.168.2.0 255.255.255.0 10.0.12.1`.
3. En SRV-DHCP, Services > DHCP, pon el servicio en On y agrega el pool LAN1 (puerta de enlace 192.168.1.1, DNS 8.8.8.8, inicio 192.168.1.100, 50 usuarios) y el pool LAN2 (puerta de enlace 192.168.2.1, DNS 8.8.8.8, inicio 192.168.2.100, 50 usuarios), los dos con la máscara 255.255.255.0.
4. En R1 G0/0 y G0/2, `ip helper-address 192.168.100.10`.
5. En PC1, PC2 y PC3, Desktop > IP Configuration, elige DHCP.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ipconfig /all`. Una dirección 192.168.1.x de la .100 en adelante, puerta de enlace 192.168.1.1 y servidor DHCP 192.168.100.10.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/check-1.png)

2. En PC3: `ipconfig`, y luego `ping 192.168.100.10`. Una dirección 192.168.2.x de la .100 en adelante con la puerta de enlace 192.168.2.1, y respuestas de SRV-DHCP.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/check-2.png)

3. En R1: `show ip interface g0/0`. Helper address is 192.168.100.10.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/check-3.png)

## Trampas comunes del examen

- Los routers no reenvían broadcasts. Sin helper, la petición del PC se queda en R1.
- La dirección helper es la del servidor, no la del siguiente router.

<details>
<summary>Pistas</summary>

- El helper va en la interfaz que mira a los PCs, no en la que mira al servidor.
- R1 pone su propia dirección de esa LAN en la petición, y con ella el servidor elige el pool.
- La respuesta del servidor va a la dirección LAN de R1, así que R2 necesita una ruta a esa LAN.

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
 ip helper-address 192.168.100.10
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 192.168.100.10
 no shutdown
!
ip route 192.168.100.0 255.255.255.0 10.0.12.2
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
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.100.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.2.0 255.255.255.0 10.0.12.1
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

1. **Síntoma:** PC3 no recibe una dirección 192.168.2.x: `ipconfig` muestra 0.0.0.0 o 169.254.x.x. En R1, `show ip interface g0/2` dice Helper address is 192.168.100.1, que es R2. **Corrección:** En R1 G0/2, `no ip helper-address 192.168.100.1` e `ip helper-address 192.168.100.10`.

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/fault-1.png)

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/fault-1b.png)

2. **Síntoma:** PC1 y PC2 no reciben una dirección 192.168.1.x, aunque R1 G0/0 tiene el helper correcto. En R2, `show ip route static` no tiene ruta a 192.168.1.0/24. **Corrección:** En R2, `ip route 192.168.1.0 255.255.255.0 10.0.12.1`.

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/fault-2.png)

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../33-servidor-dhcp-en-un-router/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../56-diagnostico-de-conectividad-de-clientes/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20DHCP%20relay%20with%20ip%20helper-address.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20a%20server%20SRV-DHCP%20and%20three%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW3%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW3%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20R1%20G0%2F2%20is%20192.168.2.1%2F24%2C%20R1%20G0%2F1%20is%2010.0.12.1%2F30%2C%20R2%20G0%2F0%20is%2010.0.12.2%2F30%20and%20R2%20G0%2F1%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%20with%20the%20gateway%20192.168.100.1.%20R1%20has%20a%20static%20route%20to%20192.168.100.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20SRV-DHCP%20has%20pool%20LAN1%20for%20192.168.1.0%2F24%20%28gateway%20192.168.1.1%2C%20first%20address%20192.168.1.100%2C%2050%20users%29%20and%20pool%20LAN2%20for%20192.168.2.0%2F24%20%28gateway%20192.168.2.1%2C%20first%20address%20192.168.2.100%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20R1%20G0%2F0%20and%20R1%20G0%2F2%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20three%20PCs%20use%20DHCP.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=34-dhcp-relay-ip-helper-bottom).
