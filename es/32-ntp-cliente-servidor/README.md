# 32. NTP: un servidor, clientes y la comprobación del reloj: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../foundations/32-ntp-client-server/) · Español · [Português](../../pt/32-ntp-cliente-servidor/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, SW1, SRV1, PC1](../../foundations/32-ntp-client-server/images/topology.png)

Un servidor da la hora a R1 y SW1, y R1 se la pasa a R2, un estrato más lejos de la fuente.

**Sección:** Fundamentos · **Nivel:** ⭐ · **Tiempo:** unos 20 minutos

**CCNA 200-301 v2.0:** No aparece en los temas de la v2.0: sigue siendo la base.

**v1.1, último día de examen 2 de febrero de 2027:** 4.2 (NTP).

## Qué aprendes

- Apuntar routers y switches a un servidor NTP
- Ver cómo el estrato sube uno en cada salto
- Leer `show ntp status`, `show ntp associations` y `show clock`

## Descarga

| Archivo | Qué es |
|---|---|
| [`ntp-client-server-start.pkt`](../../foundations/32-ntp-client-server/ntp-client-server-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ntp-client-server-solution.pkt`](../../foundations/32-ntp-client-server/ntp-client-server-solution.pkt) | El laboratorio terminado |
| [`ntp-client-server-broken.pkt`](../../foundations/32-ntp-client-server/ntp-client-server-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20NTP%20with%20a%20time%20server%20and%20three%20clients.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1%2C%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20SRV1%20runs%20the%20NTP%20service.%20R1%20and%20SW1%20use%20SRV1%20%28192.168.1.10%29%20as%20their%20NTP%20server%2C%20and%20R2%20uses%20R1%20%2810.0.12.1%29%20as%20its%20NTP%20server.%20No%20NTP%20authentication.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=32-ntp-client-server-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN 192.168.1.0/24: R1 G0/0 .1, la interfaz Vlan1 de SW1 .2 con `ip default-gateway 192.168.1.1`, SRV1 .10 y PC1 .11, los dos hosts con la puerta de enlace 192.168.1.1.
2. Direcciona el enlace: R1 G0/1 10.0.12.1/30, R2 G0/0 10.0.12.2/30. En R2, `ip route 0.0.0.0 0.0.0.0 10.0.12.1`.
3. En SRV1, Services > NTP, comprueba que el servicio está en On.
4. En R1 y SW1, `ntp server 192.168.1.10`. En R2, `ntp server 10.0.12.1`.
5. Espera unos minutos, o pulsa Fast Forward Time, y compara los relojes. R2 es el último: dale unos 10 minutos de tiempo simulado.

## Comprueba tu trabajo

1. En R1: `show ntp status`. Clock is synchronized, y la referencia es 192.168.1.10.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../foundations/32-ntp-client-server/images/check-1.png)

2. En R2: `show ntp associations`. 10.0.12.1 con `*` delante (el par sincronizado) y 192.168.1.10 como su reloj de referencia.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../foundations/32-ntp-client-server/images/check-2.png)

3. En R1, R2 y SW1: `show clock`. La misma hora en los tres, igual que en la página Services > NTP de SRV1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../foundations/32-ntp-client-server/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../foundations/32-ntp-client-server/images/check-3b.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../foundations/32-ntp-client-server/images/check-3c.png)

## Trampas comunes del examen

- Un estrato más bajo está más cerca de la fuente de hora. Estrato 16 significa sin sincronizar.
- `ntp server` hace al equipo cliente de esa dirección. `ntp master` hace del propio equipo una fuente.

<details>
<summary>Pistas</summary>

- NTP tarda en estabilizarse: varios minutos es normal.
- R2 solo puede recibir la hora cuando R1 ya la tiene.
- `show ntp associations` muestra a qué servidor pregunta un equipo, aunque todavía no responda.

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
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
ntp server 192.168.1.10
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
ip route 0.0.0.0 0.0.0.0 10.0.12.1
!
ntp server 10.0.12.1
!
end
```

**SW1**

```
hostname SW1
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
ntp server 192.168.1.10
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** El reloj de R1 sigue mal. `show ntp status` en R1 dice unsynchronized, y `show ntp associations` lista 192.168.1.100. **Corrección:** En R1, `no ntp server 192.168.1.100` y `ntp server 192.168.1.10`.

   ![Síntoma 1](../../foundations/32-ntp-client-server/images/fault-1.png)

2. **Síntoma:** R2 sigue sin sincronizar después de corregir R1. `show ntp associations` en R2 lista 10.0.21.1. **Corrección:** En R2, `no ntp server 10.0.21.1` y `ntp server 10.0.12.1`.

   ![Síntoma 2](../../foundations/32-ntp-client-server/images/fault-2.png)

   ![Síntoma 2](../../foundations/32-ntp-client-server/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../06-tcp-udp-modo-simulacion-web-dns/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../37-qos-clasificacion-y-marcado/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20NTP%20with%20a%20time%20server%20and%20three%20clients.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1%2C%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20SRV1%20runs%20the%20NTP%20service.%20R1%20and%20SW1%20use%20SRV1%20%28192.168.1.10%29%20as%20their%20NTP%20server%2C%20and%20R2%20uses%20R1%20%2810.0.12.1%29%20as%20its%20NTP%20server.%20No%20NTP%20authentication.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=32-ntp-client-server-bottom).
