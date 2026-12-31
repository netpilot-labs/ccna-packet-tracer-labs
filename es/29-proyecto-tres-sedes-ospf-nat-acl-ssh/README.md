# 29. Proyecto: tres sedes con OSPF, NAT, ACLs y SSH: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/) · Español · [Português](../../pt/29-projeto-tres-sites-ospf-nat-acl-ssh/)

![Espacio de trabajo de Packet Tracer del laboratorio: ISP, HQ, BR1, BR2, SW-HQ, SW-BR1, SW-BR2, SRV-HQ, PC-HQ1, PC-HQ2, PC-BR1A, PC-BR1B, PC-BR2A, PC-BR2B](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/topology.png)

Tres sedes con ISR 4331 en un triángulo OSPF con un plan VLSM, PAT hacia un ISP por un enlace serial, una ACL estándar y una extendida, y gestión solo por SSH con syslog y NTP.

**Sección:** 3. Enrutamiento IP · **Nivel:** ⭐⭐⭐ · **Tiempo:** unos 90 minutos

**CCNA 200-301 v2.0:** 3.3 (OSPFv2 y OSPFv3 de área única), 4.1 (Usuarios locales y AAA (TACACS+ y RADIUS)), 4.3 (NAT y PAT), 4.6 (Listas de control de acceso IPv4).

**v1.1, último día de examen 2 de febrero de 2027:** 1.6 (Direccionamiento IPv4 y subredes), 3.4 (OSPFv2 de área única), 4.1 (NAT), 4.2 (NTP), 4.8 (Acceso remoto SSH), 5.6 (Listas de control de acceso).

## Qué aprendes

- Juntar en una sola red lo de enrutamiento de la sección: VLSM, OSPF y una ruta por defecto
- Traducir tres LANs a una sola dirección pública con PAT
- Cerrar la gestión con SSH, una lista de acceso en las VTY, syslog y NTP

## Descarga

