# 2. Cables e interfaces: velocidad, dúplex y errores de interfaz: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/) · Español · [Português](../../pt/02-cabos-interfaces-velocidade-duplex/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, SW2, PC1, PC2](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/topology.png)

Dos switches unidos con un cable cruzado y dos PCs: configura velocidad y dúplex a mano, apaga los puertos que no usas y lee los contadores de la interfaz.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐ · **Tiempo:** unos 25 minutos

**CCNA 200-301 v2.0:** 1.1 (Problemas de interfaz y cable).

**v1.1, último día de examen 2 de febrero de 2027:** 1.3 (Tipos de interfaz y cableado), 1.4 (Problemas de interfaz y cable).

## Qué aprendes

- Elegir el cable para cada enlace: directo hacia un PC, cruzado entre dos switches
- Configurar velocidad y dúplex y leerlos en `show interfaces status`
- Detectar un desajuste de dúplex y un puerto apagado en la salida de la interfaz

## Descarga

| Archivo | Qué es |
|---|---|
| [`cables-interfaces-speed-duplex-start.pkt`](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/cables-interfaces-speed-duplex-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`cables-interfaces-speed-duplex-solution.pkt`](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/cables-interfaces-speed-duplex-solution.pkt) | El laboratorio terminado |
| [`cables-interfaces-speed-duplex-broken.pkt`](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/cables-interfaces-speed-duplex-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20cables%2C%20interfaces%2C%20speed%20and%20duplex.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20F0%2F24%20to%20SW2%20F0%2F24%20with%20a%20copper%20cross-over%20cable.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1%20with%20straight-through%20cables%2C%20addresses%20192.168.1.10%20and%20192.168.1.11%20in%20192.168.1.0%2F24.%20On%20both%20switches%20F0%2F24%20has%20speed%20100%2C%20duplex%20full%20and%20the%20description%20link%20to%20the%20other%20switch%2C%20and%20the%20unused%20ports%20F0%2F2%20to%20F0%2F23%20are%20shut%20down.%20PC1%20must%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=02-cables-interfaces-speed-duplex-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Revisa los cables: los PCs con cable directo, F0/24 con F0/24 con cable cruzado.
2. En los dos switches, configura F0/24 con `speed 100` y `duplex full` y una descripción.
3. Apaga los puertos sin uso F0/2 a F0/23 con `interface range`.
4. Dale a PC1 192.168.1.10/24 y a PC2 192.168.1.11/24.
5. Haz ping a PC2 desde PC1.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ping 192.168.1.11`. Respuesta de PC2.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/check-1.png)

2. En SW1: `show interfaces status`. F0/24 connected, full, 100. F0/2 a F0/23 disabled.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/check-2.png)

3. En SW1: `show interfaces f0/24`. Full-duplex, 100Mb/s, y ningún contador de errores subiendo.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/check-3.png)

## Trampas comunes del examen

- En switches reales, un extremo en half y el otro en full deja el enlace activo: el costo son colisiones tardías y tráfico lento. Packet Tracer, en cambio, tumba el enlace.
- Un puerto apagado aparece como administratively down. Se arregla con `no shutdown`, no con un cable nuevo.

<details>
<summary>Pistas</summary>

- `interface range f0/2 - 23` configura todos los puertos sin uso de una vez.
- Pon la misma velocidad y el mismo dúplex en los dos extremos del enlace, o deja los dos en auto.
- En Packet Tracer la luz del enlace se pone verde cuando los dos extremos están activos y el cable es el correcto.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/24
 description link to the other switch
 speed 100
 duplex full
!
interface FastEthernet0/2
 shutdown
interface FastEthernet0/3
 shutdown
interface FastEthernet0/4
 shutdown
interface FastEthernet0/5
 shutdown
interface FastEthernet0/6
 shutdown
interface FastEthernet0/7
 shutdown
interface FastEthernet0/8
 shutdown
interface FastEthernet0/9
 shutdown
interface FastEthernet0/10
 shutdown
interface FastEthernet0/11
 shutdown
interface FastEthernet0/12
 shutdown
interface FastEthernet0/13
 shutdown
interface FastEthernet0/14
 shutdown
interface FastEthernet0/15
 shutdown
interface FastEthernet0/16
 shutdown
interface FastEthernet0/17
 shutdown
interface FastEthernet0/18
 shutdown
interface FastEthernet0/19
 shutdown
interface FastEthernet0/20
 shutdown
interface FastEthernet0/21
 shutdown
interface FastEthernet0/22
 shutdown
interface FastEthernet0/23
 shutdown
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/24
 description link to the other switch
 speed 100
 duplex full
!
interface FastEthernet0/2
 shutdown
interface FastEthernet0/3
 shutdown
interface FastEthernet0/4
 shutdown
interface FastEthernet0/5
 shutdown
interface FastEthernet0/6
 shutdown
interface FastEthernet0/7
 shutdown
interface FastEthernet0/8
 shutdown
interface FastEthernet0/9
 shutdown
interface FastEthernet0/10
 shutdown
interface FastEthernet0/11
 shutdown
interface FastEthernet0/12
 shutdown
interface FastEthernet0/13
 shutdown
interface FastEthernet0/14
 shutdown
interface FastEthernet0/15
 shutdown
interface FastEthernet0/16
 shutdown
interface FastEthernet0/17
 shutdown
interface FastEthernet0/18
 shutdown
interface FastEthernet0/19
 shutdown
interface FastEthernet0/20
 shutdown
interface FastEthernet0/21
 shutdown
interface FastEthernet0/22
 shutdown
interface FastEthernet0/23
 shutdown
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** El enlace entre SW1 y SW2 está caído, y `show interfaces f0/24` en SW1 dice half-duplex. **Corrección:** En SW1 F0/24, `duplex full`.

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/fault-1.png)

2. **Síntoma:** PC1 no hace ping a PC2, y `show interfaces f0/1` en SW2 dice administratively down. **Corrección:** En SW2 F0/1, `no shutdown`.

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../01-primera-red-cableado-cli-basica-ping/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../04-direccionamiento-ipv4-direcciones-privadas/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20cables%2C%20interfaces%2C%20speed%20and%20duplex.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20F0%2F24%20to%20SW2%20F0%2F24%20with%20a%20copper%20cross-over%20cable.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1%20with%20straight-through%20cables%2C%20addresses%20192.168.1.10%20and%20192.168.1.11%20in%20192.168.1.0%2F24.%20On%20both%20switches%20F0%2F24%20has%20speed%20100%2C%20duplex%20full%20and%20the%20description%20link%20to%20the%20other%20switch%2C%20and%20the%20unused%20ports%20F0%2F2%20to%20F0%2F23%20are%20shut%20down.%20PC1%20must%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=02-cables-interfaces-speed-duplex-bottom).
