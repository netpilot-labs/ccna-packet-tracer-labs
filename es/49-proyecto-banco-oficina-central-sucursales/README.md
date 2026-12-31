# 49. Proyecto: la oficina central de un banco y sus sucursales: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/49-project-bank-head-office-branches/) · Español · [Português](../../pt/49-projeto-banco-matriz-e-agencias/)

![Espacio de trabajo de Packet Tracer del laboratorio: HQ, BR1, BR2, ISP, SW-HQ, SW-BR1, SW-BR2, SRV-BANK, SRV-NET, PC-LOAN, PC-TELLER, PC-BR1, PC-BR2](../../4-network-services-and-security/49-project-bank-head-office-branches/images/topology.png)

La oficina central de un banco y dos sucursales desde un solo /24: VLSM, router-on-a-stick, OSPF por enlaces seriales, PAT a internet, dos ACL extendidas y port security.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐⭐ · **Tiempo:** unos 120 minutos

**CCNA 200-301 v2.0:** 3.3 (OSPFv2 y OSPFv3 de área única), 4.3 (NAT y PAT), 4.6 (Listas de control de acceso IPv4).

**v1.1, último día de examen 2 de febrero de 2027:** 1.6 (Direccionamiento IPv4 y subredes), 2.1 (VLANs), 3.4 (OSPFv2 de área única), 4.1 (NAT), 5.6 (Listas de control de acceso).

## Qué aprendes

- Dividir un /24 en cinco subredes del tamaño adecuado
- Unir VLAN, OSPF, una ruta por defecto y PAT en una sola red
- Proteger una VLAN de servidores con una ACL y los puertos de caja con port security

## Descarga

