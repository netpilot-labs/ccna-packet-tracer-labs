# 30. NAT de origen interno: estático y con un pool: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/30-static-nat-and-nat-pool/) · Español · [Português](../../pt/30-nat-estatico-e-pool-nat/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, ISP, SW1, SRV-WEB, SRV1, PC1, PC2, PC3](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/topology.png)

R1 da a un servidor interno una dirección pública fija y presta a los PCs direcciones públicas de un pool pequeño: un servidor externo llega al primero y responde a los demás.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 4.3 (NAT y PAT).

**v1.1, último día de examen 2 de febrero de 2027:** 4.1 (NAT).

## Qué aprendes

- Publicar un servidor interno con NAT estático
- Traducir un grupo de hosts con una lista de acceso y un pool NAT
- Leer `show ip nat translations` y `show ip nat statistics`

## Descarga

| Archivo | Qué es |
|---|---|
| [`static-nat-and-nat-pool-start.pkt`](../../4-network-services-and-security/30-static-nat-and-nat-pool/static-nat-and-nat-pool-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`static-nat-and-nat-pool-solution.pkt`](../../4-network-services-and-security/30-static-nat-and-nat-pool/static-nat-and-nat-pool-solution.pkt) | El laboratorio terminado |
| [`static-nat-and-nat-pool-broken.pkt`](../../4-network-services-and-security/30-static-nat-and-nat-pool/static-nat-and-nat-pool-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20static%20NAT%20and%20dynamic%20NAT%20with%20a%20pool.%20Two%202911%20routers%20R1%20and%20ISP%2C%20one%202960%20switch%20SW1%2C%20an%20inside%20server%20SRV1%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20an%20outside%20server%20SRV-WEB.%20SW1%20G0%2F1%20to%20R1%20G0%2F0.%20SRV1%20on%20SW1%20F0%2F1%2C%20PC1%20on%20F0%2F2%2C%20PC2%20on%20F0%2F3%20and%20PC3%20on%20F0%2F4.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20Inside%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20SRV1%20192.168.1.10%2C%20PC1%20192.168.1.11%2C%20PC2%20192.168.1.12%20and%20PC3%20192.168.1.13%2C%20each%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2.%20ISP%20has%20a%20static%20route%20for%20the%20public%20block%20203.0.113.16%2F28%20to%20203.0.113.1%20and%20no%20route%20to%20192.168.1.0%2F24.%20On%20R1%3A%20static%20NAT%20maps%20192.168.1.10%20to%20203.0.113.17%2C%20and%20a%20pool%20named%20PUBLIC%20from%20203.0.113.18%20to%20203.0.113.20%20with%20the%20netmask%20255.255.255.240%20translates%20the%20hosts%20in%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%2C%20with%20no%20overload.%20R1%20G0%2F0%20is%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=30-static-nat-and-nat-pool-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| ISP | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV-WEB | Server-PT | Server |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN 192.168.1.0/24: R1 G0/0 .1, SRV1 .10, PC1 .11, PC2 .12 y PC3 .13, cada host con la puerta de enlace 192.168.1.1.
2. Direcciona la parte externa: R1 G0/1 203.0.113.1/30, ISP G0/0 203.0.113.2/30, ISP G0/1 198.51.100.1/24, y SRV-WEB 198.51.100.10 con la puerta de enlace 198.51.100.1.
3. En R1, `ip route 0.0.0.0 0.0.0.0 203.0.113.2`. En ISP, `ip route 203.0.113.16 255.255.255.240 203.0.113.1`, el bloque público al que traduce R1. ISP no lleva ruta a 192.168.1.0/24.
4. En R1, pon `ip nat inside` en G0/0 e `ip nat outside` en G0/1, y luego `ip nat inside source static 192.168.1.10 203.0.113.17`.
5. En R1, `access-list 1 permit 192.168.1.0 0.0.0.255`, `ip nat pool PUBLIC 203.0.113.18 203.0.113.20 netmask 255.255.255.240` e `ip nat inside source list 1 pool PUBLIC`.

## Comprueba tu trabajo

1. En SRV-WEB, Desktop > Command Prompt: `ping 203.0.113.17`. Respuestas de 203.0.113.17, que es SRV1 detrás de la traducción estática. El primer ping puede perderse.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/check-1.png)

