# 46. AAA: login comprobado por un servidor RADIUS: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/46-aaa-radius-server-login/) · Español · [Português](../../pt/46-aaa-login-servidor-radius/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, SW1, SRV-AAA, PC-ADMIN](../../4-network-services-and-security/46-aaa-radius-server-login/images/topology.png)

Dos routers 2911 preguntan a un servidor RADIUS quién puede entrar, y usan un usuario local solo cuando el servidor no responde.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 4.1 (Usuarios locales y AAA (TACACS+ y RADIUS)).

**v1.1, último día de examen 2 de febrero de 2027:** 2.8 (Acceso de gestión), 5.8 (AAA).

## Qué aprendes

- Activar AAA y apuntar un router a un servidor RADIUS
- Crear listas de métodos de login con respaldo local
- Comparar RADIUS con TACACS+ para entrar a los equipos

## Descarga

| Archivo | Qué es |
|---|---|
| [`aaa-radius-server-login-start.pkt`](../../4-network-services-and-security/46-aaa-radius-server-login/aaa-radius-server-login-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`aaa-radius-server-login-solution.pkt`](../../4-network-services-and-security/46-aaa-radius-server-login/aaa-radius-server-login-solution.pkt) | El laboratorio terminado |
| [`aaa-radius-server-login-broken.pkt`](../../4-network-services-and-security/46-aaa-radius-server-login/aaa-radius-server-login-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20AAA%20logins%20checked%20by%20a%20RADIUS%20server.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20one%20server%20SRV-AAA%20and%20one%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW1%20G0%2F2%2C%20SRV-AAA%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20.1%2C%20R2%20G0%2F0%20is%20.2%2C%20SRV-AAA%20is%20.10%20and%20PC-ADMIN%20is%20.11%2C%20both%20hosts%20with%20the%20gateway%20192.168.1.1.%20SRV-AAA%20runs%20the%20AAA%20RADIUS%20service%20on%20port%201645%20with%20two%20clients%2C%20each%20given%20as%20IP%20address%2C%20key%20and%20name%20in%20that%20order%3A%20192.168.1.1%20Radius123%20R1%20and%20192.168.1.2%20Radius123%20R2.%20Its%20one%20user%20is%20netadmin%20with%20password%20Net12345.%20On%20R1%20and%20R2%3A%20aaa%20new-model%2C%20radius-server%20host%20192.168.1.10%20auth-port%201645%20key%20Radius123%2C%20aaa%20authentication%20login%20default%20group%20radius%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20localadmin%20with%20secret%20Local123%2C%20domain%20lab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20the%20console%20line%20with%20login%20authentication%20CONSOLE%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20authentication%20default%20and%20transport%20input%20ssh.%20PC-ADMIN%20logs%20in%20to%20R1%20and%20R2%20by%20SSH%20as%20netadmin.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=46-aaa-radius-server-login-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-16: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV-AAA | Server-PT | Server |
| PC-ADMIN | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN 192.168.1.0/24: R1 G0/0 .1, R2 G0/0 .2, SRV-AAA .10 y PC-ADMIN .11, los dos hosts con la puerta de enlace 192.168.1.1.
2. En SRV-AAA, Services > AAA: ponlo en On, puerto 1645. Añade los clientes R1 (192.168.1.1) y R2 (192.168.1.2), tipo Radius, clave Radius123, y el usuario netadmin con contraseña Net12345.
3. En R1 y R2: `username localadmin secret Local123`, `ip domain-name lab.local`, `crypto key generate rsa` con 1024 bits e `ip ssh version 2`.
4. En R1 y R2: `aaa new-model` y `radius-server host 192.168.1.10 auth-port 1645 key Radius123`.
5. En R1 y R2: `aaa authentication login default group radius local` y `aaa authentication login CONSOLE none`.
6. En R1 y R2: `login authentication CONSOLE` en `line console 0`. En `line vty 0 4`, `login authentication default` y `transport input ssh`.
7. Entra desde PC-ADMIN con `ssh -l netadmin 192.168.1.1` y Net12345. Luego pon en Off el servicio AAA de SRV-AAA y entra como localadmin con Local123: solo ahora responde la lista local. Vuelve a poner AAA en On.

## Comprueba tu trabajo

1. En R1: `show running-config | include radius`. La lista de login por defecto dice `group radius local`, y el servidor es 192.168.1.10. `show running-config | begin radius server` añade su puerto 1645 y la clave Radius123.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/46-aaa-radius-server-login/images/check-1.png)