| Archivo | Qué es |
|---|---|
| [`project-bank-head-office-branches-start.pkt`](../../4-network-services-and-security/49-project-bank-head-office-branches/project-bank-head-office-branches-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`project-bank-head-office-branches-solution.pkt`](../../4-network-services-and-security/49-project-bank-head-office-branches/project-bank-head-office-branches-solution.pkt) | El laboratorio terminado |
| [`project-bank-head-office-branches-broken.pkt`](../../4-network-services-and-security/49-project-bank-head-office-branches/project-bank-head-office-branches-broken.pkt) | El laboratorio terminado con 4 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20bank%20network%20project%20with%20a%20head%20office%20and%20two%20branches.%20Three%20ISR%204331%20routers%20HQ%2C%20BR1%20and%20BR2%2C%20one%202911%20router%20ISP%2C%20three%202960%20switches%20SW-HQ%2C%20SW-BR1%20and%20SW-BR2%2C%20two%20servers%20SRV-BANK%20and%20SRV-NET%2C%20and%20four%20PCs%20PC-TELLER%2C%20PC-LOAN%2C%20PC-BR1%20and%20PC-BR2.%20HQ%20Serial0%2F1%2F0%20to%20BR1%20Serial0%2F1%2F0%20and%20HQ%20Serial0%2F1%2F1%20to%20BR2%20Serial0%2F1%2F0%2C%20each%20router%20with%20a%20NIM-2T.%20HQ%20G0%2F0%2F0%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20SRV-NET%2C%20HQ%20G0%2F0%2F1%20to%20SW-HQ%20G0%2F1%2C%20BR1%20G0%2F0%2F0%20to%20SW-BR1%20G0%2F1%20and%20BR2%20G0%2F0%2F0%20to%20SW-BR2%20G0%2F1.%20PC-TELLER%20on%20SW-HQ%20F0%2F1%2C%20PC-LOAN%20on%20SW-HQ%20F0%2F2%2C%20SRV-BANK%20on%20SW-HQ%20F0%2F3%2C%20PC-BR1%20on%20SW-BR1%20F0%2F1%20and%20PC-BR2%20on%20SW-BR2%20F0%2F1.%20The%20bank%27s%20block%2010.20.0.0%2F24%20is%20split%20with%20VLSM%3A%20VLAN%2010%20TELLERS%2010.20.0.0%2F26%20%28HQ%20.1%2C%20PC-TELLER%20.11%29%2C%20VLAN%2020%20LOANS%2010.20.0.64%2F27%20%28HQ%20.65%2C%20PC-LOAN%20.75%29%2C%20VLAN%2050%20SERVERS%2010.20.0.96%2F28%20%28HQ%20.97%2C%20SRV-BANK%20.100%29%2C%20branch%201%20LAN%2010.20.0.128%2F26%20%28BR1%20.129%2C%20PC-BR1%20.139%29%20and%20branch%202%20LAN%2010.20.0.192%2F26%20%28BR2%20.193%2C%20PC-BR2%20.203%29.%20HQ%20routes%20the%20three%20VLANs%20with%20router-on-a-stick%20on%20G0%2F0%2F1.10%2C%20G0%2F0%2F1.20%20and%20G0%2F0%2F1.50%2C%20and%20SW-HQ%20G0%2F1%20is%20the%20trunk%20for%20VLANs%2010%2C%2020%20and%2050.%20WAN%20links%3A%20HQ%20to%20BR1%2010.20.255.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%20and%20HQ%20to%20BR2%2010.20.255.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29.%20HQ%20G0%2F0%2F0%20is%20203.0.113.2%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.1%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-NET%20is%20198.51.100.10%20with%20a%20web%20page.%20Every%20host%20uses%20its%20router%27s%20address%20as%20the%20gateway%20and%20SRV-BANK%2010.20.0.100%20as%20DNS%20server.%20SRV-BANK%20runs%20DNS%20with%20an%20A%20record%20www.bank.lab%20to%2010.20.0.100%20and%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20bank.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20with%20all%20their%20inside%20networks%20in%20area%200.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20ISP%20has%20no%20route%20to%2010.20.0.0%2F24.%20PAT%20on%20HQ%20G0%2F0%2F0%20for%20access%20list%201%2C%20which%20permits%2010.20.0.0%200.0.0.255%2C%20with%20the%20three%20subinterfaces%20and%20both%20serial%20interfaces%20as%20NAT%20inside.%20Named%20extended%20access%20list%20TELLERS-IN%2C%20inbound%20on%20HQ%20G0%2F0%2F1.10%3A%20deny%20ip%2010.20.0.0%200.0.0.63%2010.20.0.64%200.0.0.31%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20SERVERS-OUT%2C%20outbound%20on%20HQ%20G0%2F0%2F1.50%3A%20permit%20tcp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20www%2C%20then%20permit%20udp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20domain%2C%20then%20deny%20ip%20any%20any.%20SW-HQ%20F0%2F1%20and%20F0%2F2%20have%20port%20security%20with%20maximum%201%2C%20sticky%20learning%20and%20violation%20restrict.%20Leave%20the%20sticky%20addresses%20to%20be%20learned.%20Every%20PC%20opens%20www.bank.lab%20and%20http%3A%2F%2F198.51.100.10.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=49-project-bank-head-office-branches-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| HQ | ISR4331 | Router |
| BR1 | ISR4331 | Router |
| BR2 | ISR4331 | Router |
| ISP | 2911 | Router |
| SW-HQ | 2960-24TT | Switch |
| SW-BR1 | 2960-24TT | Switch |
| SW-BR2 | 2960-24TT | Switch |
| SRV-BANK | Server-PT | Server |
| SRV-NET | Server-PT | Server |
| PC-LOAN | PC-PT | PC |
| PC-TELLER | PC-PT | PC |
| PC-BR1 | PC-PT | PC |
| PC-BR2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la oficina central: TELLERS VLAN 10 10.20.0.0/26 (HQ .1, PC-TELLER .11), LOANS VLAN 20 10.20.0.64/27 (HQ .65, PC-LOAN .75) y SERVERS VLAN 50 10.20.0.96/28 (HQ .97, SRV-BANK .100). En HQ usa G0/0/1.10, .20 y .50. SW-HQ G0/1 es el trunk y F0/1 a F0/3 los puertos de acceso.
2. Direcciona las sucursales: BR1 10.20.0.128/26 (BR1 .129, PC-BR1 .139) y BR2 10.20.0.192/26 (BR2 .193, PC-BR2 .203). Cada host usa su router como puerta de enlace y 10.20.0.100 como servidor DNS.
3. Direcciona los enlaces: HQ S0/1/0 10.20.255.1/30 a BR1 .2, HQ S0/1/1 10.20.255.5/30 a BR2 .6 (HQ es el extremo DCE: `clock rate 64000` en los dos), HQ G0/0/0 203.0.113.2/30 a ISP G0/0 .1, e ISP G0/1 198.51.100.1/24 a SRV-NET .10, puerta de enlace 198.51.100.1.
4. Configura OSPF, proceso 1 área 0, en HQ, BR1 y BR2 para las redes internas. En HQ, `ip route 0.0.0.0 0.0.0.0 203.0.113.1` y `default-information originate`. En SRV-BANK, un registro A www.bank.lab a 10.20.0.100 y una página web. En SRV-NET, una página web.
5. En HQ, PAT: `access-list 1 permit 10.20.0.0 0.0.0.255`, `ip nat inside` en las tres subinterfaces y las dos interfaces seriales, `ip nat outside` en G0/0/0, e `ip nat inside source list 1 interface g0/0/0 overload`.
6. En HQ, TELLERS-IN de entrada en G0/0/1.10 deniega ip de 10.20.0.0 0.0.0.63 a 10.20.0.64 0.0.0.31 y permite el resto. SERVERS-OUT de salida en G0/0/1.50 permite tcp www y udp domain de 10.20.0.0 0.0.0.255 al host 10.20.0.100 y deniega el resto.
7. En SW-HQ F0/1 y F0/2: `switchport port-security`, máximo 1, sticky y violación restrict.