2. En PC1 y PC2: `ping 198.51.100.10`. Justo después, en R1: `show ip nat translations`. 192.168.1.10 corresponde a 203.0.113.17, y PC1 y PC2 tienen cada uno su propia dirección entre 203.0.113.18 y 203.0.113.20.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/check-2.png)

3. En R1: `show ip nat statistics`. GigabitEthernet0/1 como interfaz externa, GigabitEthernet0/0 como interfaz interna y un contador Hits mayor que cero.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/check-3.png)

## Trampas comunes del examen

- Un pool sin `overload` da una dirección pública a cada host interno. Con tres direcciones, un cuarto PC se queda sin ninguna.
- Inside local es la dirección privada del host. Inside global es la dirección pública que se ve desde fuera.

<details>
<summary>Pistas</summary>

- El NAT estático no necesita lista de acceso. El pool sí.
- Las direcciones del pool no están en ninguna interfaz, así que ISP necesita una ruta a su bloque.
- Las entradas del pool caducan: mira la tabla justo después de un ping.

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
 ip nat inside
 no shutdown
!
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 no shutdown
!
ip nat pool PUBLIC 203.0.113.18 203.0.113.20 netmask 255.255.255.240
ip nat inside source static 192.168.1.10 203.0.113.17
ip nat inside source list 1 pool PUBLIC
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
!
access-list 1 permit 192.168.1.0 0.0.0.255
!
end
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
!
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
!
ip route 203.0.113.16 255.255.255.240 203.0.113.1
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
interface FastEthernet0/2
 switchport mode access
interface FastEthernet0/3
 switchport mode access
interface FastEthernet0/4
 switchport mode access
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** SRV-WEB no hace ping a 203.0.113.17. En R1, `show ip nat translations` asocia 203.0.113.17 con 192.168.1.100. **Corrección:** En R1, `no ip nat inside source static 192.168.1.100 203.0.113.17` e `ip nat inside source static 192.168.1.10 203.0.113.17`.

   ![Síntoma 1](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/fault-1.png)

   ![Síntoma 1](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/fault-1b.png)

2. **Síntoma:** PC1, PC2 y PC3 no hacen ping a 198.51.100.10, y R1 sí. `show access-lists` en R1 permite 192.168.10.0. **Corrección:** En R1, `no access-list 1` y `access-list 1 permit 192.168.1.0 0.0.0.255`.

   ![Síntoma 2](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/fault-2.png)

   ![Síntoma 2](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../54-respaldo-de-configuracion-con-scp/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../31-pat-overload-rutas-estaticas/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20static%20NAT%20and%20dynamic%20NAT%20with%20a%20pool.%20Two%202911%20routers%20R1%20and%20ISP%2C%20one%202960%20switch%20SW1%2C%20an%20inside%20server%20SRV1%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20an%20outside%20server%20SRV-WEB.%20SW1%20G0%2F1%20to%20R1%20G0%2F0.%20SRV1%20on%20SW1%20F0%2F1%2C%20PC1%20on%20F0%2F2%2C%20PC2%20on%20F0%2F3%20and%20PC3%20on%20F0%2F4.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20Inside%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20SRV1%20192.168.1.10%2C%20PC1%20192.168.1.11%2C%20PC2%20192.168.1.12%20and%20PC3%20192.168.1.13%2C%20each%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2.%20ISP%20has%20a%20static%20route%20for%20the%20public%20block%20203.0.113.16%2F28%20to%20203.0.113.1%20and%20no%20route%20to%20192.168.1.0%2F24.%20On%20R1%3A%20static%20NAT%20maps%20192.168.1.10%20to%20203.0.113.17%2C%20and%20a%20pool%20named%20PUBLIC%20from%20203.0.113.18%20to%20203.0.113.20%20with%20the%20netmask%20255.255.255.240%20translates%20the%20hosts%20in%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%2C%20with%20no%20overload.%20R1%20G0%2F0%20is%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=30-static-nat-and-nat-pool-bottom).
