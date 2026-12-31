# 20. Proyecto: un campus con VLANs, EtherChannel, HSRP y DHCP: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/) · Español · [Português](../../pt/20-projeto-campus-vlans-hsrp-etherchannel-dhcp/)

![Espacio de trabajo de Packet Tracer del laboratorio: CORE1, CORE2, ACC1, ACC2, SRV1, PC1, PC2, PC3, PC4](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/topology.png)

Un campus con dos núcleos: troncales EtherChannel LACP a cada switch de acceso, puertas de enlace HSRP para cuatro VLANs, DHCP en el núcleo activo y un servidor DNS y web.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐⭐⭐ · **Tiempo:** unos 90 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor y relay), 2.1.c (EtherChannel con LACP), 2.1.d (Interfaces virtuales de switch (SVI)), 3.4 (Estado de la redundancia de primer salto (HSRP y VRRP)).

**v1.1, último día de examen 2 de febrero de 2027:** 2.1 (VLANs), 2.2 (Troncales y 802.1Q), 2.4 (EtherChannel (LACP)), 3.5 (Redundancia de primer salto), 4.3 (DHCP y DNS).

## Qué aprendes

- Juntar en una sola red lo de la sección: VLANs, troncales, EtherChannel, spanning tree y enrutamiento inter-VLAN
- Compartir la puerta de enlace de cada VLAN entre dos switches con HSRP
- Entregar direcciones por DHCP desde un switch de núcleo y resolver nombres con un servidor DNS

## Descarga

| Archivo | Qué es |
|---|---|
| [`project-campus-vlans-hsrp-etherchannel-dhcp-start.pkt`](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/project-campus-vlans-hsrp-etherchannel-dhcp-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`project-campus-vlans-hsrp-etherchannel-dhcp-solution.pkt`](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/project-campus-vlans-hsrp-etherchannel-dhcp-solution.pkt) | El laboratorio terminado |
| [`project-campus-vlans-hsrp-etherchannel-dhcp-broken.pkt`](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/project-campus-vlans-hsrp-etherchannel-dhcp-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20campus%20network%20project.%20Two%203650-24PS%20core%20switches%20CORE1%20and%20CORE2%20%28each%20with%20its%20power%20supply%29%2C%20two%202960%20access%20switches%20ACC1%20and%20ACC2%2C%20one%20server%20SRV1%20and%20four%20PCs.%20Every%20switch-to-switch%20link%20is%20an%20802.1Q%20trunk%20in%20a%20two-link%20LACP%20EtherChannel%20%28mode%20active%29%3A%20ACC1%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20ACC1%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20CORE1%20G1%2F0%2F23%20and%20G1%2F0%2F24%20to%20CORE2%20G1%2F0%2F23%20and%20G1%2F0%2F24.%20VLANs%2010%20ADMIN%2C%2020%20STAFF%2C%2030%20STUDENTS%20and%2050%20SERVERS%20on%20every%20switch%2C%20subnets%2010.10.%3Cvlan%3E.0%2F24.%20CORE1%20is%20spanning-tree%20root%20for%20every%20VLAN.%20Both%20cores%20route%20with%20SVIs%2C%20CORE1%20at%20.2%20and%20CORE2%20at%20.3%2C%20and%20HSRP%20group%20%3Cvlan%3E%20with%20virtual%20gateway%20.1%20in%20every%20VLAN%2C%20CORE1%20priority%20110%20with%20preempt%20and%20active.%20CORE1%20is%20the%20DHCP%20server%20for%20VLANs%2010%2C%2020%20and%2030%20%28.1%20to%20.10%20excluded%2C%20gateway%20.1%2C%20DNS%2010.10.50.10%29.%20SRV1%20on%20CORE1%20G1%2F0%2F5%20in%20VLAN%2050%20at%2010.10.50.10%20with%20gateway%2010.10.50.1%20runs%20DNS%20with%20an%20A%20record%20for%20www.campus.lab%20and%20a%20web%20page.%20PC1%20on%20ACC1%20F0%2F1%20in%20VLAN%2010%2C%20PC2%20on%20ACC1%20F0%2F2%20in%20VLAN%2020%2C%20PC3%20on%20ACC2%20F0%2F1%20in%20VLAN%2030%2C%20PC4%20on%20ACC2%20F0%2F2%20in%20VLAN%2020%2C%20all%20by%20DHCP.%20Every%20PC%20gets%20an%20address%20and%20opens%20www.campus.lab.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=20-project-campus-vlans-hsrp-etherchannel-dhcp-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| CORE1 | 3650-24PS | Layer 3 switch |
| CORE2 | 3650-24PS | Layer 3 switch |
| ACC1 | 2960-24TT | Switch |
| ACC2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Crea las VLANs 10 ADMIN, 20 STAFF, 30 STUDENTS y 50 SERVERS en cada switch y pon cada PC y SRV1 en su VLAN.
2. Monta los cinco EtherChannels LACP de dos enlaces como troncales: cada switch de acceso con cada núcleo, y CORE1 con CORE2.
3. Haz a CORE1 la raíz de spanning tree de cada VLAN.
4. En los dos núcleos, `ip routing` y una SVI por VLAN (CORE1 .2, CORE2 .3) con el grupo HSRP <vlan>, dirección virtual .1 y CORE1 con prioridad 110 y preempt.
5. En CORE1, pools DHCP para las VLANs 10, 20 y 30 (.1 a .10 excluidas, puerta de enlace .1, DNS 10.10.50.10).
6. Da a SRV1 10.10.50.10/24 con puerta de enlace 10.10.50.1 y activa DNS con un registro A para www.campus.lab y la página web. Pon cada PC en DHCP y abre www.campus.lab.

## Comprueba tu trabajo

1. En PC4, Desktop > Command Prompt: `ipconfig`, y luego Desktop > Web Browser: `www.campus.lab`. Una dirección 10.10.20.x con puerta de enlace 10.10.20.1 y DNS 10.10.50.10, y se abre la página del campus. Si la página queda en blanco, pulsa Go otra vez.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/check-1b.png)