| Archivo | Qué es |
|---|---|
| [`project-three-site-ospf-nat-acl-ssh-start.pkt`](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/project-three-site-ospf-nat-acl-ssh-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`project-three-site-ospf-nat-acl-ssh-solution.pkt`](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/project-three-site-ospf-nat-acl-ssh-solution.pkt) | El laboratorio terminado |
| [`project-three-site-ospf-nat-acl-ssh-broken.pkt`](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/project-three-site-ospf-nat-acl-ssh-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20three-site%20enterprise%20network%20project.%20Four%20ISR%204331%20routers%20HQ%2C%20BR1%2C%20BR2%20and%20ISP.%20HQ%20G0%2F0%2F0%20to%20BR1%20G0%2F0%2F0%20on%20172.16.2.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%2C%20HQ%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F0%20on%20172.16.2.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29%20and%20BR1%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F1%20on%20172.16.2.8%2F30%20%28BR1%20.9%2C%20BR2%20.10%29.%20HQ%20Serial0%2F1%2F0%20to%20ISP%20Serial0%2F1%2F0%2C%20each%20on%20a%20NIM-2T%2C%20on%20203.0.113.0%2F30%20%28HQ%20.2%2C%20ISP%20.1%29.%20Each%20site%20router%27s%20G0%2F0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW-HQ%2C%20SW-BR1%2C%20SW-BR2%29.%20HQ%20LAN%20172.16.0.0%2F24%20with%20HQ%20at%20.1%2C%20PC-HQ1%20at%20.11%20on%20SW-HQ%20F0%2F1%2C%20PC-HQ2%20at%20.12%20on%20F0%2F2%20and%20server%20SRV-HQ%20at%20.10%20on%20F0%2F3.%20BR1%20LAN%20172.16.1.0%2F25%20with%20BR1%20at%20.1%2C%20PC-BR1A%20at%20.11%20and%20PC-BR1B%20at%20.12%20on%20SW-BR1%20F0%2F1%20and%20F0%2F2.%20BR2%20LAN%20172.16.1.128%2F26%20with%20BR2%20at%20.129%2C%20PC-BR2A%20at%20.139%20and%20PC-BR2B%20at%20.140%20on%20SW-BR2%20F0%2F1%20and%20F0%2F2.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20area%200%20on%20their%20links%20and%20LANs%20with%20network%20statements%2C%20the%20LAN%20interface%20G0%2F0%2F2%20passive%20on%20each.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20PAT%20on%20HQ%27s%20serial%20interface%20for%20all%20three%20LANs%20with%20standard%20access%20list%201.%20Standard%20access%20list%2099%20on%20the%20VTY%20lines%20of%20HQ%2C%20BR1%20and%20BR2%20lets%20only%20the%20HQ%20LAN%20in.%20Extended%20access%20list%20100%20on%20BR2%20blocks%20telnet%20from%20BR1%27s%20LAN%20to%20BR2%27s%20LAN%20and%20permits%20everything%20else.%20On%20HQ%2C%20BR1%20and%20BR2%3A%20SSH%20version%202%20only%20with%20the%20local%20user%20admin%20and%20secret%20NetPilot123%2C%20enable%20secret%20Cisco123%2C%20domain%20lab.local%2C%20RSA%20keys%20generated%2C%20the%20login%20banner%20Authorized%20access%20only%2C%20and%20syslog%20and%20NTP%20to%20SRV-HQ%2C%20which%20runs%20the%20syslog%20and%20NTP%20services.%20Every%20PC%20must%20ping%20every%20other%20PC%20and%20203.0.113.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=29-project-three-site-ospf-nat-acl-ssh-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP | ISR4331 | Router |
| HQ | ISR4331 | Router |
| BR1 | ISR4331 | Router |
| BR2 | ISR4331 | Router |
| SW-HQ | 2960-24TT | Switch |
| SW-BR1 | 2960-24TT | Switch |
| SW-BR2 | 2960-24TT | Switch |
| SRV-HQ | Server-PT | Server |
| PC-HQ1 | PC-PT | PC |
| PC-HQ2 | PC-PT | PC |
| PC-BR1A | PC-PT | PC |
| PC-BR1B | PC-PT | PC |
| PC-BR2A | PC-PT | PC |
| PC-BR2B | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona el plan: LAN de HQ 172.16.0.0/24 (HQ .1, SRV-HQ .10, PC-HQ1 .11, PC-HQ2 .12), LAN de BR1 172.16.1.0/25 (BR1 .1, PC-BR1A .11, PC-BR1B .12), LAN de BR2 172.16.1.128/26 (BR2 .129, PC-BR2A .139, PC-BR2B .140), con la dirección LAN de su router como puerta de enlace de cada host.
2. Direcciona los enlaces: HQ-BR1 172.16.2.0/30 (.1, .2), HQ-BR2 172.16.2.4/30 (.5, .6), BR1-BR2 172.16.2.8/30 (.9, .10), y HQ S0/1/0 203.0.113.2/30 a ISP S0/1/0 .1.
3. Activa OSPF proceso 1 área 0 en HQ, BR1 y BR2. Pon pasiva G0/0/2 en los tres. En HQ, `ip route 0.0.0.0 0.0.0.0 203.0.113.1` y `default-information originate`.
4. En HQ, PAT: la lista de acceso 1 para 172.16.0.0/24, 172.16.1.0/25 y 172.16.1.128/26, `ip nat inside` en G0/0/0, G0/0/1 y G0/0/2, `ip nat outside` en S0/1/0, e `ip nat inside source list 1 interface s0/1/0 overload`.
5. En HQ, BR1 y BR2: SSH versión 2 con el usuario admin, secret NetPilot123, enable secret Cisco123, dominio lab.local, claves RSA, un banner de login, la lista de acceso 99 en las líneas VTY, que permite solo 172.16.0.0/24, y `logging host` y `ntp server` 172.16.0.10. En BR2, la lista de acceso extendida 100, que deniega telnet de 172.16.1.0/25 a 172.16.1.128/26 y permite todo lo demás. Activa los servicios syslog y NTP de SRV-HQ.

## Comprueba tu trabajo

1. En PC-BR1A, Desktop > Command Prompt: `ping 172.16.1.139`, `ping 172.16.0.11` y `ping 203.0.113.1`. Respuestas de PC-BR2A, PC-HQ1 y el ISP.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/check-1.png)

2. En HQ: `show ip nat translations` justo después de ese ping. Una entrada ICMP de 172.16.1.11 traducida a 203.0.113.2.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/check-2.png)

3. En PC-HQ1: `ssh -l admin 172.16.1.1`. En PC-BR1A: `ssh -l admin 172.16.0.1`. BR1 responde a PC-HQ1 y pide la contraseña (NetPilot123). HQ rechaza a PC-BR1A con `% Connection refused by remote host`: es la lista de acceso de las VTY.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/check-3b.png)

