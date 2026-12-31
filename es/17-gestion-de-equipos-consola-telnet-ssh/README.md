# 17. Gestión de equipos: consola, Telnet y SSH: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/) · Español · [Português](../../pt/17-gerencia-de-equipamentos-console-telnet-ssh/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, S1, PC-ADMIN](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/topology.png)

Un router 1941 y un switch 2960 gestionados desde un PC de administración: contraseña de consola, solo SSH en el router, Telnet y SSH en el switch.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 4.1 (Usuarios locales y AAA (TACACS+ y RADIUS)).

**v1.1, último día de examen 2 de febrero de 2027:** 2.8 (Acceso de gestión), 4.8 (Acceso remoto SSH).

## Qué aprendes

- Proteger la línea de consola con contraseña y tiempo de espera
- Configurar SSH versión 2 con un usuario local y claves RSA
- Elegir qué protocolos remotos acepta cada equipo con `transport input`

## Descarga

| Archivo | Qué es |
|---|---|
| [`device-management-console-telnet-ssh-https-start.pkt`](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/device-management-console-telnet-ssh-https-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`device-management-console-telnet-ssh-https-solution.pkt`](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/device-management-console-telnet-ssh-https-solution.pkt) | El laboratorio terminado |
| [`device-management-console-telnet-ssh-https-broken.pkt`](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/device-management-console-telnet-ssh-https-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20device%20management%20lab%20with%20console%2C%20Telnet%20and%20SSH.%20One%201941%20router%20R1%2C%20one%202960%20switch%20S1%20and%20one%20admin%20PC%20PC-ADMIN.%20R1%20G0%2F0%20%28192.168.99.1%2F24%29%20to%20S1%20G0%2F1%2C%20PC-ADMIN%20%28192.168.99.10%2C%20gateway%20192.168.99.1%29%20on%20S1%20F0%2F1%2C%20S1%20G0%2F1%20and%20F0%2F1%20in%20VLAN%2099%20MGMT%2C%20S1%20interface%20Vlan99%20192.168.99.2%20with%20ip%20default-gateway%20192.168.99.1.%20On%20both%20devices%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20local%20user%20admin%20secret%20Admin123%2C%20enable%20secret%20Enable123%2C%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20R1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20ssh%20only.%20S1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20telnet%20ssh.%20PC-ADMIN%20reaches%20R1%20by%20SSH%20and%20S1%20by%20Telnet%20and%20SSH.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=17-device-management-console-telnet-ssh-https-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| S1 | 2960-24TT | Switch |
| PC-ADMIN | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Pon S1 G0/1 y F0/1 en la VLAN 99 MGMT. Da a S1 interface Vlan99 192.168.99.2 e `ip default-gateway 192.168.99.1`, a R1 G0/0 192.168.99.1 y a PC-ADMIN 192.168.99.10/24 con puerta de enlace 192.168.99.1.
2. En los dos equipos: `ip domain-name netlab.local`, `crypto key generate rsa` con 1024 bits e `ip ssh version 2`.
3. En los dos equipos: `username admin secret Admin123` y `enable secret Enable123`.
4. En la línea de consola: `password Console123`, `login` y `exec-timeout 5 0`.
5. En las líneas VTY de R1: `login local` y `transport input ssh`. En las de S1: `login local` y `transport input telnet ssh`.
6. Desde PC-ADMIN, entra a R1 por SSH y a S1 por Telnet y por SSH.

## Comprueba tu trabajo

1. En PC-ADMIN, Desktop > Command Prompt: `telnet 192.168.99.1` y luego `telnet 192.168.99.2`. R1 cierra la conexión Telnet. S1 pide un usuario.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/check-1.png)

2. En PC-ADMIN: `ssh -l admin 192.168.99.1`. R1 responde por SSH y pide la contraseña.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/check-2.png)

## Trampas comunes del examen

- `login` usa la contraseña de la línea, `login local` usa los usuarios. Una línea VTY con `login` y sin contraseña rechaza a todos.
- SSH versión 2 necesita una clave de al menos 768 bits.

<details>
<summary>Pistas</summary>

- `crypto key generate rsa` necesita antes un hostname y un nombre de dominio.
- SSH desde un PC en Packet Tracer es `ssh -l <usuario> <dirección>`.
- El switch necesita su interfaz Vlan99 activa y en la misma VLAN que el PC para poder alcanzarlo.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c1900 technology-package securityk9
!
hostname R1
enable secret Enable123
ip domain-name netlab.local
username admin secret Admin123
ip ssh version 2
interface GigabitEthernet0/0
 ip address 192.168.99.1 255.255.255.0
 no shutdown
line con 0
 password Console123
 login
 exec-timeout 5 0
line vty 0 4
 login local
 transport input ssh
```

**S1**

```
hostname S1
enable secret Enable123
ip domain-name netlab.local
username admin secret Admin123
ip ssh version 2
vlan 99
 name MGMT
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 99
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 99
interface Vlan99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.99.1
line con 0
 password Console123
 login
 exec-timeout 5 0
line vty 0 4
 login local
 transport input telnet ssh
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `ssh -l admin 192.168.99.1` desde PC-ADMIN es rechazado, mientras `telnet 192.168.99.1` pide un usuario. **Corrección:** En R1 `line vty 0 4`, `transport input ssh` (estaba en telnet).

   ![Síntoma 1](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/fault-1.png)

2. **Síntoma:** PC-ADMIN no hace ping a 192.168.99.2 ni entra a S1, pero sí hace ping a R1. **Corrección:** En S1 interface Vlan99, `no shutdown`.

   ![Síntoma 2](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../29-proyecto-tres-sedes-ospf-nat-acl-ssh/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../40-contrasenas-locales-enable-secret/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20device%20management%20lab%20with%20console%2C%20Telnet%20and%20SSH.%20One%201941%20router%20R1%2C%20one%202960%20switch%20S1%20and%20one%20admin%20PC%20PC-ADMIN.%20R1%20G0%2F0%20%28192.168.99.1%2F24%29%20to%20S1%20G0%2F1%2C%20PC-ADMIN%20%28192.168.99.10%2C%20gateway%20192.168.99.1%29%20on%20S1%20F0%2F1%2C%20S1%20G0%2F1%20and%20F0%2F1%20in%20VLAN%2099%20MGMT%2C%20S1%20interface%20Vlan99%20192.168.99.2%20with%20ip%20default-gateway%20192.168.99.1.%20On%20both%20devices%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20local%20user%20admin%20secret%20Admin123%2C%20enable%20secret%20Enable123%2C%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20R1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20ssh%20only.%20S1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20telnet%20ssh.%20PC-ADMIN%20reaches%20R1%20by%20SSH%20and%20S1%20by%20Telnet%20and%20SSH.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=17-device-management-console-telnet-ssh-https-bottom).
