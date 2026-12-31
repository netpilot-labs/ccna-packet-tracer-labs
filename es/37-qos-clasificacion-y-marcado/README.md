# 37. QoS: clasificar y marcar el tráfico de voz: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../foundations/37-qos-classification-marking/) · Español · [Português](../../pt/37-qos-classificacao-e-marcacao/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, SW1, SW2, SRV1, PC-DATA, PC-VOICE](../../foundations/37-qos-classification-marking/images/topology.png)

R1 separa el tráfico en voz y web, marca cada uno con su propio valor DSCP y da a la voz la cola prioritaria en el enlace hacia R2. PC-VOICE hace de teléfono IP, para que envíes tráfico de la clase de voz con un ping.

**Sección:** Fundamentos · **Nivel:** ⭐⭐⭐ · **Tiempo:** unos 40 minutos

**CCNA 200-301 v2.0:** No aparece en los temas de la v2.0: sigue siendo la base.

**v1.1, último día de examen 2 de febrero de 2027:** 4.7 (QoS por salto).

## Qué aprendes

- Clasificar tráfico con una lista de acceso y con `match protocol`
- Marcarlo con DSCP en un policy map
- Leer los contadores de `show policy-map interface`

## Descarga

| Archivo | Qué es |
|---|---|
| [`qos-classification-marking-start.pkt`](../../foundations/37-qos-classification-marking/qos-classification-marking-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`qos-classification-marking-solution.pkt`](../../foundations/37-qos-classification-marking/qos-classification-marking-solution.pkt) | El laboratorio terminado |
| [`qos-classification-marking-broken.pkt`](../../foundations/37-qos-classification-marking/qos-classification-marking-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20QoS%20classification%20and%20marking.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20two%20PCs%20PC-DATA%20and%20PC-VOICE%2C%20and%20a%20server%20SRV1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC-DATA%20on%20SW1%20F0%2F1.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC-VOICE%20on%20SW2%20F0%2F1.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SRV1.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20PC-DATA%20is%20192.168.10.11%20with%20the%20gateway%20192.168.10.1.%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20PC-VOICE%20is%20192.168.20.11%20with%20the%20gateway%20192.168.20.1.%20R1%20G0%2F2%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20G0%2F1%20is%20192.168.30.1%2F24%20and%20SRV1%20is%20192.168.30.10%20with%20the%20gateway%20192.168.30.1%20and%20its%20web%20service%20on.%20R1%20has%20a%20default%20route%20to%2010.0.12.2%20and%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20On%20R1%2C%20extended%20access%20list%20101%20permits%20ip%20from%20192.168.20.0%200.0.0.255%20to%20any.%20Class%20map%20VOICE%20%28match-all%29%20matches%20access%20group%20101%2C%20and%20class%20map%20WEB%20%28match-all%29%20matches%20protocol%20http.%20Policy%20map%20MARK-OUT%20sets%20ip%20dscp%20ef%20and%20priority%201000%20in%20class%20VOICE%2C%20and%20sets%20ip%20dscp%20af31%20and%20bandwidth%202000%20in%20class%20WEB.%20The%20service%20policy%20MARK-OUT%20is%20applied%20outbound%20on%20R1%20G0%2F2.%20No%20other%20QoS.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=37-qos-classification-marking-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC-DATA | PC-PT | PC |
| PC-VOICE | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona R1: G0/0 192.168.10.1/24, G0/1 192.168.20.1/24 y G0/2 10.0.12.1/30. Direcciona R2: G0/0 10.0.12.2/30 y G0/1 192.168.30.1/24. PC-DATA es 192.168.10.11, PC-VOICE 192.168.20.11 y SRV1 192.168.30.10, cada uno con la .1 de su red como puerta de enlace.
2. En R1, `ip route 0.0.0.0 0.0.0.0 10.0.12.2`. En R2, `ip route 0.0.0.0 0.0.0.0 10.0.12.1`.
3. En R1, `access-list 101 permit ip 192.168.20.0 0.0.0.255 any`. Luego `class-map match-all VOICE` con `match access-group 101`, y `class-map match-all WEB` con `match protocol http`.
4. En R1, `policy-map MARK-OUT`: clase VOICE con `set ip dscp ef` y `priority 1000`, clase WEB con `set ip dscp af31` y `bandwidth 2000`.
5. En R1 G0/2, `service-policy output MARK-OUT`.

## Comprueba tu trabajo

1. En PC-VOICE, Desktop > Command Prompt: `ping 192.168.30.10`. Luego en R1: `show policy-map interface g0/2`. La clase VOICE cuenta paquetes y pone dscp ef. El primer ping o los dos primeros pueden perderse.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../foundations/37-qos-classification-marking/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../foundations/37-qos-classification-marking/images/check-1b.png)

