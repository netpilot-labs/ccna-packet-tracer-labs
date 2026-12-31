# 36. SNMP y syslog: lo que te cuenta la red: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../5-ai-and-network-operations/36-snmp-and-syslog/) · Español · [Português](../../pt/36-snmp-e-syslog/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SRV-LOG, PC-ADMIN](../../5-ai-and-network-operations/36-snmp-and-syslog/images/topology.png)

R1 y SW1 informan de cada evento a un servidor syslog, y un PC lee sus datos por SNMP.

**Sección:** 5. IA, operaciones y gestión de red · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 5.4 (SNMP), 5.6 (Mensajes de syslog).

**v1.1, último día de examen 2 de febrero de 2027:** 4.4 (SNMP), 4.5 (Syslog).

## Qué aprendes

- Enviar mensajes de log con marca de tiempo a un servidor
- Abrir un equipo a SNMP con una comunidad de lectura y otra de escritura
- Saber para qué sirve cada uno: syslog avisa de eventos, SNMP responde preguntas

## Descarga

| Archivo | Qué es |
|---|---|
| [`snmp-and-syslog-start.pkt`](../../5-ai-and-network-operations/36-snmp-and-syslog/snmp-and-syslog-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`snmp-and-syslog-solution.pkt`](../../5-ai-and-network-operations/36-snmp-and-syslog/snmp-and-syslog-solution.pkt) | El laboratorio terminado |
| [`snmp-and-syslog-broken.pkt`](../../5-ai-and-network-operations/36-snmp-and-syslog/snmp-and-syslog-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20SNMP%20and%20syslog.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV-LOG%20and%20a%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV-LOG%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20Loopback0%20is%2010.1.1.1%2F32.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1.%20SRV-LOG%20is%20192.168.1.10%20and%20PC-ADMIN%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV-LOG%20runs%20the%20syslog%20service.%20R1%20and%20SW1%20send%20their%20log%20messages%20to%20192.168.1.10%20with%20logging%20trap%20debugging%2C%20and%20stamp%20them%20with%20service%20timestamps%20log%20datetime%20msec.%20R1%20and%20SW1%20have%20the%20SNMP%20read-only%20community%20NetRead%20and%20the%20read-write%20community%20NetWrite.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=36-snmp-and-syslog-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV-LOG | Server-PT | Server |
| PC-ADMIN | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN 192.168.1.0/24: R1 G0/0 .1, la interfaz Vlan1 de SW1 .2 con `ip default-gateway 192.168.1.1`, SRV-LOG .10 y PC-ADMIN .11, los dos hosts con la puerta de enlace 192.168.1.1. Da a R1 la Loopback0 10.1.1.1/32.
2. En SRV-LOG, Services > SYSLOG, comprueba que el servicio está en On.
3. En R1 y SW1, `service timestamps log datetime msec`, `logging host 192.168.1.10` y `logging trap debugging`.
4. En R1 y SW1, `snmp-server community NetRead ro` y `snmp-server community NetWrite rw`.
5. En R1, apaga Loopback0 y vuelve a activarla, y mira SRV-LOG.
6. En PC-ADMIN, Desktop > MIB Browser, pide a R1 su nombre: dirección 192.168.1.1, Advanced con la comunidad de lectura NetRead, OID `.1.3.6.1.2.1.1.5.0`, operación Get, GO.

## Comprueba tu trabajo

1. En R1: `interface loopback0`, `shutdown` y luego `no shutdown`. En SRV-LOG, Services > SYSLOG. Mensajes de 192.168.1.1 que dicen que Loopback0 cambió de estado, cada uno con su hora.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../5-ai-and-network-operations/36-snmp-and-syslog/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../5-ai-and-network-operations/36-snmp-and-syslog/images/check-1b.png)

2. En R1: `show logging`. Trap logging en el nivel debugging, enviado a 192.168.1.10.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../5-ai-and-network-operations/36-snmp-and-syslog/images/check-2.png)

## Trampas comunes del examen

- La severidad de syslog va de 0 (emergency) a 7 (debugging). `logging trap` envía ese nivel y todos los números menores.
- Una comunidad de solo lectura permite Get pero no Set. SNMPv2c la envía en texto claro.

<details>
<summary>Pistas</summary>

- En el MIB Browser, las comunidades están detrás del botón Advanced.
- El OID que termina en 1.5.0 es sysName, el hostname.
- Cualquier cambio de interfaz genera un mensaje syslog, así que Loopback0 sirve para probar sin riesgo.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
service timestamps log datetime msec
!
interface Loopback0
 ip address 10.1.1.1 255.255.255.255
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
logging host 192.168.1.10
logging trap debugging
!
snmp-server community NetRead RO
snmp-server community NetWrite RW
!
end
```

**SW1**

```
hostname SW1
service timestamps log datetime msec
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
logging host 192.168.1.10
logging trap debugging
!
snmp-server community NetRead RO
snmp-server community NetWrite RW
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** Apaga y activa la Loopback0 de R1: nada de 192.168.1.1 llega a SRV-LOG. La consola de R1 dice Logging to host 192.168.1.100. **Corrección:** En R1, `no logging host 192.168.1.100` y `logging host 192.168.1.10`.

   ![Síntoma 1](../../5-ai-and-network-operations/36-snmp-and-syslog/images/fault-1.png)

   ![Síntoma 1](../../5-ai-and-network-operations/36-snmp-and-syslog/images/fault-1b.png)

2. **Síntoma:** SW1 no tiene la comunidad de lectura NetRead. `show running-config | include snmp` en SW1 muestra NetRaed. **Corrección:** En SW1, `no snmp-server community NetRaed` y `snmp-server community NetRead ro`.

   ![Síntoma 2](../../5-ai-and-network-operations/36-snmp-and-syslog/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../49-proyecto-banco-oficina-central-sucursales/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../50-redes-basadas-en-controlador-network-controller/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20SNMP%20and%20syslog.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV-LOG%20and%20a%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV-LOG%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20Loopback0%20is%2010.1.1.1%2F32.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1.%20SRV-LOG%20is%20192.168.1.10%20and%20PC-ADMIN%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV-LOG%20runs%20the%20syslog%20service.%20R1%20and%20SW1%20send%20their%20log%20messages%20to%20192.168.1.10%20with%20logging%20trap%20debugging%2C%20and%20stamp%20them%20with%20service%20timestamps%20log%20datetime%20msec.%20R1%20and%20SW1%20have%20the%20SNMP%20read-only%20community%20NetRead%20and%20the%20read-write%20community%20NetWrite.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=36-snmp-and-syslog-bottom).
