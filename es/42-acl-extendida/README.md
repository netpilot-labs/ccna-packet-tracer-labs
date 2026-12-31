# 42. ACL extendida: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/42-extended-acl/) · Español · [Português](../../pt/42-acl-estendida/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SW2, SW3, SRV-FTP, SRV-WEB, PC1, PC2](../../4-network-services-and-security/42-extended-acl/images/topology.png)

Dos ACL extendidas con nombre en un router: el personal pierde solo el FTP a un servidor y los invitados conservan solo la página web.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 4.6 (Listas de control de acceso IPv4).

**v1.1, último día de examen 2 de febrero de 2027:** 5.6 (Listas de control de acceso).

## Qué aprendes

- Filtrar por protocolo, origen, destino y puerto
- Colocar una ACL extendida cerca del origen, en la entrada
- Ordenar las líneas permit y deny para que la excepción vaya primero

## Descarga

| Archivo | Qué es |
|---|---|
| [`extended-acl-start.pkt`](../../4-network-services-and-security/42-extended-acl/extended-acl-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`extended-acl-solution.pkt`](../../4-network-services-and-security/42-extended-acl/extended-acl-solution.pkt) | El laboratorio terminado |
| [`extended-acl-broken.pkt`](../../4-network-services-and-security/42-extended-acl/extended-acl-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20extended%20access%20lists.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20two%20PCs%20PC1%20and%20PC2%2C%20and%20two%20servers%20SRV-WEB%20and%20SRV-FTP.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%20and%20SW3%20G0%2F1%20to%20R1%20G0%2F2.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20SW3%20F0%2F1%20and%20SRV-FTP%20on%20SW3%20F0%2F2.%20Staff%20LAN%20192.168.10.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Guest%20LAN%20192.168.20.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC2%20at%20.11.%20Server%20LAN%20192.168.100.0%2F24%20with%20R1%20G0%2F2%20at%20.1%2C%20SRV-WEB%20at%20.10%20and%20SRV-FTP%20at%20.20.%20Each%20host%20uses%20R1%20as%20its%20gateway.%20SRV-WEB%20serves%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20web%20server.%20SRV-FTP%20has%20the%20FTP%20user%20student%20with%20password%20student123.%20Named%20extended%20access%20list%20STAFF-IN%2C%20inbound%20on%20R1%20G0%2F0%3A%20deny%20tcp%20192.168.10.0%200.0.0.255%20host%20192.168.100.20%20eq%20ftp%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20GUEST-IN%2C%20inbound%20on%20R1%20G0%2F1%3A%20permit%20tcp%20192.168.20.0%200.0.0.255%20host%20192.168.100.10%20eq%20www%2C%20then%20deny%20ip%20192.168.20.0%200.0.0.255%20192.168.100.0%200.0.0.255%2C%20then%20permit%20ip%20any%20any.%20So%20PC1%20reaches%20everything%20but%20FTP%20on%20SRV-FTP%2C%20and%20PC2%20reaches%20only%20the%20web%20page%20in%20the%20server%20LAN.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=42-extended-acl-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV-FTP | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona las LAN, con R1 en .1 en cada una: personal 192.168.10.0/24 (G0/0, PC1 .11), invitados 192.168.20.0/24 (G0/1, PC2 .11), servidores 192.168.100.0/24 (G0/2, SRV-WEB .10, SRV-FTP .20). Cada host usa R1 como puerta de enlace.
2. En SRV-WEB activa HTTP con una página que diga Welcome to the web server. En SRV-FTP añade el usuario FTP student, contraseña student123.
3. En R1, `ip access-list extended STAFF-IN`: `deny tcp 192.168.10.0 0.0.0.255 host 192.168.100.20 eq ftp`, luego `permit ip any any`. En G0/0, `ip access-group STAFF-IN in`.
4. En R1, `ip access-list extended GUEST-IN`: `permit tcp 192.168.20.0 0.0.0.255 host 192.168.100.10 eq www`, `deny ip 192.168.20.0 0.0.0.255 192.168.100.0 0.0.0.255`, luego `permit ip any any`.
5. En G0/1, `ip access-group GUEST-IN in`.

## Comprueba tu trabajo

1. En PC2, Desktop > Web Browser: `http://192.168.100.10`. Luego Command Prompt: `ping 192.168.100.10`. Se abre la página Welcome to the web server. El ping recibe Destination host unreachable de 192.168.20.1.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/42-extended-acl/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/42-extended-acl/images/check-1b.png)

2. En PC1, Command Prompt: `ping 192.168.100.20`, luego `ftp 192.168.100.20`. El ping recibe respuestas. La conexión FTP agota el tiempo.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/42-extended-acl/images/check-2.png)

3. En R1: `show access-lists`. Las dos listas en orden, con coincidencias en el permit `eq www`, el deny de invitados y el deny `eq ftp`.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/42-extended-acl/images/check-3.png)

