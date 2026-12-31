# 33. Un servidor DHCP en un router: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/) · Español · [Português](../../pt/33-servidor-dhcp-em-um-roteador/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SW2, PC1, PC2, PC3, PC4](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/topology.png)

Un router reparte direcciones, puertas de enlace y DNS a los PCs de dos LANs, y reserva las diez primeras direcciones de cada una.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐ · **Tiempo:** unos 25 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor y relay).

**v1.1, último día de examen 2 de febrero de 2027:** 4.3 (DHCP y DNS), 4.6 (Cliente y relay DHCP).

## Qué aprendes

- Crear un pool DHCP por LAN en un router Cisco
- Dejar direcciones fuera de un pool con `ip dhcp excluded-address`
- Seguir una concesión desde el PC hasta `show ip dhcp binding`

## Descarga

| Archivo | Qué es |
|---|---|
| [`dhcp-server-on-a-router-start.pkt`](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/dhcp-server-on-a-router-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`dhcp-server-on-a-router-solution.pkt`](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/dhcp-server-on-a-router-solution.pkt) | El laboratorio terminado |
| [`dhcp-server-on-a-router-broken.pkt`](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/dhcp-server-on-a-router-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20router%20as%20the%20DHCP%20server%20for%20two%20LANs.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20four%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1%20and%20PC4%20on%20SW2%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.20.1%2F24.%20On%20R1%2C%20exclude%20192.168.10.1%20to%20192.168.10.10%20and%20192.168.20.1%20to%20192.168.20.10%20from%20DHCP.%20Pool%20LAN10%20serves%20192.168.10.0%2F24%20with%20the%20default%20router%20192.168.10.1%20and%20pool%20LAN20%20serves%20192.168.20.0%2F24%20with%20the%20default%20router%20192.168.20.1%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20All%20four%20PCs%20use%20DHCP%2C%20and%20every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=33-dhcp-server-on-a-router-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En R1, G0/0 192.168.10.1/24 y G0/1 192.168.20.1/24, las dos activas.
2. En R1, `ip dhcp excluded-address 192.168.10.1 192.168.10.10` e `ip dhcp excluded-address 192.168.20.1 192.168.20.10`.
3. En R1, `ip dhcp pool LAN10` con `network 192.168.10.0 255.255.255.0`, `default-router 192.168.10.1` y `dns-server 8.8.8.8`.
4. En R1, `ip dhcp pool LAN20` con `network 192.168.20.0 255.255.255.0`, `default-router 192.168.20.1` y `dns-server 8.8.8.8`.
5. De PC1 a PC4, Desktop > IP Configuration, elige DHCP.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ipconfig /all`. Una dirección 192.168.10.x de la .11 en adelante, puerta de enlace 192.168.10.1 y servidor DNS 8.8.8.8.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/check-1.png)

2. En R1: `show ip dhcp binding`. Cuatro concesiones: dos en 192.168.10.0/24 y dos en 192.168.20.0/24, con la dirección MAC de cada PC.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/check-2.png)

3. En PC1: `ping` a la dirección de PC3 que muestra su `ipconfig`. Respuestas de PC3. El primer ping puede perderse.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/check-3.png)

## Trampas comunes del examen

- `ip dhcp excluded-address` es un comando global, no una línea dentro del pool.
- El `default-router` del pool es la puerta de enlace del PC. Uno equivocado también da una concesión, y el PC parece estar bien hasta que sale de su LAN.

<details>
<summary>Pistas</summary>

- R1 elige el pool por la dirección de la interfaz por la que entra la petición.
- Excluye las direcciones antes de crear el pool, para que no se preste ninguna.
- Un PC que muestra 0.0.0.0 o una dirección 169.254.x.x no recibió respuesta de ningún servidor DHCP.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
!
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
!
ip dhcp pool LAN20
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC1 y PC2 no reciben una dirección 192.168.10.x. `show running-config` en R1 tiene `network 192.168.100.0 255.255.255.0` en el pool LAN10. **Corrección:** En R1, bajo `ip dhcp pool LAN10`, `network 192.168.10.0 255.255.255.0`. Luego pon PC1 y PC2 en Static y otra vez en DHCP.

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/fault-1.png)

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/fault-1b.png)

2. **Síntoma:** PC3 recibe una dirección 192.168.20.x pero no hace ping a 192.168.10.1. Su `ipconfig` muestra la puerta de enlace 192.168.20.254. **Corrección:** En R1, bajo `ip dhcp pool LAN20`, `default-router 192.168.20.1`. Luego renueva PC3 y PC4.

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../09-proyecto-oficina-pequena-wifi-dhcp-dns-web/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../34-relay-dhcp-ip-helper-address/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20router%20as%20the%20DHCP%20server%20for%20two%20LANs.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20four%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1%20and%20PC4%20on%20SW2%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.20.1%2F24.%20On%20R1%2C%20exclude%20192.168.10.1%20to%20192.168.10.10%20and%20192.168.20.1%20to%20192.168.20.10%20from%20DHCP.%20Pool%20LAN10%20serves%20192.168.10.0%2F24%20with%20the%20default%20router%20192.168.10.1%20and%20pool%20LAN20%20serves%20192.168.20.0%2F24%20with%20the%20default%20router%20192.168.20.1%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20All%20four%20PCs%20use%20DHCP%2C%20and%20every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=33-dhcp-server-on-a-router-bottom).