## Comprueba tu trabajo

1. En PC-BR1, Desktop > Web Browser: `http://www.bank.lab`. Luego Command Prompt: `ping 10.20.0.100`. Se abre la página Welcome to the bank. El ping recibe Destination host unreachable de 10.20.255.1: SERVERS-OUT permite solo web y DNS.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-1b.png)

2. En PC-TELLER, Command Prompt: `ping 10.20.0.75`, luego `ping 10.20.0.139`. El ping a PC-LOAN recibe Destination host unreachable de 10.20.0.1 (TELLERS-IN). PC-BR1 responde. El primer ping puede perderse.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-2.png)

3. En PC-BR2, Web Browser: `http://198.51.100.10`. Justo después, en HQ: `show ip nat translations`. Se abre la página de SRV-NET, y una entrada TCP traduce 10.20.0.203 a 203.0.113.2.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-3b.png)

## Trampas comunes del examen

- En router-on-a-stick la ACL va en la subinterfaz, no en G0/0/1.
- La ruta por defecto llega a las sucursales solo con `default-information originate` en HQ.

<details>
<summary>Pistas</summary>

- Divide primero las redes más grandes: tres /26, luego el /27 y luego el /28.
- Cada camino interno necesita `ip nat inside`, también los enlaces seriales a las sucursales.
- Un nombre que no abre mientras la dirección sí abre apunta al DNS, o a una ACL que lo bloquea.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**HQ**

```
hostname HQ
ip access-list extended TELLERS-IN
 deny ip 10.20.0.0 0.0.0.63 10.20.0.64 0.0.0.31
 permit ip any any
ip access-list extended SERVERS-OUT
 permit tcp 10.20.0.0 0.0.0.255 host 10.20.0.100 eq www
 permit udp 10.20.0.0 0.0.0.255 host 10.20.0.100 eq domain
 deny ip any any
access-list 1 permit 10.20.0.0 0.0.0.255
interface GigabitEthernet0/0/0
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
interface GigabitEthernet0/0/1
 no shutdown
interface GigabitEthernet0/0/1.10
 encapsulation dot1Q 10
 ip address 10.20.0.1 255.255.255.192
 ip access-group TELLERS-IN in
 ip nat inside
interface GigabitEthernet0/0/1.20
 encapsulation dot1Q 20
 ip address 10.20.0.65 255.255.255.224
 ip nat inside
interface GigabitEthernet0/0/1.50
 encapsulation dot1Q 50
 ip address 10.20.0.97 255.255.255.240
 ip access-group SERVERS-OUT out
 ip nat inside
interface Serial0/1/0
 ip address 10.20.255.1 255.255.255.252
 clock rate 64000
 ip nat inside
 no shutdown
interface Serial0/1/1
 ip address 10.20.255.5 255.255.255.252
 clock rate 64000
 ip nat inside
 no shutdown
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
router ospf 1
 network 10.20.0.0 0.0.0.63 area 0
 network 10.20.0.64 0.0.0.31 area 0
 network 10.20.0.96 0.0.0.15 area 0
 network 10.20.255.0 0.0.0.3 area 0
 network 10.20.255.4 0.0.0.3 area 0
 default-information originate
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

**BR1**

```
hostname BR1
interface GigabitEthernet0/0/0
 ip address 10.20.0.129 255.255.255.192
 no shutdown
