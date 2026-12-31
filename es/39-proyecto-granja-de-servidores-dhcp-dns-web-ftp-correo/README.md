# 39. Proyecto: una granja de servidores con DHCP, DNS, web, FTP y correo: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/) · Español · [Português](../../pt/39-projeto-farm-de-servidores-dhcp-dns-web-ftp-email/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW-A, SW-B, SW-SRV, SRV-DHCP, SRV-DNS, SRV-FTP, SRV-MAIL, SRV-WEB, PC-A1, PC-A2, PC-B1, PC-B2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/topology.png)

Dos LANs de usuarios lo reciben todo de una tercera: cinco servidores para DHCP, DNS, web, FTP y correo, unidos por un router que hace de relay DHCP y guarda su propia configuración por FTP.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐ · **Tiempo:** unos 60 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor y relay), 4.4 (Problemas de registros DNS).

**v1.1, último día de examen 2 de febrero de 2027:** 4.3 (DHCP y DNS), 4.6 (Cliente y relay DHCP), 4.9 (TFTP y FTP).

## Qué aprendes

- Juntar en una sola red los servicios de la sección
- Dar DHCP a dos LANs a través de un relay
- Llevar una falla al servicio correcto: dirección, nombre, ruta o servidor

## Descarga

| Archivo | Qué es |
|---|---|
| [`project-server-farm-dhcp-dns-web-ftp-email-start.pkt`](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/project-server-farm-dhcp-dns-web-ftp-email-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`project-server-farm-dhcp-dns-web-ftp-email-solution.pkt`](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/project-server-farm-dhcp-dns-web-ftp-email-solution.pkt) | El laboratorio terminado |
| [`project-server-farm-dhcp-dns-web-ftp-email-broken.pkt`](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/project-server-farm-dhcp-dns-web-ftp-email-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20server%20farm%20project%20with%20DHCP%2C%20DNS%2C%20web%2C%20FTP%20and%20email.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW-A%2C%20SW-B%20and%20SW-SRV%2C%20four%20PCs%20and%20five%20servers.%20R1%20G0%2F0%20to%20SW-A%20G0%2F1%2C%20with%20PC-A1%20on%20SW-A%20F0%2F1%20and%20PC-A2%20on%20F0%2F2.%20R1%20G0%2F1%20to%20SW-B%20G0%2F1%2C%20with%20PC-B1%20on%20SW-B%20F0%2F1%20and%20PC-B2%20on%20F0%2F2.%20R1%20G0%2F2%20to%20SW-SRV%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW-SRV%20F0%2F1%2C%20SRV-DNS%20on%20F0%2F2%2C%20SRV-WEB%20on%20F0%2F3%2C%20SRV-FTP%20on%20F0%2F4%20and%20SRV-MAIL%20on%20F0%2F5.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%2C%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20R1%20G0%2F2%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%2C%20SRV-DNS%20192.168.100.11%2C%20SRV-WEB%20192.168.100.12%2C%20SRV-FTP%20192.168.100.13%20and%20SRV-MAIL%20192.168.100.14%2C%20each%20with%20the%20gateway%20192.168.100.1%20and%20the%20DNS%20server%20192.168.100.11.%20SRV-DHCP%20has%20pool%20LANA%20for%20192.168.10.0%2F24%20%28gateway%20192.168.10.1%2C%20first%20address%20192.168.10.11%2C%2050%20users%29%20and%20pool%20LANB%20for%20192.168.20.0%2F24%20%28gateway%20192.168.20.1%2C%20first%20address%20192.168.20.11%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%20192.168.100.11.%20R1%20G0%2F0%20and%20G0%2F1%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20four%20PCs%20use%20DHCP.%20SRV-DNS%20has%20the%20A%20records%20www.farm.lab%20for%20192.168.100.12%2C%20ftp.farm.lab%20for%20192.168.100.13%20and%20mail.farm.lab%20for%20192.168.100.14.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20the%20server%20farm.%20SRV-FTP%20has%20the%20user%20student%2C%20password%20student123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20student%20and%20ip%20ftp%20password%20student123.%20SRV-MAIL%20has%20the%20mail%20domain%20farm.lab%20with%20the%20users%20alice%20%28password%20alice123%29%20and%20bob%20%28password%20bob123%29.%20Email%20is%20set%20up%20for%20alice%20on%20PC-A1%20and%20for%20bob%20on%20PC-B1%2C%20both%20on%20the%20mail%20server%20192.168.100.14.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=39-project-server-farm-dhcp-dns-web-ftp-email-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| SW-SRV | 2960-24TT | Switch |
| SRV-DHCP | Server-PT | Server |
| SRV-DNS | Server-PT | Server |
| SRV-FTP | Server-PT | Server |
| SRV-MAIL | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona R1: G0/0 192.168.10.1/24, G0/1 192.168.20.1/24 y G0/2 192.168.100.1/24. Direcciona los servidores: SRV-DHCP 192.168.100.10, SRV-DNS .11, SRV-WEB .12, SRV-FTP .13 y SRV-MAIL .14, cada uno con la puerta de enlace 192.168.100.1 y el servidor DNS 192.168.100.11.
2. En SRV-DHCP, pon DHCP en On y agrega el pool LANA (puerta de enlace 192.168.10.1, inicio 192.168.10.11) y el pool LANB (puerta de enlace 192.168.20.1, inicio 192.168.20.11), los dos con la máscara 255.255.255.0, el servidor DNS 192.168.100.11 y 50 usuarios. En R1 G0/0 y G0/1, `ip helper-address 192.168.100.10`. Pon los cuatro PCs en DHCP.
3. En SRV-DNS, pon DNS en On y agrega los registros A www.farm.lab con 192.168.100.12, ftp.farm.lab con 192.168.100.13 y mail.farm.lab con 192.168.100.14. En SRV-WEB, haz que index.html diga Welcome to the server farm.
4. En SRV-FTP, agrega el usuario student con la contraseña student123 y los cinco permisos. En R1, `ip ftp username student` e `ip ftp password student123`.
5. En SRV-MAIL, pon el dominio farm.lab y agrega alice (contraseña alice123) y bob (contraseña bob123). Configura el correo de alice en PC-A1 y el de bob en PC-B1, con 192.168.100.14 como los dos servidores.

## Comprueba tu trabajo

1. En PC-B1, Desktop > Command Prompt: `ipconfig /all`. Luego Desktop > Web Browser: `www.farm.lab`. Una dirección 192.168.20.x de la .11 en adelante con el servidor DNS 192.168.100.11, y la página Welcome to the server farm.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-1b.png)

