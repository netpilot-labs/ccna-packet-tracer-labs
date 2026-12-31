# 54. Respaldo de la configuración con SCP: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/54-scp-config-backup-ios/) · Español · [Português](../../pt/54-backup-de-configuracao-com-scp/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, R2, SW1, PC-ADMIN](../../4-network-services-and-security/54-scp-config-backup-ios/images/topology.png)

Un router guarda una copia de la configuración de otro por SCP, el reemplazo cifrado de los respaldos por TFTP y FTP.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 4.1 (Usuarios locales y AAA (TACACS+ y RADIUS)), 4.2 (Transferencia segura de archivos (SFTP y SCP)).

**v1.1, último día de examen 2 de febrero de 2027:** 4.8 (Acceso remoto SSH).

## Qué aprendes

- Convertir un router en servidor SCP: SSH, un usuario local con privilegio 15 e `ip scp server enable`
- Enviar una configuración con `copy running-config scp:`
- Distinguir un problema de SSH de un problema de SCP

## Descarga

| Archivo | Qué es |
|---|---|
| [`scp-config-backup-ios-start.pkt`](../../4-network-services-and-security/54-scp-config-backup-ios/scp-config-backup-ios-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`scp-config-backup-ios-solution.pkt`](../../4-network-services-and-security/54-scp-config-backup-ios/scp-config-backup-ios-solution.pkt) | El laboratorio terminado |
| [`scp-config-backup-ios-broken.pkt`](../../4-network-services-and-security/54-scp-config-backup-ios/scp-config-backup-ios-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20a%20router%20configuration%20with%20SCP.%20Two%202911%20routers%2C%20one%202960%20switch%20and%20one%20PC%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC-ADMIN%20on%20SW1%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20the%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20with%20R1%20on%20.1%20and%20R2%20on%20.2%2C%20and%20PC-ADMIN%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1.%20R2%20has%20a%20static%20route%20to%20192.168.1.0%2F24%20through%2010.0.12.1.%20R2%20is%20the%20SCP%20server%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20aaa%20new-model%20with%20aaa%20authentication%20login%20default%20local%20and%20aaa%20authorization%20exec%20default%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20with%20login%20authentication%20CONSOLE%20on%20the%20console%20line%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20backup%20with%20privilege%2015%20and%20secret%20Backup123%2C%20ip%20scp%20server%20enable%2C%20and%20VTY%20lines%200%20to%204%20with%20transport%20input%20ssh.%20R1%20copies%20its%20running%20configuration%20to%20R2%20with%20copy%20running-config%20scp%3A.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=54-scp-config-backup-ios-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-16: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC-ADMIN | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En R1, G0/0 192.168.1.1/24 y G0/1 10.0.12.1/30, las dos activas. En R2, G0/1 10.0.12.2/30, activa, con una ruta estática a 192.168.1.0/24 por 10.0.12.1.
2. Da a PC-ADMIN 192.168.1.10/24 con la puerta de enlace 192.168.1.1.
3. En R2, pon el dominio netlab.local, crea claves RSA de 1024 bits y usa SSH versión 2.
4. En R2, activa `aaa new-model` con autenticación de login local y autorización de exec local, y añade el usuario backup con privilegio 15 y el secret Backup123. Da a la consola su propia lista, `aaa authentication login CONSOLE none` con `login authentication CONSOLE` en `line console 0`, para no quedarte nunca fuera de R2.
5. En R2, permite solo SSH en las líneas VTY 0 a 4 y activa `ip scp server enable`.
6. En R1, `copy running-config scp:` a 10.0.12.2 con el usuario backup y el nombre de archivo R1-config. Después busca el archivo en R2 con `dir flash:`.

## Comprueba tu trabajo

1. En R2: `show ip ssh`. SSH Enabled, version 2.0.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/54-scp-config-backup-ios/images/check-1.png)

2. En R2: `show running-config | include scp`. La línea `ip scp server enable`.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/54-scp-config-backup-ios/images/check-2.png)

3. En R1: `copy running-config scp:`. Responde con la dirección 10.0.12.2, el usuario backup y el nombre de archivo R1-config (Packet Tracer propone R1-confg). R2 responde y pide la contraseña.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/54-scp-config-backup-ios/images/check-3.png)

## Trampas comunes del examen

- TFTP envía una configuración sin login y sin cifrado. FTP tiene login, pero lo envía en texto claro. SCP cifra las dos cosas.
- SFTP y SCP funcionan sobre SSH en el puerto TCP 22, y son dos protocolos distintos.

<details>
<summary>Pistas</summary>

- SCP funciona dentro de SSH: primero haz que `ssh -l backup 10.0.12.2` funcione desde R1.
- El usuario de SCP necesita privilegio 15, o la copia se rechaza después de una contraseña correcta.
- `ip scp server enable` va en el router que recibe el archivo, no en el que lo envía.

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
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
ip domain-name netlab.local
ip ssh version 2
ip scp server enable
!
aaa new-model
aaa authentication login default local
aaa authentication login CONSOLE none
aaa authorization exec default local
!
username backup privilege 15 secret Backup123
!
interface GigabitEthernet0/1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
!
line con 0
 login authentication CONSOLE
!
line vty 0 4
 transport input ssh
!
end
```

**SW1**

```
hostname SW1
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** En R1, `ssh -l backup 10.0.12.2` se cierra enseguida, y la copia por SCP falla antes de pedir la contraseña. **Corrección:** En R2, `line vty 0 4` y después `transport input ssh`.

   ![Síntoma 1](../../4-network-services-and-security/54-scp-config-backup-ios/images/fault-1.png)

2. **Síntoma:** Después de esa corrección R2 vuelve a pedir la contraseña, pero todavía no es servidor SCP: en R2, `show running-config | include scp` no muestra nada. **Corrección:** En R2, `ip scp server enable`.

   ![Síntoma 2](../../4-network-services-and-security/54-scp-config-backup-ios/images/fault-2.png)

   ![Síntoma 2](../../4-network-services-and-security/54-scp-config-backup-ios/images/fault-2b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../46-aaa-login-servidor-radius/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../30-nat-estatico-y-pool-nat/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20a%20router%20configuration%20with%20SCP.%20Two%202911%20routers%2C%20one%202960%20switch%20and%20one%20PC%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC-ADMIN%20on%20SW1%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20the%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20with%20R1%20on%20.1%20and%20R2%20on%20.2%2C%20and%20PC-ADMIN%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1.%20R2%20has%20a%20static%20route%20to%20192.168.1.0%2F24%20through%2010.0.12.1.%20R2%20is%20the%20SCP%20server%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20aaa%20new-model%20with%20aaa%20authentication%20login%20default%20local%20and%20aaa%20authorization%20exec%20default%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20with%20login%20authentication%20CONSOLE%20on%20the%20console%20line%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20backup%20with%20privilege%2015%20and%20secret%20Backup123%2C%20ip%20scp%20server%20enable%2C%20and%20VTY%20lines%200%20to%204%20with%20transport%20input%20ssh.%20R1%20copies%20its%20running%20configuration%20to%20R2%20with%20copy%20running-config%20scp%3A.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=54-scp-config-backup-ios-bottom).
