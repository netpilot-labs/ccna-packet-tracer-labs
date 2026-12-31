# 1. Tu primera red: cableado, CLI básica y ping: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/) · Español · [Português](../../pt/01-primeira-rede-cabeamento-cli-basica-ping/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, PC1, PC2](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/topology.png)

Un router, un switch y dos PCs: la primera red que arma todo estudiante de CCNA, configurada desde la CLI.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐ · **Tiempo:** unos 20 minutos

**CCNA 200-301 v2.0:** 1.3 (Direccionamiento IPv4 y subredes), 2.4 (Conectividad de capa 2 y 3 con show, ping y traceroute).

**v1.1, último día de examen 2 de febrero de 2027:** 1.1 (Componentes de red), 1.6 (Direccionamiento IPv4 y subredes).

## Qué aprendes

- Moverte entre los modos usuario, privilegiado y de configuración en IOS
- Configurar un hostname, un banner y la dirección de una interfaz
- Darle a un switch una dirección de administración y probar la LAN con ping

## Descarga

| Archivo | Qué es |
|---|---|
| [`first-network-cli-basics-start.pkt`](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/first-network-cli-basics-start.pkt) | Dispositivos colocados y cableados, sin configurar: haz aquí las tareas |
| [`first-network-cli-basics-solution.pkt`](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/first-network-cli-basics-solution.pkt) | El laboratorio terminado |
| [`first-network-cli-basics-broken.pkt`](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/first-network-cli-basics-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20first%20network%20with%20CLI%20basics.%20One%202911%20router%20R1%20and%20one%202960%20switch%20SW1%2C%20with%20R1%20G0%2F0%20cabled%20to%20SW1%20G0%2F1.%20Two%20PCs%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20The%20LAN%20is%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%20with%20the%20description%20LAN%2C%20PC1%20is%20192.168.1.10%20and%20PC2%20is%20192.168.1.11%2C%20both%20with%20the%20default%20gateway%20192.168.1.1.%20SW1%20has%20the%20management%20address%20192.168.1.2%20on%20VLAN%201%20and%20the%20default%20gateway%20192.168.1.1.%20Both%20devices%20have%20a%20hostname%2C%20a%20banner%20motd%20that%20says%20Authorized%20access%20only%2C%20and%20no%20ip%20domain-lookup.%20Every%20device%20must%20ping%20every%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=01-first-network-cli-basics-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En R1 y SW1, configura el hostname, `no ip domain-lookup` y un `banner motd` que diga Authorized access only.
2. En R1 G0/0, pon 192.168.1.1/24, la descripción LAN y `no shutdown`.
3. En SW1, dale a la interfaz VLAN 1 la dirección 192.168.1.2/24, actívala y configura `ip default-gateway 192.168.1.1`.
4. Dale a PC1 192.168.1.10/24 y a PC2 192.168.1.11/24, los dos con la puerta de enlace 192.168.1.1.
5. Haz ping a todos los equipos desde PC1 y luego guarda las configuraciones con `copy running-config startup-config`.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ping 192.168.1.1` y `ping 192.168.1.11`. Respuesta de R1 y de PC2.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/check-1.png)

2. En SW1: `ping 192.168.1.1`. Success rate de 80 o 100 por ciento (el primer paquete se puede perder por ARP).

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/check-2.png)

3. En R1: `show ip interface brief`. G0/0 up/up con 192.168.1.1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/check-3.png)

## Trampas comunes del examen

- `ip default-gateway` es para un switch que no enruta. Un router nunca lo necesita.
- `show ip interface brief` muestra administratively down para una interfaz apagada y down para un cable que falta. Son dos arreglos distintos.

<details>
<summary>Pistas</summary>

- Las interfaces del router están apagadas hasta que escribes `no shutdown`. Los puertos del switch vienen activos.
- La dirección propia del switch va en la interfaz VLAN 1, no en un puerto.
- `no ip domain-lookup` evita que un comando mal escrito se quede colgado mientras IOS lo busca como nombre de host.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
no ip domain-lookup
banner motd ^Authorized access only^
!
interface GigabitEthernet0/0
 description LAN
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
no ip domain-lookup
banner motd ^Authorized access only^
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** Ningún PC hace ping a 192.168.1.1, y `show ip interface brief` en R1 muestra G0/0 administratively down. **Corrección:** En R1 G0/0, `no shutdown`.

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/fault-1.png)

2. **Síntoma:** PC2 no hace ping a nada en la LAN. **Corrección:** Dale a PC2 la dirección 192.168.1.11 (tenía 192.168.2.11, otra subred).

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[Todos los laboratorios CCNA](../README.md) · [Siguiente →](../02-cables-interfaces-velocidad-duplex/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20first%20network%20with%20CLI%20basics.%20One%202911%20router%20R1%20and%20one%202960%20switch%20SW1%2C%20with%20R1%20G0%2F0%20cabled%20to%20SW1%20G0%2F1.%20Two%20PCs%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20The%20LAN%20is%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%20with%20the%20description%20LAN%2C%20PC1%20is%20192.168.1.10%20and%20PC2%20is%20192.168.1.11%2C%20both%20with%20the%20default%20gateway%20192.168.1.1.%20SW1%20has%20the%20management%20address%20192.168.1.2%20on%20VLAN%201%20and%20the%20default%20gateway%20192.168.1.1.%20Both%20devices%20have%20a%20hostname%2C%20a%20banner%20motd%20that%20says%20Authorized%20access%20only%2C%20and%20no%20ip%20domain-lookup.%20Every%20device%20must%20ping%20every%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=01-first-network-cli-basics-bottom).
