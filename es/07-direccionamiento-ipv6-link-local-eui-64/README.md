# 7. Direccionamiento IPv6: global, link-local, local única y EUI-64: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/) · Español · [Português](../../pt/07-enderecamento-ipv6-link-local-eui-64/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SW2, PC1, PC2](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/topology.png)

Un router, dos LANs IPv6: una dirección global, una local única y una link-local en una interfaz, y una dirección EUI-64 en la otra.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 1.4 (Direccionamiento y prefijos IPv6).

**v1.1, último día de examen 2 de febrero de 2027:** 1.8 (Direccionamiento y prefijo IPv6), 1.9 (Tipos de dirección IPv6).

## Qué aprendes

- Direcciones unicast globales, locales únicas y link-local lado a lado
- Cómo EUI-64 arma el ID de interfaz a partir de la dirección MAC
- Por qué una puerta de enlace link-local sirve para todos los hosts de una LAN

## Descarga

| Archivo | Qué es |
|---|---|
| [`ipv6-addressing-link-local-eui64-start.pkt`](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/ipv6-addressing-link-local-eui64-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ipv6-addressing-link-local-eui64-solution.pkt`](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/ipv6-addressing-link-local-eui64-solution.pkt) | El laboratorio terminado |
| [`ipv6-addressing-link-local-eui64-broken.pkt`](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/ipv6-addressing-link-local-eui64-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20IPv6%20addressing%20lab.%20One%202911%20router%20R1%20with%20ipv6%20unicast-routing.%20R1%20G0%2F0%20to%202960%20switch%20SW1%20G0%2F1%3A%20global%202001%3Adb8%3Aacad%3A1%3A%3A1%2F64%2C%20unique%20local%20fd00%3Aacad%3A1%3A%3A1%2F64%20and%20link-local%20fe80%3A%3A1.%20R1%20G0%2F1%20to%202960%20switch%20SW2%20G0%2F1%3A%20global%20from%202001%3Adb8%3Aacad%3A2%3A%3A%2F64%20with%20eui-64%20and%20link-local%20fe80%3A%3A1.%20PC1%20on%20SW1%20F0%2F1%20has%20the%20static%20address%202001%3Adb8%3Aacad%3A1%3A%3A10%2F64%20and%20PC2%20on%20SW2%20F0%2F1%20has%202001%3Adb8%3Aacad%3A2%3A%3A10%2F64%2C%20both%20with%20the%20gateway%20fe80%3A%3A1.%20PC1%20must%20ping%20PC2%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=07-ipv6-addressing-link-local-eui64-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En R1, activa `ipv6 unicast-routing`.
2. En R1 G0/0, agrega 2001:db8:acad:1::1/64, fd00:acad:1::1/64 y `ipv6 address fe80::1 link-local`. Activa la interfaz con `no shutdown`.
3. En R1 G0/1, agrega `ipv6 address 2001:db8:acad:2::/64 eui-64` y la link-local fe80::1. Activa la interfaz con `no shutdown`.
4. Dale a PC1 2001:db8:acad:1::10/64 y a PC2 2001:db8:acad:2::10/64, los dos con la puerta de enlace fe80::1.
5. Haz ping a PC2 desde PC1.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ping 2001:db8:acad:2::10`. Respuesta de PC2.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/check-1.png)

2. En R1: `show ipv6 interface brief`. G0/0 con FE80::1, 2001:DB8:ACAD:1::1 y FD00:ACAD:1::1. G0/1 con FE80::1 y 2001:DB8:ACAD:2::1: Packet Tracer arma esta dirección EUI-64 a partir de la link-local que pusiste a mano, no de la MAC.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/check-2.png)

3. En PC2: `ipconfig`. Dirección IPv6 2001:db8:acad:2::10 y puerta de enlace FE80::1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/check-3.png)

## Trampas comunes del examen

- fe80::/10 nunca sale del enlace, fd00::/8 es el rango local único, 2000::/3 es global.
- `::` puede reemplazar un grupo seguido de ceros una sola vez en una dirección.

<details>
<summary>Pistas</summary>

- EUI-64 parte la MAC de 48 bits, inserta FFFE en el medio e invierte el séptimo bit.
- La misma link-local fe80::1 puede estar en todas las interfaces: solo tiene que ser única en su propio enlace.
- Sin `ipv6 unicast-routing` el router responde pings pero no reenvía nada.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 description to SW1
 no shutdown
 ipv6 address 2001:db8:acad:1::1/64
 ipv6 address fd00:acad:1::1/64
 ipv6 address fe80::1 link-local
!
interface GigabitEthernet0/1
 description to SW2
 no shutdown
 ipv6 address 2001:db8:acad:2::/64 eui-64
 ipv6 address fe80::1 link-local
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
interface GigabitEthernet0/1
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
interface GigabitEthernet0/1
 switchport mode access
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC1 hace ping a fe80::1 y a 2001:db8:acad:1::1 pero no a PC2. **Corrección:** En R1, `ipv6 unicast-routing`.

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/fault-1.png)

2. **Síntoma:** Después de esa corrección PC1 sigue sin llegar a PC2, e `ipconfig` en PC2 muestra la puerta de enlace FE80::2. **Corrección:** Pon la puerta de enlace IPv6 de PC2 en fe80::1 (tenía fe80::2).

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../05-subneteo-vlsm-tres-lans/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../08-redes-inalambricas-wifi-ssid-canales/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20IPv6%20addressing%20lab.%20One%202911%20router%20R1%20with%20ipv6%20unicast-routing.%20R1%20G0%2F0%20to%202960%20switch%20SW1%20G0%2F1%3A%20global%202001%3Adb8%3Aacad%3A1%3A%3A1%2F64%2C%20unique%20local%20fd00%3Aacad%3A1%3A%3A1%2F64%20and%20link-local%20fe80%3A%3A1.%20R1%20G0%2F1%20to%202960%20switch%20SW2%20G0%2F1%3A%20global%20from%202001%3Adb8%3Aacad%3A2%3A%3A%2F64%20with%20eui-64%20and%20link-local%20fe80%3A%3A1.%20PC1%20on%20SW1%20F0%2F1%20has%20the%20static%20address%202001%3Adb8%3Aacad%3A1%3A%3A10%2F64%20and%20PC2%20on%20SW2%20F0%2F1%20has%202001%3Adb8%3Aacad%3A2%3A%3A10%2F64%2C%20both%20with%20the%20gateway%20fe80%3A%3A1.%20PC1%20must%20ping%20PC2%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=07-ipv6-addressing-link-local-eui64-bottom).
