# 43. Port security: seguridad de puertos en el switch: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/43-port-security/) · Español · [Português](../../pt/43-port-security-seguranca-de-portas/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, SRV1, PC1, PC2, PC3, PC4, HUB1](../../4-network-services-and-security/43-port-security/images/topology.png)

Un switch 2960 limita quién puede conectarse: direcciones MAC sticky en tres puertos, cada uno con otro modo de violación, uno de ellos detrás de un hub.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐ · **Tiempo:** unos 25 minutos

**CCNA 200-301 v2.0:** 4.7.e (Seguridad de puertos).

**v1.1, último día de examen 2 de febrero de 2027:** 5.7 (Seguridad de capa 2).

## Qué aprendes

- Activar port security y fijar el número máximo de direcciones MAC
- Aprender direcciones con sticky y verlas en la configuración
- Distinguir los modos de violación shutdown, restrict y protect

## Descarga

| Archivo | Qué es |
|---|---|
| [`port-security-start.pkt`](../../4-network-services-and-security/43-port-security/port-security-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`port-security-solution.pkt`](../../4-network-services-and-security/43-port-security/port-security-solution.pkt) | El laboratorio terminado |
| [`port-security-broken.pkt`](../../4-network-services-and-security/43-port-security/port-security-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20switch%20port%20security.%20One%202960%20switch%20SW1%2C%20one%20hub%20HUB1%2C%20one%20server%20SRV1%20and%20four%20PCs%20PC1%2C%20PC2%2C%20PC3%20and%20PC4.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20HUB1%20port%200%20to%20SW1%20F0%2F3%2C%20PC3%20on%20HUB1%20port%201%2C%20PC4%20on%20HUB1%20port%202%20and%20SRV1%20on%20SW1%20F0%2F24.%20One%20LAN%20in%20VLAN%201%2C%20192.168.1.0%2F24%3A%20PC1%20is%20.11%2C%20PC2%20.12%2C%20PC3%20.13%2C%20PC4%20.14%20and%20SRV1%20.10%2C%20with%20no%20gateway.%20SW1%20F0%2F1%2C%20F0%2F2%20and%20F0%2F3%20are%20access%20ports%20with%20port%20security%20on%20and%20sticky%20MAC%20learning%3A%20F0%2F1%20maximum%201%20with%20violation%20shutdown%2C%20F0%2F2%20maximum%201%20with%20violation%20restrict%2C%20F0%2F3%20maximum%202%20with%20violation%20protect.%20Leave%20every%20sticky%20MAC%20address%20to%20be%20learned%2C%20write%20none%20in%20the%20config.%20F0%2F24%20is%20an%20access%20port%20without%20port%20security.%20Every%20PC%20pings%20SRV1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=43-port-security-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| HUB1 | Hub-PT | Hub |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN 192.168.1.0/24, sin puerta de enlace: SRV1 .10, PC1 .11, PC2 .12, PC3 .13 y PC4 .14.
2. En SW1 F0/1, F0/2 y F0/3, `switchport mode access`, luego `switchport port-security` y `switchport port-security mac-address sticky`.
3. F0/1: `switchport port-security maximum 1` y `switchport port-security violation shutdown`.
4. F0/2: `switchport port-security maximum 1` y `switchport port-security violation restrict`.
5. F0/3 lleva a HUB1 con dos PCs: `switchport port-security maximum 2` y `switchport port-security violation protect`.
6. Haz ping a SRV1 desde cada PC para que SW1 aprenda las cuatro direcciones.

## Comprueba tu trabajo

1. En cada PC, Desktop > Command Prompt: `ping 192.168.1.10`. Luego en SW1: `show port-security`. Respuestas en los cuatro PCs. Fa0/1 1 de 1 con Shutdown, Fa0/2 1 de 1 con Restrict, Fa0/3 2 de 2 con Protect.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/43-port-security/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/43-port-security/images/check-1b.png)