## Trampas comunes del examen

- Sin `permit ip any any` al final, el `deny ip any any` oculto bloquea todo lo demás.
- Una interfaz admite una ACL por dirección y protocolo. Un segundo `ip access-group ... in` sustituye al primero.

<details>
<summary>Pistas</summary>

- Una petición web es TCP al puerto 80, `www`. El control de FTP es TCP al puerto 21, `ftp`.
- El permit concreto va encima del deny amplio.
- En la entrada de la interfaz LAN el paquete se descarta antes de que R1 lo enrute.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip access-list extended STAFF-IN
 deny tcp 192.168.10.0 0.0.0.255 host 192.168.100.20 eq ftp
 permit ip any any
!
ip access-list extended GUEST-IN
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.100.10 eq www
 deny ip 192.168.20.0 0.0.0.255 192.168.100.0 0.0.0.255
 permit ip any any
!
interface GigabitEthernet0/0
 description Staff LAN
 ip address 192.168.10.1 255.255.255.0
 ip access-group STAFF-IN in
 no shutdown
!
interface GigabitEthernet0/1
 description Guest LAN
 ip address 192.168.20.1 255.255.255.0
 ip access-group GUEST-IN in
 no shutdown
!
interface GigabitEthernet0/2
 description Server LAN
 ip address 192.168.100.1 255.255.255.0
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

**SW3**

```
hostname SW3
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

1. **Síntoma:** En PC1, `ftp 192.168.100.20` conecta y pide un usuario. `show access-lists` en R1 tiene `eq www` en STAFF-IN. **Corrección:** En R1, dentro de `ip access-list extended STAFF-IN`, `no 10` y `10 deny tcp 192.168.10.0 0.0.0.255 host 192.168.100.20 eq ftp`.

   ![Síntoma 1](../../4-network-services-and-security/42-extended-acl/images/fault-1.png)

2. **Síntoma:** PC2 hace ping a SRV-WEB y SRV-FTP. `show ip interface g0/1` en R1 muestra GUEST-IN como lista de salida (outgoing). **Corrección:** En R1 G0/1, `no ip access-group GUEST-IN out` e `ip access-group GUEST-IN in`.

   ![Síntoma 2](../../4-network-services-and-security/42-extended-acl/images/fault-2.png)

   ![Síntoma 2](../../4-network-services-and-security/42-extended-acl/images/fault-2b.png)

3. **Síntoma:** Tras ese arreglo PC2 no abre http://192.168.100.10. `show access-lists` en R1 permite www al host 192.168.100.11. **Corrección:** En R1, dentro de `ip access-list extended GUEST-IN`, `no 10` y `10 permit tcp 192.168.20.0 0.0.0.255 host 192.168.100.10 eq www`.

   ![Síntoma 3](../../4-network-services-and-security/42-extended-acl/images/fault-3.png)

   ![Síntoma 3](../../4-network-services-and-security/42-extended-acl/images/fault-3b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../41-acl-estandar/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../43-port-security-seguridad-de-puertos/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20extended%20access%20lists.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20two%20PCs%20PC1%20and%20PC2%2C%20and%20two%20servers%20SRV-WEB%20and%20SRV-FTP.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%20and%20SW3%20G0%2F1%20to%20R1%20G0%2F2.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20SW3%20F0%2F1%20and%20SRV-FTP%20on%20SW3%20F0%2F2.%20Staff%20LAN%20192.168.10.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Guest%20LAN%20192.168.20.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC2%20at%20.11.%20Server%20LAN%20192.168.100.0%2F24%20with%20R1%20G0%2F2%20at%20.1%2C%20SRV-WEB%20at%20.10%20and%20SRV-FTP%20at%20.20.%20Each%20host%20uses%20R1%20as%20its%20gateway.%20SRV-WEB%20serves%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20web%20server.%20SRV-FTP%20has%20the%20FTP%20user%20student%20with%20password%20student123.%20Named%20extended%20access%20list%20STAFF-IN%2C%20inbound%20on%20R1%20G0%2F0%3A%20deny%20tcp%20192.168.10.0%200.0.0.255%20host%20192.168.100.20%20eq%20ftp%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20GUEST-IN%2C%20inbound%20on%20R1%20G0%2F1%3A%20permit%20tcp%20192.168.20.0%200.0.0.255%20host%20192.168.100.10%20eq%20www%2C%20then%20deny%20ip%20192.168.20.0%200.0.0.255%20192.168.100.0%200.0.0.255%2C%20then%20permit%20ip%20any%20any.%20So%20PC1%20reaches%20everything%20but%20FTP%20on%20SRV-FTP%2C%20and%20PC2%20reaches%20only%20the%20web%20page%20in%20the%20server%20LAN.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=42-extended-acl-bottom).