## Trampas comunes del examen

- La wildcard de OSPF es la inversa de la máscara: una /26 es 0.0.0.63, una /25 es 0.0.0.127.
- Una ACL extendida necesita un `permit ip any any` al final, o su deny oculto descarta todo lo demás.

<details>
<summary>Pistas</summary>

- Planifica primero la LAN más grande cuando divides 172.16.0.0 con VLSM.
- Cada interfaz interna necesita `ip nat inside`, también los enlaces a las sucursales.
- Una ACL estándar en las líneas VTY se aplica con `access-class`, no con `ip access-group`.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**ISP**

```
hostname ISP
interface Serial0/1/0
 ip address 203.0.113.1 255.255.255.252
 clock rate 64000
 no shutdown
```

**HQ**

```
hostname HQ
enable secret Cisco123
ip domain-name lab.local
username admin secret NetPilot123
ip ssh version 2
banner login ^Authorized access only^
logging host 172.16.0.10
ntp server 172.16.0.10
access-list 1 permit 172.16.0.0 0.0.0.255
access-list 1 permit 172.16.1.0 0.0.0.127
access-list 1 permit 172.16.1.128 0.0.0.63
access-list 99 permit 172.16.0.0 0.0.0.255
interface GigabitEthernet0/0/0
 ip address 172.16.2.1 255.255.255.252
 ip nat inside
 no shutdown
interface GigabitEthernet0/0/1
 ip address 172.16.2.5 255.255.255.252
 ip nat inside
 no shutdown
interface GigabitEthernet0/0/2
 ip address 172.16.0.1 255.255.255.0
 ip nat inside
 no shutdown
interface Serial0/1/0
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
ip nat inside source list 1 interface Serial0/1/0 overload
router ospf 1
 passive-interface GigabitEthernet0/0/2
 network 172.16.2.0 0.0.0.3 area 0
 network 172.16.2.4 0.0.0.3 area 0
 network 172.16.0.0 0.0.0.255 area 0
 default-information originate
ip route 0.0.0.0 0.0.0.0 203.0.113.1
line vty 0 4
 access-class 99 in
 login local
 transport input ssh
```

**BR1**

```
hostname BR1
enable secret Cisco123
ip domain-name lab.local
username admin secret NetPilot123
ip ssh version 2
banner login ^Authorized access only^
logging host 172.16.0.10
ntp server 172.16.0.10
access-list 99 permit 172.16.0.0 0.0.0.255
interface GigabitEthernet0/0/0
 ip address 172.16.2.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 172.16.2.9 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/2
 ip address 172.16.1.1 255.255.255.128
 no shutdown
router ospf 1
 passive-interface GigabitEthernet0/0/2
 network 172.16.2.0 0.0.0.3 area 0
 network 172.16.2.8 0.0.0.3 area 0
 network 172.16.1.0 0.0.0.127 area 0
line vty 0 4
 access-class 99 in
 login local
 transport input ssh
```

**BR2**

```
hostname BR2
enable secret Cisco123
ip domain-name lab.local
username admin secret NetPilot123
ip ssh version 2
banner login ^Authorized access only^
logging host 172.16.0.10
ntp server 172.16.0.10
access-list 99 permit 172.16.0.0 0.0.0.255
access-list 100 deny tcp 172.16.1.0 0.0.0.127 172.16.1.128 0.0.0.63 eq 23
access-list 100 permit ip any any
interface GigabitEthernet0/0/0
 ip address 172.16.2.6 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 172.16.2.10 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/2
 ip address 172.16.1.129 255.255.255.192
 ip access-group 100 out
 no shutdown
router ospf 1
 passive-interface GigabitEthernet0/0/2
 network 172.16.2.4 0.0.0.3 area 0
 network 172.16.2.8 0.0.0.3 area 0
 network 172.16.1.128 0.0.0.63 area 0
line vty 0 4
 access-class 99 in
 login local
 transport input ssh
```

**SW-HQ**

```
hostname SW-HQ
```

**SW-BR1**

```
hostname SW-BR1
```

**SW-BR2**