2. En PC-DATA, Desktop > Web Browser: `http://192.168.30.10`. Luego otra vez `show policy-map interface g0/2` en R1. La clase WEB cuenta paquetes y pone dscp af31.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../foundations/37-qos-classification-marking/images/check-2.png)

   ![En Packet Tracer: Comprueba tu trabajo 2](../../foundations/37-qos-classification-marking/images/check-2b.png)

3. En modo Simulation, haz otro ping de PC-VOICE a SRV1 y abre el paquete en R2, Inbound PDU Details. El encabezado IP muestra DSCP:0x2e. Es 46 en decimal, el valor llamado EF.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../foundations/37-qos-classification-marking/images/check-3.png)

## Trampas comunes del examen

- EF es DSCP 46 y es para voz. En AF31, el 3 es la clase y el 1 la preferencia de descarte.
- `priority` da a una clase poco retardo y un límite. `bandwidth` le da una parte garantizada.

<details>
<summary>Pistas</summary>

- El orden es class map, policy map, service policy: separar, actuar, aplicar.
- El tráfico que ninguna clase reconoce cae en class-default, sin marcar.
- Un contador en cero significa que la clase nunca coincidió: mira primero la lista de acceso.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
access-list 101 permit ip 192.168.20.0 0.0.0.255 any
!
class-map match-all VOICE
 match access-group 101
class-map match-all WEB
 match protocol http
!
policy-map MARK-OUT
 class VOICE
  set ip dscp ef
  priority 1000
 class WEB
  set ip dscp af31
  bandwidth 2000
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.12.1 255.255.255.252
 service-policy output MARK-OUT
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.2
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.30.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.1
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
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** Los pings de PC-VOICE funcionan, pero la clase VOICE sigue en 0 paquetes y los cuenta class-default. `show access-lists` en R1 permite 192.168.200.0. **Corrección:** En R1, `no access-list 101` y `access-list 101 permit ip 192.168.20.0 0.0.0.255 any`.

   ![Síntoma 1](../../foundations/37-qos-classification-marking/images/fault-1.png)

   ![Síntoma 1](../../foundations/37-qos-classification-marking/images/fault-1b.png)

2. **Síntoma:** Abre la página web de SRV1 desde PC-DATA: `show policy-map interface g0/2` en R1 muestra que la clase WEB pone dscp af11. **Corrección:** En R1, `policy-map MARK-OUT`, `class WEB`, `no set ip dscp af11` y `set ip dscp af31`.

   ![Síntoma 2](../../foundations/37-qos-classification-marking/images/fault-2.png)

   ![Síntoma 2](../../foundations/37-qos-classification-marking/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../32-ntp-cliente-servidor/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../38-copia-de-configuracion-tftp-ftp/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20QoS%20classification%20and%20marking.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20two%20PCs%20PC-DATA%20and%20PC-VOICE%2C%20and%20a%20server%20SRV1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC-DATA%20on%20SW1%20F0%2F1.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC-VOICE%20on%20SW2%20F0%2F1.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SRV1.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20PC-DATA%20is%20192.168.10.11%20with%20the%20gateway%20192.168.10.1.%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20PC-VOICE%20is%20192.168.20.11%20with%20the%20gateway%20192.168.20.1.%20R1%20G0%2F2%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20G0%2F1%20is%20192.168.30.1%2F24%20and%20SRV1%20is%20192.168.30.10%20with%20the%20gateway%20192.168.30.1%20and%20its%20web%20service%20on.%20R1%20has%20a%20default%20route%20to%2010.0.12.2%20and%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20On%20R1%2C%20extended%20access%20list%20101%20permits%20ip%20from%20192.168.20.0%200.0.0.255%20to%20any.%20Class%20map%20VOICE%20%28match-all%29%20matches%20access%20group%20101%2C%20and%20class%20map%20WEB%20%28match-all%29%20matches%20protocol%20http.%20Policy%20map%20MARK-OUT%20sets%20ip%20dscp%20ef%20and%20priority%201000%20in%20class%20VOICE%2C%20and%20sets%20ip%20dscp%20af31%20and%20bandwidth%202000%20in%20class%20WEB.%20The%20service%20policy%20MARK-OUT%20is%20applied%20outbound%20on%20R1%20G0%2F2.%20No%20other%20QoS.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=37-qos-classification-marking-bottom).