2. En CORE1: `show standby brief`. Vlan10, Vlan20, Vlan30 y Vlan50 con prioridad 110, estado Active y la IP virtual .1 en cada una.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/check-2.png)

3. En CORE1: `show etherchannel summary`. Tres port-channels, cada uno (SU) con LACP y dos puertos (P).

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/check-3.png)

## Trampas comunes del examen

- Sin preempt, el núcleo con la prioridad más alta no recupera el rol activo después de un reinicio.
- La puerta de enlace de los PCs es la dirección virtual de HSRP, no la dirección propia de un núcleo.

<details>
<summary>Pistas</summary>

- Monta y comprueba un EtherChannel a la vez con `show etherchannel summary` antes de pasar al siguiente.
- HSRP necesita el mismo número de grupo y la misma dirección virtual en los dos núcleos. La prioridad más alta con preempt queda activa.
- Un PC en DHCP toma la puerta de enlace y el DNS del pool, así que una línea mal puesta en el pool rompe todos los PCs de esa VLAN.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**CORE1**

```
hostname CORE1
ip routing
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,50 priority 4096
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
ip dhcp excluded-address 10.10.10.1 10.10.10.10
ip dhcp excluded-address 10.10.20.1 10.10.20.10
ip dhcp excluded-address 10.10.30.1 10.10.30.10
ip dhcp pool VLAN10
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
 dns-server 10.10.50.10
ip dhcp pool VLAN20
 network 10.10.20.0 255.255.255.0
 default-router 10.10.20.1
 dns-server 10.10.50.10
ip dhcp pool VLAN30
 network 10.10.30.0 255.255.255.0
 default-router 10.10.30.1
 dns-server 10.10.50.10
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface Port-channel3
 switchport mode trunk
interface GigabitEthernet1/0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/2
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/3
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/4
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/23
 channel-group 3 mode active
 switchport mode trunk
interface GigabitEthernet1/0/24
 channel-group 3 mode active
 switchport mode trunk
interface GigabitEthernet1/0/5
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
interface Vlan10
 ip address 10.10.10.2 255.255.255.0
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
interface Vlan20
 ip address 10.10.20.2 255.255.255.0
 standby 20 ip 10.10.20.1
 standby 20 priority 110
 standby 20 preempt
interface Vlan30
 ip address 10.10.30.2 255.255.255.0
 standby 30 ip 10.10.30.1
 standby 30 priority 110
 standby 30 preempt
interface Vlan50
 ip address 10.10.50.2 255.255.255.0
 standby 50 ip 10.10.50.1
 standby 50 priority 110
 standby 50 preempt
```

**CORE2**

