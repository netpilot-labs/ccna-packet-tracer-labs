# 3. Cómo aprende un switch: la tabla de direcciones MAC, la inundación y el envejecimiento: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../foundations/03-switching-mac-address-table/) · Español · [Português](../../pt/03-switch-tabela-de-enderecos-mac/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, SW2, PC1, PC2, PC3, PC4](../../foundations/03-switching-mac-address-table/images/topology.png)

Cuatro PCs en dos switches: mira cómo se llena la tabla de direcciones MAC a medida que llegan tramas, cómo se inunda cuando una dirección es desconocida y cómo caducan las entradas.

**Sección:** Fundamentos · **Nivel:** ⭐ · **Tiempo:** unos 20 minutos

**CCNA 200-301 v2.0:** No aparece en los temas de la v2.0: sigue siendo la base.

**v1.1, último día de examen 2 de febrero de 2027:** 1.13 (Conceptos de conmutación).

## Qué aprendes

- Cómo un switch aprende una MAC de origen en el puerto por donde entró la trama
- Cuándo un switch inunda una trama y cuándo la reenvía por un solo puerto
- Leer, borrar y ajustar el tiempo de la tabla de direcciones MAC

## Descarga

| Archivo | Qué es |
|---|---|
| [`switching-mac-address-table-start.pkt`](../../foundations/03-switching-mac-address-table/switching-mac-address-table-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`switching-mac-address-table-solution.pkt`](../../foundations/03-switching-mac-address-table/switching-mac-address-table-solution.pkt) | El laboratorio terminado |
| [`switching-mac-address-table-broken.pkt`](../../foundations/03-switching-mac-address-table/switching-mac-address-table-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20how%20a%20switch%20learns%20MAC%20addresses.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20addresses%20192.168.1.11%20to%20192.168.1.14%20in%20192.168.1.0%2F24.%20Both%20switches%20have%20mac%20address-table%20aging-time%20600.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=03-switching-mac-address-table-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Dale a PC1 hasta PC4 las direcciones 192.168.1.11 a 192.168.1.14 con la máscara 255.255.255.0.
2. En los dos switches, configura `mac address-table aging-time 600`.
3. Ejecuta `show mac address-table` en SW1 antes de cualquier tráfico, luego haz ping a PC4 desde PC1 y ejecútalo otra vez.
4. Borra la tabla con `clear mac address-table dynamic` y mira cómo se llena de nuevo en modo simulación.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ping 192.168.1.14`. Respuesta de PC4.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../foundations/03-switching-mac-address-table/images/check-1.png)

2. En SW1, justo después del ping: `show mac address-table`. La MAC de PC1 en F0/1 y la MAC de PC4 en G0/1, todas DYNAMIC.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../foundations/03-switching-mac-address-table/images/check-2.png)

## Trampas comunes del examen

- Un switch aprende de la dirección de origen y reenvía según la dirección de destino.
- Un unicast desconocido se inunda por todos los puertos de la VLAN menos por el que entró.

<details>
<summary>Pistas</summary>

- La tabla está vacía hasta que un PC envía una trama. Primero haz ping y después mira.
- Toda MAC aprendida a través de SW2 aparece en el puerto G0/1 de SW1.
- En modo simulación, filtra por ARP e ICMP para ver cómo se inunda la primera trama.
- Packet Tracer puede vaciar la tabla en menos de un minuto, aunque configures 600 segundos, y no tiene `show mac address-table aging-time`. Mira el valor en `show running-config`.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**SW1**

```
hostname SW1
mac address-table aging-time 600
```

**SW2**

```
hostname SW2
mac address-table aging-time 600
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC1 y PC2 no llegan a PC3 ni a PC4, y SW1 no aprende ninguna MAC en G0/1. **Corrección:** En SW2 G0/1, `no shutdown`.

   ![Síntoma 1](../../foundations/03-switching-mac-address-table/images/fault-1.png)

2. **Síntoma:** PC3 no hace ping ni siquiera a PC4, que está en su mismo switch. **Corrección:** Dale a PC3 192.168.1.13 con la máscara 255.255.255.0 (tenía 192.168.1.130/25, otra subred).

   ![Síntoma 2](../../foundations/03-switching-mac-address-table/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../50-redes-basadas-en-controlador-network-controller/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../06-tcp-udp-modo-simulacion-web-dns/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20how%20a%20switch%20learns%20MAC%20addresses.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20addresses%20192.168.1.11%20to%20192.168.1.14%20in%20192.168.1.0%2F24.%20Both%20switches%20have%20mac%20address-table%20aging-time%20600.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=03-switching-mac-address-table-bottom).