interface Serial0/1/0
 ip address 10.20.255.2 255.255.255.252
 no shutdown
router ospf 1
 network 10.20.0.128 0.0.0.63 area 0
 network 10.20.255.0 0.0.0.3 area 0
```

**BR2**

```
hostname BR2
interface GigabitEthernet0/0/0
 ip address 10.20.0.193 255.255.255.192
 no shutdown
interface Serial0/1/0
 ip address 10.20.255.6 255.255.255.252
 no shutdown
router ospf 1
 network 10.20.0.192 0.0.0.63 area 0
 network 10.20.255.4 0.0.0.3 area 0
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
```

**SW-HQ**

```
hostname SW-HQ
vlan 10
 name TELLERS
vlan 20
 name LOANS
vlan 50
 name SERVERS
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 50
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,50
```

**SW-BR1**

```
hostname SW-BR1
interface FastEthernet0/1
 switchport mode access
interface GigabitEthernet0/1
 switchport mode access
```

**SW-BR2**

```
hostname SW-BR2
interface FastEthernet0/1
 switchport mode access
interface GigabitEthernet0/1
 switchport mode access
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC-BR2 no llega a nada más allá de BR2. `show ip ospf neighbor` en HQ muestra solo BR1. **Corrección:** En BR2, dentro de `router ospf 1`, `no network 10.20.255.4 0.0.0.3 area 1` y `network 10.20.255.4 0.0.0.3 area 0`.

   ![Síntoma 1](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-1.png)

   ![Síntoma 1](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-1b.png)

2. **Síntoma:** PC-BR1 no abre http://198.51.100.10, y PC-TELLER sí. `show access-lists` en HQ tiene la wildcard 0.0.0.127 en la lista 1. **Corrección:** En HQ, `no access-list 1` y `access-list 1 permit 10.20.0.0 0.0.0.255`.

   ![Síntoma 2](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-2.png)

   ![Síntoma 2](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-2b.png)

3. **Síntoma:** En PC-TELLER www.bank.lab deja el navegador en blanco, pero `http://10.20.0.100` abre. `show access-lists` en HQ tiene bootps en SERVERS-OUT. **Corrección:** En HQ, dentro de `ip access-list extended SERVERS-OUT`, `no 20` y `20 permit udp 10.20.0.0 0.0.0.255 host 10.20.0.100 eq domain`.

   ![Síntoma 3](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-3.png)

   ![Síntoma 3](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-3b.png)

