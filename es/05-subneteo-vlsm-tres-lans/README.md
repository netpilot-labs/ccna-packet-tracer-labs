# 5. Subneteo con VLSM: un bloque dividido en tres LANs: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/) · Español · [Português](../../pt/05-sub-redes-vlsm-tres-lans/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW-A, SW-B, SW-C, PC-A, PC-B, PC-C](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/topology.png)

Una /24 dividida en tres con VLSM, empezando por la LAN más grande: 100, 50 y 20 hosts en un solo router.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 1.3 (Direccionamiento IPv4 y subredes).

**v1.1, último día de examen 2 de febrero de 2027:** 1.6 (Direccionamiento IPv4 y subredes).

## Qué aprendes

- Calcular el tamaño de una subred a partir de la cantidad de hosts y darle el primer bloque a la LAN más grande
- Encontrar la primera dirección utilizable, la última y la de broadcast de una /25, una /26 y una /27
- Comprobar el plan con pings a través del router

## Descarga

| Archivo | Qué es |
|---|---|
| [`subnetting-vlsm-three-lans-start.pkt`](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/subnetting-vlsm-three-lans-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`subnetting-vlsm-three-lans-solution.pkt`](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/subnetting-vlsm-three-lans-solution.pkt) | El laboratorio terminado |
| [`subnetting-vlsm-three-lans-broken.pkt`](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/subnetting-vlsm-three-lans-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLSM%20subnetting%20lab.%20Split%20192.168.10.0%2F24%20for%20three%20LANs%20on%20one%202911%20router%20R1%3A%20LAN-A%20for%20100%20hosts%20is%20192.168.10.0%2F25%20on%20R1%20G0%2F0%2C%20LAN-B%20for%2050%20hosts%20is%20192.168.10.128%2F26%20on%20R1%20G0%2F1%2C%20LAN-C%20for%2020%20hosts%20is%20192.168.10.192%2F27%20on%20R1%20G0%2F2.%20R1%20takes%20the%20first%20usable%20address%20of%20each%20subnet.%20Each%20LAN%20has%20a%202960%20switch%20%28SW-A%2C%20SW-B%2C%20SW-C%29%20cabled%20from%20its%20R1%20port%20to%20the%20switch%20G0%2F1%2C%20and%20one%20PC%20on%20the%20switch%20F0%2F1%20%28PC-A%2C%20PC-B%2C%20PC-C%29%20with%20the%20last%20usable%20address%20of%20its%20subnet%20and%20R1%20as%20the%20default%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=05-subnetting-vlsm-three-lans-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| SW-C | 2960-24TT | Switch |
| PC-A | PC-PT | PC |
| PC-B | PC-PT | PC |
| PC-C | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Arma el plan: LAN-A /25, LAN-B /26, LAN-C /27, en ese orden a partir de 192.168.10.0.
2. En R1, dale a G0/0, G0/1 y G0/2 la primera dirección utilizable de LAN-A, LAN-B y LAN-C y actívalas.
3. Dale a PC-A 192.168.10.126/25, a PC-B 192.168.10.190/26 y a PC-C 192.168.10.222/27, cada uno con la dirección de R1 en su LAN como puerta de enlace.
4. Haz ping entre los tres PCs.

## Comprueba tu trabajo

1. En PC-A, Desktop > Command Prompt: `ping 192.168.10.190` y `ping 192.168.10.222`. Respuesta de PC-B y de PC-C.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/check-1.png)

2. En R1: `show ip interface brief`. G0/0 192.168.10.1, G0/1 192.168.10.129, G0/2 192.168.10.193, todas up/up.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/check-2.png)

3. En R1: `show ip route connected`. 192.168.10.0/25, 192.168.10.128/26 y 192.168.10.192/27 directamente conectadas.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/check-3.png)

## Trampas comunes del examen

- Asigna primero la subred más grande, o los bloques se superponen.
- La máscara tiene que coincidir en el router y en el host. Un host con una subred más chica que la de su router puede quedarse sin puerta de enlace.

<details>
<summary>Pistas</summary>

- 100 hosts necesitan 7 bits de host (126 utilizables), 50 necesitan 6 (62), 20 necesitan 5 (30).
- Una /26 que empieza en .128 termina en .191, así que su último host utilizable es .190.
- Una /27 que empieza en .192 termina en .223.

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
 description LAN-A 192.168.10.0/25
 ip address 192.168.10.1 255.255.255.128
 no shutdown
!
interface GigabitEthernet0/1
 description LAN-B 192.168.10.128/26
 ip address 192.168.10.129 255.255.255.192
 no shutdown
!
interface GigabitEthernet0/2
 description LAN-C 192.168.10.192/27
 ip address 192.168.10.193 255.255.255.224
 no shutdown
!
end
```

**SW-A**

```
hostname SW-A
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW-B**

```
hostname SW-B
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW-C**

```
hostname SW-C
!
interface FastEthernet0/1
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

1. **Síntoma:** PC-B no hace ping a PC-A ni a PC-C, pero R1 sí hace ping a PC-B. **Corrección:** Pon la puerta de enlace de PC-B en 192.168.10.129 (tenía 192.168.10.190, su propia dirección).

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/fault-1.png)

2. **Síntoma:** PC-C no hace ping a nada fuera de su LAN. **Corrección:** Pon la máscara de PC-C en 255.255.255.224 (tenía /28, que deja la puerta de enlace .193 fuera de su subred).

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../04-direccionamiento-ipv4-direcciones-privadas/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../07-direccionamiento-ipv6-link-local-eui-64/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLSM%20subnetting%20lab.%20Split%20192.168.10.0%2F24%20for%20three%20LANs%20on%20one%202911%20router%20R1%3A%20LAN-A%20for%20100%20hosts%20is%20192.168.10.0%2F25%20on%20R1%20G0%2F0%2C%20LAN-B%20for%2050%20hosts%20is%20192.168.10.128%2F26%20on%20R1%20G0%2F1%2C%20LAN-C%20for%2020%20hosts%20is%20192.168.10.192%2F27%20on%20R1%20G0%2F2.%20R1%20takes%20the%20first%20usable%20address%20of%20each%20subnet.%20Each%20LAN%20has%20a%202960%20switch%20%28SW-A%2C%20SW-B%2C%20SW-C%29%20cabled%20from%20its%20R1%20port%20to%20the%20switch%20G0%2F1%2C%20and%20one%20PC%20on%20the%20switch%20F0%2F1%20%28PC-A%2C%20PC-B%2C%20PC-C%29%20with%20the%20last%20usable%20address%20of%20its%20subnet%20and%20R1%20as%20the%20default%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=05-subnetting-vlsm-three-lans-bottom).