2. En PC-ADMIN, Desktop > Command Prompt: `ssh -l netadmin 192.168.1.1`. R1 pide la contraseña, aunque no tiene un usuario local netadmin.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/46-aaa-radius-server-login/images/check-2.png)

3. En modo Simulation, mostrando solo RADIUS, pulsa Enter en ese prompt de contraseña sin escribir nada. R1 envía un paquete RADIUS a SRV-AAA, y vuelve otro. Haz clic en él cuando llegue a R1: la capa 7 de la pestaña OSI Model dice access reject, porque la contraseña estaba vacía.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/46-aaa-radius-server-login/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/46-aaa-radius-server-login/images/check-3b.png)

## Trampas comunes del examen

- `local` después de `group radius` se usa solo cuando ningún servidor responde, nunca cuando el servidor dice que no.
- RADIUS usa UDP y cifra solo la contraseña. TACACS+ usa TCP 49, cifra todo el paquete y separa la autenticación de la autorización.

<details>
<summary>Pistas</summary>

- Crea el usuario local antes de `aaa new-model`, para no quedarte fuera.
- La clave debe coincidir en el router y en su línea de cliente en el servidor.
- El servidor conoce a cada router por su dirección IP.
- Aquí la lista de la consola es `none` para abrir el laboratorio con facilidad. Un router real también pide login en la consola.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
ip domain-name lab.local
username localadmin secret Local123
aaa new-model
radius-server host 192.168.1.10 auth-port 1645 key Radius123
aaa authentication login default group radius local
aaa authentication login CONSOLE none
ip ssh version 2
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
line con 0
 login authentication CONSOLE
line vty 0 4
 login authentication default
 transport input ssh
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
ip domain-name lab.local
username localadmin secret Local123
aaa new-model
radius-server host 192.168.1.10 auth-port 1645 key Radius123
aaa authentication login default group radius local
aaa authentication login CONSOLE none
ip ssh version 2
interface GigabitEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
line con 0
 login authentication CONSOLE
line vty 0 4
 login authentication default
 transport input ssh
```

**SW1**

```
hostname SW1
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `show running-config | begin radius server` en R1 tiene la clave Radius321, mientras SRV-AAA tiene Radius123 para R1. Con dos claves distintas, netadmin no puede entrar a R1. Probar con la contraseña vacía no muestra esta falla: también se rechaza con la clave correcta. **Corrección:** En R1, `no radius-server host 192.168.1.10` y luego `radius-server host 192.168.1.10 auth-port 1645 key Radius123`.

   ![Síntoma 1](../../4-network-services-and-security/46-aaa-radius-server-login/images/fault-1.png)

2. **Síntoma:** `show running-config | include radius` en R2 apunta a 192.168.1.100, y `ping 192.168.1.100` falla. Ahí no responde ningún servidor, así que R2 solo tiene su lista local, y netadmin no está en ella. **Corrección:** En R2, `no radius-server host 192.168.1.100` y luego `radius-server host 192.168.1.10 auth-port 1645 key Radius123`.

   ![Síntoma 2](../../4-network-services-and-security/46-aaa-radius-server-login/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../40-contrasenas-locales-enable-secret/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../54-respaldo-de-configuracion-con-scp/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20AAA%20logins%20checked%20by%20a%20RADIUS%20server.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20one%20server%20SRV-AAA%20and%20one%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW1%20G0%2F2%2C%20SRV-AAA%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20.1%2C%20R2%20G0%2F0%20is%20.2%2C%20SRV-AAA%20is%20.10%20and%20PC-ADMIN%20is%20.11%2C%20both%20hosts%20with%20the%20gateway%20192.168.1.1.%20SRV-AAA%20runs%20the%20AAA%20RADIUS%20service%20on%20port%201645%20with%20two%20clients%2C%20each%20given%20as%20IP%20address%2C%20key%20and%20name%20in%20that%20order%3A%20192.168.1.1%20Radius123%20R1%20and%20192.168.1.2%20Radius123%20R2.%20Its%20one%20user%20is%20netadmin%20with%20password%20Net12345.%20On%20R1%20and%20R2%3A%20aaa%20new-model%2C%20radius-server%20host%20192.168.1.10%20auth-port%201645%20key%20Radius123%2C%20aaa%20authentication%20login%20default%20group%20radius%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20localadmin%20with%20secret%20Local123%2C%20domain%20lab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20the%20console%20line%20with%20login%20authentication%20CONSOLE%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20authentication%20default%20and%20transport%20input%20ssh.%20PC-ADMIN%20logs%20in%20to%20R1%20and%20R2%20by%20SSH%20as%20netadmin.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=46-aaa-radius-server-login-bottom).