4. **Síntoma:** PC-TELLER hace ping a PC-LOAN en 10.20.0.75. `show ip interface g0/0/1.10` en HQ muestra TELLERS-IN como lista de salida (outgoing). **Corrección:** En HQ G0/0/1.10, `no ip access-group TELLERS-IN out` e `ip access-group TELLERS-IN in`.

   ![Síntoma 4](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-4.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../39-proyecto-granja-de-servidores-dhcp-dns-web-ftp-correo/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../36-snmp-y-syslog/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20bank%20network%20project%20with%20a%20head%20office%20and%20two%20branches.%20Three%20ISR%204331%20routers%20HQ%2C%20BR1%20and%20BR2%2C%20one%202911%20router%20ISP%2C%20three%202960%20switches%20SW-HQ%2C%20SW-BR1%20and%20SW-BR2%2C%20two%20servers%20SRV-BANK%20and%20SRV-NET%2C%20and%20four%20PCs%20PC-TELLER%2C%20PC-LOAN%2C%20PC-BR1%20and%20PC-BR2.%20HQ%20Serial0%2F1%2F0%20to%20BR1%20Serial0%2F1%2F0%20and%20HQ%20Serial0%2F1%2F1%20to%20BR2%20Serial0%2F1%2F0%2C%20each%20router%20with%20a%20NIM-2T.%20HQ%20G0%2F0%2F0%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20SRV-NET%2C%20HQ%20G0%2F0%2F1%20to%20SW-HQ%20G0%2F1%2C%20BR1%20G0%2F0%2F0%20to%20SW-BR1%20G0%2F1%20and%20BR2%20G0%2F0%2F0%20to%20SW-BR2%20G0%2F1.%20PC-TELLER%20on%20SW-HQ%20F0%2F1%2C%20PC-LOAN%20on%20SW-HQ%20F0%2F2%2C%20SRV-BANK%20on%20SW-HQ%20F0%2F3%2C%20PC-BR1%20on%20SW-BR1%20F0%2F1%20and%20PC-BR2%20on%20SW-BR2%20F0%2F1.%20The%20bank%27s%20block%2010.20.0.0%2F24%20is%20split%20with%20VLSM%3A%20VLAN%2010%20TELLERS%2010.20.0.0%2F26%20%28HQ%20.1%2C%20PC-TELLER%20.11%29%2C%20VLAN%2020%20LOANS%2010.20.0.64%2F27%20%28HQ%20.65%2C%20PC-LOAN%20.75%29%2C%20VLAN%2050%20SERVERS%2010.20.0.96%2F28%20%28HQ%20.97%2C%20SRV-BANK%20.100%29%2C%20branch%201%20LAN%2010.20.0.128%2F26%20%28BR1%20.129%2C%20PC-BR1%20.139%29%20and%20branch%202%20LAN%2010.20.0.192%2F26%20%28BR2%20.193%2C%20PC-BR2%20.203%29.%20HQ%20routes%20the%20three%20VLANs%20with%20router-on-a-stick%20on%20G0%2F0%2F1.10%2C%20G0%2F0%2F1.20%20and%20G0%2F0%2F1.50%2C%20and%20SW-HQ%20G0%2F1%20is%20the%20trunk%20for%20VLANs%2010%2C%2020%20and%2050.%20WAN%20links%3A%20HQ%20to%20BR1%2010.20.255.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%20and%20HQ%20to%20BR2%2010.20.255.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29.%20HQ%20G0%2F0%2F0%20is%20203.0.113.2%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.1%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-NET%20is%20198.51.100.10%20with%20a%20web%20page.%20Every%20host%20uses%20its%20router%27s%20address%20as%20the%20gateway%20and%20SRV-BANK%2010.20.0.100%20as%20DNS%20server.%20SRV-BANK%20runs%20DNS%20with%20an%20A%20record%20www.bank.lab%20to%2010.20.0.100%20and%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20bank.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20with%20all%20their%20inside%20networks%20in%20area%200.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20ISP%20has%20no%20route%20to%2010.20.0.0%2F24.%20PAT%20on%20HQ%20G0%2F0%2F0%20for%20access%20list%201%2C%20which%20permits%2010.20.0.0%200.0.0.255%2C%20with%20the%20three%20subinterfaces%20and%20both%20serial%20interfaces%20as%20NAT%20inside.%20Named%20extended%20access%20list%20TELLERS-IN%2C%20inbound%20on%20HQ%20G0%2F0%2F1.10%3A%20deny%20ip%2010.20.0.0%200.0.0.63%2010.20.0.64%200.0.0.31%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20SERVERS-OUT%2C%20outbound%20on%20HQ%20G0%2F0%2F1.50%3A%20permit%20tcp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20www%2C%20then%20permit%20udp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20domain%2C%20then%20deny%20ip%20any%20any.%20SW-HQ%20F0%2F1%20and%20F0%2F2%20have%20port%20security%20with%20maximum%201%2C%20sticky%20learning%20and%20violation%20restrict.%20Leave%20the%20sticky%20addresses%20to%20be%20learned.%20Every%20PC%20opens%20www.bank.lab%20and%20http%3A%2F%2F198.51.100.10.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=49-project-bank-head-office-branches-bottom).