2. En R1: `copy running-config ftp:`, host 192.168.100.13, nombre de archivo R1-confg. En SRV-FTP, Services > FTP. La copia termina con OK, y R1-confg está en la lista de archivos de SRV-FTP.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-2.png)

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-2b.png)

3. En PC-A1, Desktop > Email, Compose: envía un mensaje a bob en el dominio farm.lab. En PC-B1, Desktop > Email, Receive. El mensaje de alice está en la bandeja de bob en PC-B1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-3b.png)

## Trampas comunes del examen

- El servidor DNS que usa un PC viene de su pool DHCP, así que un pool equivocado rompe los nombres de toda una LAN.
- Un servidor con una puerta de enlace equivocada sigue respondiendo en su propia LAN. Pruébalo desde otra.

<details>
<summary>Pistas</summary>

- Constrúyelo en el orden en que un PC lo necesita: dirección, luego nombre, luego servicio.
- Las dos LANs de usuarios necesitan el helper. La LAN de servidores no.
- Prueba cada servidor primero por dirección IP y luego por nombre.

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
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.100.10
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.100.10
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.100.1 255.255.255.0
 no shutdown
!
ip ftp username student
ip ftp password student123
!
end
```

**SW-A**

```
hostname SW-A
!
end
```

**SW-B**

```
hostname SW-B
!
end
```

**SW-SRV**

```
hostname SW-SRV
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC-B1 y PC-B2 no reciben una dirección 192.168.20.x, y PC-A1 y PC-A2 tienen la suya. `show ip interface g0/1` en R1 dice Helper address is 192.168.100.11. **Corrección:** En R1 G0/1, `no ip helper-address 192.168.100.11` e `ip helper-address 192.168.100.10`.

   ![Síntoma 1](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-1.png)

   ![Síntoma 1](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-1b.png)

