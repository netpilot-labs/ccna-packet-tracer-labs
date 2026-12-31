# 4. Direccionamiento IPv4, rangos privados y la configuración IP de un cliente: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/) · Español · [Português](../../pt/04-enderecamento-ipv4-enderecos-privados/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SW2, PC-A1, PC-A2, PC-B1, Laptop-B2](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/topology.png)

Un router une dos redes privadas, 10.1.1.0/24 y 172.16.1.0/24: asigna la dirección de cada host y revisa su configuración como lo harías en un cliente real.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐ · **Tiempo:** unos 25 minutos

**CCNA 200-301 v2.0:** 1.3 (Direccionamiento IPv4 y subredes), 1.6 (Conectividad de clientes cableados e inalámbricos).

**v1.1, último día de examen 2 de febrero de 2027:** 1.6 (Direccionamiento IPv4 y subredes), 1.7 (Direcciones IPv4 privadas), 1.10 (Ajustes IP del cliente).

## Qué aprendes

- Los tres rangos IPv4 privados y dónde caen 10.x y 172.16.x
- Las direcciones de red, de host y de broadcast de una /24
- Revisar la dirección, la máscara, la puerta de enlace y el DNS de un host con `ipconfig /all`

## Descarga

| Archivo | Qué es |
|---|---|
| [`ipv4-addressing-private-ranges-client-ip-start.pkt`](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/ipv4-addressing-private-ranges-client-ip-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ipv4-addressing-private-ranges-client-ip-solution.pkt`](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/ipv4-addressing-private-ranges-client-ip-solution.pkt) | El laboratorio terminado |
| [`ipv4-addressing-private-ranges-client-ip-broken.pkt`](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/ipv4-addressing-private-ranges-client-ip-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20IPv4%20addressing%2C%20private%20ranges%20and%20client%20IP%20settings.%20One%202911%20router%20R1.%20R1%20G0%2F0%20to%20switch%20SW1%20G0%2F1%20with%20the%20LAN%2010.1.1.0%2F24%2C%20R1%20at%2010.1.1.1%2C%20PC-A1%20on%20SW1%20F0%2F1%20at%2010.1.1.10%20and%20PC-A2%20on%20SW1%20F0%2F2%20at%2010.1.1.11.%20R1%20G0%2F1%20to%20switch%20SW2%20G0%2F1%20with%20the%20LAN%20172.16.1.0%2F24%2C%20R1%20at%20172.16.1.1%2C%20PC-B1%20on%20SW2%20F0%2F1%20at%20172.16.1.10%20and%20Laptop-B2%20on%20SW2%20F0%2F2%20at%20172.16.1.11.%20SW1%20and%20SW2%20are%202960%20switches.%20Every%20host%20uses%20its%20LAN%27s%20.1%20as%20the%20default%20gateway%20and%2010.1.1.1%20as%20the%20DNS%20server.%20Every%20host%20must%20ping%20every%20other%20host.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=04-ipv4-addressing-private-ranges-client-ip-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| Laptop-B2 | Laptop-PT | Laptop |

## Tareas

Abre el archivo de inicio y:

1. En R1, pon 10.1.1.1/24 en G0/0 y 172.16.1.1/24 en G0/1 y activa las dos.
2. Dale a PC-A1 y PC-A2 10.1.1.10 y .11, a PC-B1 y Laptop-B2 172.16.1.10 y .11, cada uno con el .1 de su LAN como puerta de enlace y 10.1.1.1 como DNS.
3. En cada host, ejecuta `ipconfig /all` y anota su dirección, su máscara y su puerta de enlace.
4. Haz ping a través del router desde cada LAN hacia la otra.

## Comprueba tu trabajo

1. En PC-A1, Desktop > Command Prompt: `ping 172.16.1.10` y `ping 172.16.1.11`. Respuesta de los dos hosts de la otra LAN.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/check-1.png)

2. En PC-B1: `ipconfig /all`. Dirección IPv4 172.16.1.10, máscara 255.255.255.0, puerta de enlace 172.16.1.1, DNS 10.1.1.1.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/check-2.png)

3. En R1: `show ip interface brief`. G0/0 10.1.1.1 y G0/1 172.16.1.1, las dos up/up.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/check-3.png)

## Trampas comunes del examen

- 172.32.0.1 no es privada: el rango 172 termina en 172.31.255.255.
- En una /24 la primera dirección es la de red y la última la de broadcast. Ninguna de las dos va en un host.

<details>
<summary>Pistas</summary>

- Los rangos privados son 10.0.0.0/8, 172.16.0.0/12 y 192.168.0.0/16.
- Un host con la dirección correcta y la puerta de enlace equivocada igual hace ping dentro de su LAN.
- `ipconfig /all` en un PC de Packet Tracer muestra los mismos campos que en Windows.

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
 description LAN A 10.1.1.0/24
 ip address 10.1.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 description LAN B 172.16.1.0/24
 ip address 172.16.1.1 255.255.255.0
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
!
interface FastEthernet0/2
 switchport mode access
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
!
interface FastEthernet0/2
 switchport mode access
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC-A2 no hace ping a nada, ni siquiera a PC-A1. **Corrección:** Dale a PC-A2 10.1.1.11 (tenía 10.1.2.11, fuera de su LAN).

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/fault-1.png)

2. **Síntoma:** PC-B1 hace ping a Laptop-B2 pero a nada de 10.1.1.0/24. **Corrección:** Pon la puerta de enlace de PC-B1 en 172.16.1.1 (tenía 172.16.1.254).

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../02-cables-interfaces-velocidad-duplex/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../05-subneteo-vlsm-tres-lans/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20IPv4%20addressing%2C%20private%20ranges%20and%20client%20IP%20settings.%20One%202911%20router%20R1.%20R1%20G0%2F0%20to%20switch%20SW1%20G0%2F1%20with%20the%20LAN%2010.1.1.0%2F24%2C%20R1%20at%2010.1.1.1%2C%20PC-A1%20on%20SW1%20F0%2F1%20at%2010.1.1.10%20and%20PC-A2%20on%20SW1%20F0%2F2%20at%2010.1.1.11.%20R1%20G0%2F1%20to%20switch%20SW2%20G0%2F1%20with%20the%20LAN%20172.16.1.0%2F24%2C%20R1%20at%20172.16.1.1%2C%20PC-B1%20on%20SW2%20F0%2F1%20at%20172.16.1.10%20and%20Laptop-B2%20on%20SW2%20F0%2F2%20at%20172.16.1.11.%20SW1%20and%20SW2%20are%202960%20switches.%20Every%20host%20uses%20its%20LAN%27s%20.1%20as%20the%20default%20gateway%20and%2010.1.1.1%20as%20the%20DNS%20server.%20Every%20host%20must%20ping%20every%20other%20host.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=04-ipv4-addressing-private-ranges-client-ip-bottom).