2. En SW1: `show port-security address`. Cuatro direcciones SecureSticky: una en Fa0/1, una en Fa0/2 y dos en Fa0/3.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/43-port-security/images/check-2.png)

3. En PC1, Config > FastEthernet0, cambia el último dígito de la dirección MAC y haz ping a 192.168.1.10. En SW1: `show port-security interface f0/1`. El ping falla y Fa0/1 está en Secure-shutdown con un contador de violaciones de 1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/43-port-security/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/43-port-security/images/check-3b.png)

## Trampas comunes del examen

- Las demás líneas `switchport port-security` no hacen nada hasta que está el `switchport port-security` solo.
- Shutdown desactiva el puerto. Restrict descarta las tramas y las cuenta. Protect las descarta y no cuenta nada.

<details>
<summary>Pistas</summary>

- El puerto debe ser de acceso antes de que SW1 acepte port security.
- Un hub pasa todas las direcciones MAC que tiene detrás a un solo puerto del switch.
- Para recuperar Fa0/1, restaura la dirección MAC y luego `shutdown` y `no shutdown` en el puerto.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
!
interface FastEthernet0/3
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect
 switchport port-security mac-address sticky
!
interface FastEthernet0/24
 switchport mode access
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `show port-security` en SW1 no muestra Fa0/1, aunque sus líneas sticky y maximum están en la configuración. **Corrección:** En SW1 F0/1, `switchport port-security`.

   ![Síntoma 1](../../4-network-services-and-security/43-port-security/images/fault-1.png)

2. **Síntoma:** PC2 no hace ping a SRV1, y el contador de violaciones de `show port-security interface f0/2` sube con cada intento. **Corrección:** En SW1 F0/2, `no switchport port-security mac-address 0001.0001.0001` y `switchport port-security mac-address sticky`.

   ![Síntoma 2](../../4-network-services-and-security/43-port-security/images/fault-2.png)

   ![Síntoma 2](../../4-network-services-and-security/43-port-security/images/fault-2b.png)

3. **Síntoma:** Solo uno de PC3 y PC4 hace ping a SRV1. `show port-security` da a Fa0/3 un máximo de 1. **Corrección:** En SW1 F0/3, `switchport port-security maximum 2`.

   ![Síntoma 3](../../4-network-services-and-security/43-port-security/images/fault-3.png)

   ![Síntoma 3](../../4-network-services-and-security/43-port-security/images/fault-3b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../42-acl-extendida/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../44-dhcp-snooping-servidor-intruso/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20switch%20port%20security.%20One%202960%20switch%20SW1%2C%20one%20hub%20HUB1%2C%20one%20server%20SRV1%20and%20four%20PCs%20PC1%2C%20PC2%2C%20PC3%20and%20PC4.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20HUB1%20port%200%20to%20SW1%20F0%2F3%2C%20PC3%20on%20HUB1%20port%201%2C%20PC4%20on%20HUB1%20port%202%20and%20SRV1%20on%20SW1%20F0%2F24.%20One%20LAN%20in%20VLAN%201%2C%20192.168.1.0%2F24%3A%20PC1%20is%20.11%2C%20PC2%20.12%2C%20PC3%20.13%2C%20PC4%20.14%20and%20SRV1%20.10%2C%20with%20no%20gateway.%20SW1%20F0%2F1%2C%20F0%2F2%20and%20F0%2F3%20are%20access%20ports%20with%20port%20security%20on%20and%20sticky%20MAC%20learning%3A%20F0%2F1%20maximum%201%20with%20violation%20shutdown%2C%20F0%2F2%20maximum%201%20with%20violation%20restrict%2C%20F0%2F3%20maximum%202%20with%20violation%20protect.%20Leave%20every%20sticky%20MAC%20address%20to%20be%20learned%2C%20write%20none%20in%20the%20config.%20F0%2F24%20is%20an%20access%20port%20without%20port%20security.%20Every%20PC%20pings%20SRV1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=43-port-security-bottom).