2. **Síntoma:** En PC-A1, `www.farm.lab` no se abre, pero `http://192.168.100.12` sí. `nslookup www.farm.lab` responde 192.168.100.21. **Corrección:** En SRV-DNS, cambia el registro A de www.farm.lab a 192.168.100.12.

   ![Síntoma 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-2.png)

   ![Síntoma 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-2b.png)

   ![Síntoma 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-2c.png)

3. **Síntoma:** PC-A1 no puede hacer ping a 192.168.100.13, y R1 sí. El `ipconfig` de SRV-FTP muestra la puerta de enlace 192.168.100.254. **Corrección:** En SRV-FTP, pon la puerta de enlace 192.168.100.1.

   ![Síntoma 3](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-3.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../47-vpn-ipsec-sitio-a-sitio/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../49-proyecto-banco-oficina-central-sucursales/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20server%20farm%20project%20with%20DHCP%2C%20DNS%2C%20web%2C%20FTP%20and%20email.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW-A%2C%20SW-B%20and%20SW-SRV%2C%20four%20PCs%20and%20five%20servers.%20R1%20G0%2F0%20to%20SW-A%20G0%2F1%2C%20with%20PC-A1%20on%20SW-A%20F0%2F1%20and%20PC-A2%20on%20F0%2F2.%20R1%20G0%2F1%20to%20SW-B%20G0%2F1%2C%20with%20PC-B1%20on%20SW-B%20F0%2F1%20and%20PC-B2%20on%20F0%2F2.%20R1%20G0%2F2%20to%20SW-SRV%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW-SRV%20F0%2F1%2C%20SRV-DNS%20on%20F0%2F2%2C%20SRV-WEB%20on%20F0%2F3%2C%20SRV-FTP%20on%20F0%2F4%20and%20SRV-MAIL%20on%20F0%2F5.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%2C%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20R1%20G0%2F2%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%2C%20SRV-DNS%20192.168.100.11%2C%20SRV-WEB%20192.168.100.12%2C%20SRV-FTP%20192.168.100.13%20and%20SRV-MAIL%20192.168.100.14%2C%20each%20with%20the%20gateway%20192.168.100.1%20and%20the%20DNS%20server%20192.168.100.11.%20SRV-DHCP%20has%20pool%20LANA%20for%20192.168.10.0%2F24%20%28gateway%20192.168.10.1%2C%20first%20address%20192.168.10.11%2C%2050%20users%29%20and%20pool%20LANB%20for%20192.168.20.0%2F24%20%28gateway%20192.168.20.1%2C%20first%20address%20192.168.20.11%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%20192.168.100.11.%20R1%20G0%2F0%20and%20G0%2F1%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20four%20PCs%20use%20DHCP.%20SRV-DNS%20has%20the%20A%20records%20www.farm.lab%20for%20192.168.100.12%2C%20ftp.farm.lab%20for%20192.168.100.13%20and%20mail.farm.lab%20for%20192.168.100.14.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20the%20server%20farm.%20SRV-FTP%20has%20the%20user%20student%2C%20password%20student123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20student%20and%20ip%20ftp%20password%20student123.%20SRV-MAIL%20has%20the%20mail%20domain%20farm.lab%20with%20the%20users%20alice%20%28password%20alice123%29%20and%20bob%20%28password%20bob123%29.%20Email%20is%20set%20up%20for%20alice%20on%20PC-A1%20and%20for%20bob%20on%20PC-B1%2C%20both%20on%20the%20mail%20server%20192.168.100.14.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=39-project-server-farm-dhcp-dns-web-ftp-email-bottom).
