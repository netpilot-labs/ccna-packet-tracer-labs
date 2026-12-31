# 12. Enrutamiento inter-VLAN con router-on-a-stick: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/) · Español · [Português](../../pt/12-roteamento-entre-vlans-router-on-a-stick/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, PC-S1, PC-S2, PC-H1, PC-H2, PC-I1, PC-I2](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/topology.png)

Un router 2911 enruta entre tres VLANs de un switch 2960 por un solo troncal 802.1Q, con dos PCs en cada VLAN.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 1.3 (Direccionamiento IPv4 y subredes), 2.1.b (Troncales 802.1Q).

**v1.1, último día de examen 2 de febrero de 2027:** 1.6 (Direccionamiento IPv4 y subredes), 2.1 (VLANs), 2.2 (Troncales y 802.1Q).

## Qué aprendes

- Poner puertos del switch en VLANs y llevarlas por un troncal 802.1Q
- Enrutar entre VLANs con subinterfaces del router
- Leer `show vlan brief`, `show interfaces trunk` y `show ip interface brief` para encontrar una falla

## Descarga

| Archivo | Qué es |
|---|---|
| [`router-on-a-stick-inter-vlan-routing-start.pkt`](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/router-on-a-stick-inter-vlan-routing-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`router-on-a-stick-inter-vlan-routing-solution.pkt`](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/router-on-a-stick-inter-vlan-routing-solution.pkt) | El laboratorio terminado |
| [`router-on-a-stick-inter-vlan-routing-broken.pkt`](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/router-on-a-stick-inter-vlan-routing-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20router-on-a-stick%20inter-VLAN%20routing.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20and%20six%20PCs%3A%20PC-S1%20and%20PC-S2%20in%20VLAN%2010%20%28Sales%2C%20192.168.10.0%2F24%29%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC-H1%20and%20PC-H2%20in%20VLAN%2020%20%28HR%2C%20192.168.20.0%2F24%29%20on%20F0%2F3%20and%20F0%2F4%2C%20PC-I1%20and%20PC-I2%20in%20VLAN%2030%20%28IT%2C%20192.168.30.0%2F24%29%20on%20F0%2F5%20and%20F0%2F6.%20R1%20G0%2F0%20is%20an%20802.1Q%20trunk%20to%20SW1%20G0%2F1%20with%20sub-interfaces%20G0%2F0.10%2C%20G0%2F0.20%2C%20G0%2F0.30%20using%20.1%20as%20each%20gateway.%20PCs%20use%20static%20addresses%20.10%20and%20.11.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=12-router-on-a-stick-inter-vlan-routing-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC-S1 | PC-PT | PC |
| PC-S2 | PC-PT | PC |
| PC-H1 | PC-PT | PC |
| PC-H2 | PC-PT | PC |
| PC-I1 | PC-PT | PC |
| PC-I2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En SW1, crea la VLAN 10 Sales, la VLAN 20 HR y la VLAN 30 IT. Pon F0/1 y F0/2 en la VLAN 10, F0/3 y F0/4 en la VLAN 20, F0/5 y F0/6 en la VLAN 30.
2. Haz de SW1 G0/1 un troncal 802.1Q.
3. En R1, activa G0/0 y crea las subinterfaces G0/0.10, G0/0.20 y G0/0.30, cada una con `encapsulation dot1Q <vlan>` y la dirección .1 de su VLAN.
4. Da a PC-S1, PC-H1 y PC-I1 la dirección .10 de su VLAN y a los demás la .11, cada uno con el .1 de su VLAN como puerta de enlace.
5. Haz ping desde cada VLAN a las otras dos.

## Comprueba tu trabajo

1. En PC-S1, Desktop > Command Prompt: `ping 192.168.20.10` y `ping 192.168.30.11`. Respuesta de los dos. El primer ping puede fallar mientras se resuelve ARP.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/check-1.png)

2. En SW1: `show interfaces trunk`. G0/1 en troncal, VLANs 10, 20 y 30 permitidas y activas.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/check-2.png)

3. En R1: `show ip interface brief`. G0/0.10, G0/0.20 y G0/0.30 up/up con 192.168.10.1, 192.168.20.1 y 192.168.30.1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/check-3.png)

## Trampas comunes del examen

- El número de la subinterfaz (G0/0.20) es solo un nombre: la línea `encapsulation dot1Q 20` decide la VLAN.
- La lista de VLANs permitidas de un troncal puede dejar fuera una VLAN aunque el troncal aparezca activo.

<details>
<summary>Pistas</summary>

- Una subinterfaz necesita `encapsulation dot1Q` antes de aceptar una dirección IP.
- La G0/0 física necesita `no shutdown`. Las subinterfaces la siguen.
- Si una VLAN no sale de su subred, compara la etiqueta de su subinterfaz con el número de VLAN.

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
 no ip address
 no shutdown
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
!
end
```

**SW1**

```
hostname SW1
!
vlan 10
 name Sales
vlan 20
 name HR
vlan 30
 name IT
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
!
interface FastEthernet0/5
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/6
 switchport mode access
 switchport access vlan 30
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** Los PCs de HR no hacen ping a su puerta de enlace 192.168.20.1. **Corrección:** En R1 G0/0.20, `encapsulation dot1Q 20` (tenía la etiqueta 21).

   ![Síntoma 1](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/fault-1.png)

2. **Síntoma:** PC-H2 sigue sin llegar a otras VLANs después de esa corrección, y PC-H1 sí llega. **Corrección:** En PC-H2, pon la puerta de enlace 192.168.20.1 (tenía 192.168.20.254).

   ![Síntoma 2](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/fault-2.png)

3. **Síntoma:** Los PCs de IT no llegan a nada fuera de la VLAN 30. **Corrección:** En SW1 G0/1, `switchport trunk allowed vlan 10,20,30` (faltaba la VLAN 30).

   ![Síntoma 3](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/fault-3.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../11-troncales-802-1q-vlan-nativa/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../13-enrutamiento-inter-vlan-switch-capa-3-svi/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20router-on-a-stick%20inter-VLAN%20routing.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20and%20six%20PCs%3A%20PC-S1%20and%20PC-S2%20in%20VLAN%2010%20%28Sales%2C%20192.168.10.0%2F24%29%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC-H1%20and%20PC-H2%20in%20VLAN%2020%20%28HR%2C%20192.168.20.0%2F24%29%20on%20F0%2F3%20and%20F0%2F4%2C%20PC-I1%20and%20PC-I2%20in%20VLAN%2030%20%28IT%2C%20192.168.30.0%2F24%29%20on%20F0%2F5%20and%20F0%2F6.%20R1%20G0%2F0%20is%20an%20802.1Q%20trunk%20to%20SW1%20G0%2F1%20with%20sub-interfaces%20G0%2F0.10%2C%20G0%2F0.20%2C%20G0%2F0.30%20using%20.1%20as%20each%20gateway.%20PCs%20use%20static%20addresses%20.10%20and%20.11.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=12-router-on-a-stick-inter-vlan-routing-bottom).