```
hostname SW-BR2
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** Ningún PC llega a la LAN de BR2 desde otra sede. En HQ, `show ip route` no tiene ruta a 172.16.1.128/26. **Corrección:** En BR2, bajo `router ospf 1`, cambia `network 172.16.1.0 0.0.0.63 area 0` por `network 172.16.1.128 0.0.0.63 area 0`.

   ![Síntoma 1](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-1.png)

   ![Síntoma 1](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-1b.png)

2. **Síntoma:** PC-BR1A y PC-BR1B no hacen ping a 203.0.113.1, y PC-HQ1 sí. Justo después de los dos pings, `show ip nat translations` en HQ tiene una entrada para PC-HQ1 y ninguna para 172.16.1.11. **Corrección:** En HQ, agrega `access-list 1 permit 172.16.1.0 0.0.0.127`.

   ![Síntoma 2](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-2.png)

   ![Síntoma 2](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-2b.png)

3. **Síntoma:** `ssh -l admin 172.16.1.1` desde PC-HQ1 es rechazado, y el SSH de PC-HQ1 a HQ pide la contraseña. **Corrección:** En BR1, `show access-lists` muestra que la lista 99 permite 172.16.1.0. Cámbiala por `access-list 99 permit 172.16.0.0 0.0.0.255`.

   ![Síntoma 3](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-3.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../28-hsrp-redundancia-de-primer-salto/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../17-gestion-de-equipos-consola-telnet-ssh/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20three-site%20enterprise%20network%20project.%20Four%20ISR%204331%20routers%20HQ%2C%20BR1%2C%20BR2%20and%20ISP.%20HQ%20G0%2F0%2F0%20to%20BR1%20G0%2F0%2F0%20on%20172.16.2.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%2C%20HQ%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F0%20on%20172.16.2.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29%20and%20BR1%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F1%20on%20172.16.2.8%2F30%20%28BR1%20.9%2C%20BR2%20.10%29.%20HQ%20Serial0%2F1%2F0%20to%20ISP%20Serial0%2F1%2F0%2C%20each%20on%20a%20NIM-2T%2C%20on%20203.0.113.0%2F30%20%28HQ%20.2%2C%20ISP%20.1%29.%20Each%20site%20router%27s%20G0%2F0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW-HQ%2C%20SW-BR1%2C%20SW-BR2%29.%20HQ%20LAN%20172.16.0.0%2F24%20with%20HQ%20at%20.1%2C%20PC-HQ1%20at%20.11%20on%20SW-HQ%20F0%2F1%2C%20PC-HQ2%20at%20.12%20on%20F0%2F2%20and%20server%20SRV-HQ%20at%20.10%20on%20F0%2F3.%20BR1%20LAN%20172.16.1.0%2F25%20with%20BR1%20at%20.1%2C%20PC-BR1A%20at%20.11%20and%20PC-BR1B%20at%20.12%20on%20SW-BR1%20F0%2F1%20and%20F0%2F2.%20BR2%20LAN%20172.16.1.128%2F26%20with%20BR2%20at%20.129%2C%20PC-BR2A%20at%20.139%20and%20PC-BR2B%20at%20.140%20on%20SW-BR2%20F0%2F1%20and%20F0%2F2.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20area%200%20on%20their%20links%20and%20LANs%20with%20network%20statements%2C%20the%20LAN%20interface%20G0%2F0%2F2%20passive%20on%20each.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20PAT%20on%20HQ%27s%20serial%20interface%20for%20all%20three%20LANs%20with%20standard%20access%20list%201.%20Standard%20access%20list%2099%20on%20the%20VTY%20lines%20of%20HQ%2C%20BR1%20and%20BR2%20lets%20only%20the%20HQ%20LAN%20in.%20Extended%20access%20list%20100%20on%20BR2%20blocks%20telnet%20from%20BR1%27s%20LAN%20to%20BR2%27s%20LAN%20and%20permits%20everything%20else.%20On%20HQ%2C%20BR1%20and%20BR2%3A%20SSH%20version%202%20only%20with%20the%20local%20user%20admin%20and%20secret%20NetPilot123%2C%20enable%20secret%20Cisco123%2C%20domain%20lab.local%2C%20RSA%20keys%20generated%2C%20the%20login%20banner%20Authorized%20access%20only%2C%20and%20syslog%20and%20NTP%20to%20SRV-HQ%2C%20which%20runs%20the%20syslog%20and%20NTP%20services.%20Every%20PC%20must%20ping%20every%20other%20PC%20and%20203.0.113.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=29-project-three-site-ospf-nat-acl-ssh-bottom).
