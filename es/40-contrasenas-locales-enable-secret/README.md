# 40. Acceso al equipo con contraseñas locales y enable secret: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/40-local-passwords-enable-secret/) · Español · [Português](../../pt/40-senhas-locais-enable-secret/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, PC1, PC2](../../4-network-services-and-security/40-local-passwords-enable-secret/images/topology.png)

Un router 2911 y un switch 2960 reciben las contraseñas que un equipo guarda por sí solo: la consola, las líneas remotas, los usuarios locales y el enable secret.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐ · **Tiempo:** unos 20 minutos

**CCNA 200-301 v2.0:** 4.1 (Usuarios locales y AAA (TACACS+ y RADIUS)).

**v1.1, último día de examen 2 de febrero de 2027:** 5.3 (Contraseñas locales).

## Qué aprendes

- Proteger la línea de consola y el modo privilegiado
- Dar a cada administrador un usuario local con `login local`
- Distinguir un secret con hash de una contraseña tipo 7 en la configuración

## Descarga

| Archivo | Qué es |
|---|---|
| [`local-passwords-enable-secret-start.pkt`](../../4-network-services-and-security/40-local-passwords-enable-secret/local-passwords-enable-secret-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`local-passwords-enable-secret-solution.pkt`](../../4-network-services-and-security/40-local-passwords-enable-secret/local-passwords-enable-secret-solution.pkt) | El laboratorio terminado |
| [`local-passwords-enable-secret-broken.pkt`](../../4-network-services-and-security/40-local-passwords-enable-secret/local-passwords-enable-secret-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20device%20access%20with%20local%20passwords.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20A%20console%20cable%20also%20runs%20from%20PC1%20RS%20232%20to%20R1%20Console.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20PC1%20192.168.1.11%20and%20PC2%20192.168.1.12%2C%20both%20with%20the%20gateway%20192.168.1.1.%20On%20R1%20and%20SW1%3A%20enable%20secret%20Enable123%2C%20service%20password-encryption%2C%20and%20a%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20On%20R1%20also%20two%20local%20users%2C%20admin%20with%20secret%20Admin123%20and%20helpdesk%20with%20secret%20Help123%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20local%20and%20transport%20input%20telnet.%20PC1%20opens%20R1%20over%20the%20console%20cable%20and%20PC2%20opens%20R1%20by%20Telnet.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=40-local-passwords-enable-secret-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-16: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN 192.168.1.0/24: R1 G0/0 .1, PC1 .11 y PC2 .12, los dos PCs con la puerta de enlace 192.168.1.1.
2. En R1 y SW1: `enable secret Enable123` y `service password-encryption`.
3. En R1 y SW1, en `line console 0`: `password Console123`, `login` y `exec-timeout 5 0`.
4. En R1: `username admin secret Admin123` y `username helpdesk secret Help123`.
5. En R1, en `line vty 0 4`: `login local` y `transport input telnet`. Telnet mantiene corto el laboratorio: una red real usa SSH, como en el laboratorio 17.
6. Pruébalo: en PC1, Desktop > Terminal, entra con Console123 y luego `enable` con Enable123. En PC2, `telnet 192.168.1.1` como helpdesk con Help123. En `show running-config`, compara los hashes `secret 5` con la línea `password 7`.

## Comprueba tu trabajo

1. En PC1, Desktop > Terminal, OK, y pulsa Enter. R1 muestra User Access Verification y pide la contraseña de la línea antes de cualquier prompt.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/40-local-passwords-enable-secret/images/check-1.png)

2. En PC2, Desktop > Command Prompt: `telnet 192.168.1.1`. R1 pide un usuario: `login local` está funcionando.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/40-local-passwords-enable-secret/images/check-2.png)

## Trampas comunes del examen

- Con `enable password` y `enable secret` a la vez, el equipo acepta solo el secret.
- `service password-encryption` escribe tipo 7, que se revierte con facilidad. Los comandos `secret` guardan un hash.

<details>
<summary>Pistas</summary>

- La contraseña de una línea no hace nada hasta que la línea tiene también `login`.
- `login` pide la contraseña de la línea. `login local` pide un usuario de la lista del propio equipo.
- El cable de consola de PC1 no lleva IP: funciona antes de configurar ninguna dirección.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
service password-encryption
enable secret Enable123
username admin secret Admin123
username helpdesk secret Help123
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
line con 0
 password Console123
 login
 exec-timeout 5 0
line vty 0 4
 login local
 transport input telnet
end
```

**SW1**

```
hostname SW1
service password-encryption
enable secret Enable123
line con 0
 password Console123
 login
 exec-timeout 5 0
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** En PC1, Desktop > Terminal abre R1 en R1> sin pedir contraseña. **Corrección:** En R1 `line console 0`, `login`.

   ![Síntoma 1](../../4-network-services-and-security/40-local-passwords-enable-secret/images/fault-1.png)

2. **Síntoma:** En la misma terminal, `enable` pasa a R1# sin pedir contraseña. **Corrección:** En R1, `enable secret Enable123`.

   ![Síntoma 2](../../4-network-services-and-security/40-local-passwords-enable-secret/images/fault-2.png)

3. **Síntoma:** En PC2, `telnet 192.168.1.1` abre y R1 la cierra al instante, sin preguntar nada: Connection to 192.168.1.1 closed by foreign host. **Corrección:** En R1 `line vty 0 4`, `login local`.

   ![Síntoma 3](../../4-network-services-and-security/40-local-passwords-enable-secret/images/fault-3.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../17-gestion-de-equipos-consola-telnet-ssh/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../46-aaa-login-servidor-radius/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20device%20access%20with%20local%20passwords.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20A%20console%20cable%20also%20runs%20from%20PC1%20RS%20232%20to%20R1%20Console.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20PC1%20192.168.1.11%20and%20PC2%20192.168.1.12%2C%20both%20with%20the%20gateway%20192.168.1.1.%20On%20R1%20and%20SW1%3A%20enable%20secret%20Enable123%2C%20service%20password-encryption%2C%20and%20a%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20On%20R1%20also%20two%20local%20users%2C%20admin%20with%20secret%20Admin123%20and%20helpdesk%20with%20secret%20Help123%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20local%20and%20transport%20input%20telnet.%20PC1%20opens%20R1%20over%20the%20console%20cable%20and%20PC2%20opens%20R1%20by%20Telnet.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=40-local-passwords-enable-secret-bottom).