```
hostname CORE2
ip routing
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,50 priority 8192
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface Port-channel3
 switchport mode trunk
interface GigabitEthernet1/0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/2
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/3
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/4
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/23
 channel-group 3 mode active
 switchport mode trunk
interface GigabitEthernet1/0/24
 channel-group 3 mode active
 switchport mode trunk
interface Vlan10
 ip address 10.10.10.3 255.255.255.0
 standby 10 ip 10.10.10.1
 standby 10 preempt
interface Vlan20
 ip address 10.10.20.3 255.255.255.0
 standby 20 ip 10.10.20.1
 standby 20 preempt
interface Vlan30
 ip address 10.10.30.3 255.255.255.0
 standby 30 ip 10.10.30.1
 standby 30 preempt
interface Vlan50
 ip address 10.10.50.3 255.255.255.0
 standby 50 ip 10.10.50.1
 standby 50 preempt
```

**ACC1**

```
hostname ACC1
spanning-tree mode rapid-pvst
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface GigabitEthernet0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet0/2
 channel-group 1 mode active
 switchport mode trunk
interface FastEthernet0/23
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/24
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
```

**ACC2**

```
hostname ACC2
spanning-tree mode rapid-pvst
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface GigabitEthernet0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet0/2
 channel-group 1 mode active
 switchport mode trunk
interface FastEthernet0/23
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/24
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC2 y PC4 reciben una dirección 10.10.20.x pero no abren www.campus.lab. `ipconfig` muestra la puerta de enlace 10.10.20.254. **Corrección:** En el pool DHCP de la VLAN 20 en CORE1, `default-router 10.10.20.1`.

   ![Síntoma 1](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-1.png)

   ![Síntoma 1](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-1b.png)

2. **Síntoma:** `show etherchannel summary` en ACC2 muestra solo Gig0/1(P) en el port-channel hacia CORE1. Falta Gig0/2. **Corrección:** En ACC2 G0/2, `channel-group 1 mode active` (estaba en mode on).

   ![Síntoma 2](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-2.png)

3. **Síntoma:** `show standby brief` en CORE1 muestra Vlan10 en Standby, y CORE2 está activo solo en la VLAN 10. **Corrección:** En CORE2 interface Vlan10, `standby 10 priority 100` (estaba en 150 con preempt).

   ![Síntoma 3](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-3.png)

   ![Síntoma 3](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-3b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../48-wlan-wpa2-psk-en-la-gui/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../21-tabla-de-enrutamiento-prefijo-mas-largo/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20campus%20network%20project.%20Two%203650-24PS%20core%20switches%20CORE1%20and%20CORE2%20%28each%20with%20its%20power%20supply%29%2C%20two%202960%20access%20switches%20ACC1%20and%20ACC2%2C%20one%20server%20SRV1%20and%20four%20PCs.%20Every%20switch-to-switch%20link%20is%20an%20802.1Q%20trunk%20in%20a%20two-link%20LACP%20EtherChannel%20%28mode%20active%29%3A%20ACC1%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20ACC1%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20CORE1%20G1%2F0%2F23%20and%20G1%2F0%2F24%20to%20CORE2%20G1%2F0%2F23%20and%20G1%2F0%2F24.%20VLANs%2010%20ADMIN%2C%2020%20STAFF%2C%2030%20STUDENTS%20and%2050%20SERVERS%20on%20every%20switch%2C%20subnets%2010.10.%3Cvlan%3E.0%2F24.%20CORE1%20is%20spanning-tree%20root%20for%20every%20VLAN.%20Both%20cores%20route%20with%20SVIs%2C%20CORE1%20at%20.2%20and%20CORE2%20at%20.3%2C%20and%20HSRP%20group%20%3Cvlan%3E%20with%20virtual%20gateway%20.1%20in%20every%20VLAN%2C%20CORE1%20priority%20110%20with%20preempt%20and%20active.%20CORE1%20is%20the%20DHCP%20server%20for%20VLANs%2010%2C%2020%20and%2030%20%28.1%20to%20.10%20excluded%2C%20gateway%20.1%2C%20DNS%2010.10.50.10%29.%20SRV1%20on%20CORE1%20G1%2F0%2F5%20in%20VLAN%2050%20at%2010.10.50.10%20with%20gateway%2010.10.50.1%20runs%20DNS%20with%20an%20A%20record%20for%20www.campus.lab%20and%20a%20web%20page.%20PC1%20on%20ACC1%20F0%2F1%20in%20VLAN%2010%2C%20PC2%20on%20ACC1%20F0%2F2%20in%20VLAN%2020%2C%20PC3%20on%20ACC2%20F0%2F1%20in%20VLAN%2030%2C%20PC4%20on%20ACC2%20F0%2F2%20in%20VLAN%2020%2C%20all%20by%20DHCP.%20Every%20PC%20gets%20an%20address%20and%20opens%20www.campus.lab.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=20-project-campus-vlans-hsrp-etherchannel-dhcp-bottom).
