# 50. Redes basadas en controlador con el Network Controller de Packet Tracer: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../5-ai-and-network-operations/50-network-controller-sdn/) · Español · [Português](../../pt/50-redes-baseadas-em-controladora-network-controller/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SW2, PC-ADMIN, PC1, NC1](../../5-ai-and-network-operations/50-network-controller-sdn/images/topology.png)

Un router y dos switches, gestionados desde un solo lugar. Les das un usuario, apuntas el Network Controller de Packet Tracer al primero, y él encuentra el resto.

**Sección:** 5. IA, operaciones y gestión de red · **Nivel:** ⭐⭐ · **Tiempo:** unos 35 minutos

**CCNA 200-301 v2.0:** 5.3 (Enfoques de gestión de red).

**v1.1, último día de examen 2 de febrero de 2027:** 6.2 (Redes basadas en controlador), 6.3 (Arquitectura definida por software).

## Qué aprendes

- Preparar un router y un switch para que un controlador los gestione
- Configurar el Network Controller y ejecutar un descubrimiento CDP desde su página web
- Distinguir el trabajo del controlador (una sola vista, un solo lugar para cambiar) del trabajo de los equipos (mover paquetes)

## Descarga

| Archivo | Qué es |
|---|---|
| [`network-controller-sdn-start.pkt`](../../5-ai-and-network-operations/50-network-controller-sdn/network-controller-sdn-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`network-controller-sdn-solution.pkt`](../../5-ai-and-network-operations/50-network-controller-sdn/network-controller-sdn-solution.pkt) | El laboratorio terminado |
| [`network-controller-sdn-broken.pkt`](../../5-ai-and-network-operations/50-network-controller-sdn/network-controller-sdn-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20controller-based%20networking%20with%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20Network%20Controller%20NC1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%2C%20PC-ADMIN%20to%20SW1%20F0%2F2%20and%20PC1%20to%20SW2%20F0%2F1.%20Everything%20is%20in%20VLAN%201%20on%20192.168.50.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.50.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.50.2%2C%20SW2%20interface%20Vlan1%20is%20192.168.50.3%2C%20NC1%20is%20192.168.50.10%2C%20PC-ADMIN%20is%20192.168.50.20%20and%20PC1%20is%20192.168.50.21%2C%20all%20with%20the%20gateway%20192.168.50.1.%20R1%2C%20SW1%20and%20SW2%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC-ADMIN%20has%20two%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.50.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Arows%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29.json%28%29%5B%22response%22%5D%0Aprint%28str%28len%28rows%29%29%20%2B%20%22%20devices%22%29%0Afor%20d%20in%20rows%3A%0A%20%20%20%20print%28str%28d.get%28%22managementIpAddress%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22hostname%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22collectionStatus%22%29%29%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=50-network-controller-sdn-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | ISR4331 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC-ADMIN | PC-PT | PC |
| PC1 | PC-PT | PC |
| NC1 | NetworkController | NetworkController |

## Tareas

Abre el archivo de inicio y:

1. En R1, G0/0/0 192.168.50.1/24, activa. En SW1 y SW2, interface Vlan1 192.168.50.2/24 y 192.168.50.3/24, activas, con la puerta de enlace 192.168.50.1.
2. En R1, SW1 y SW2: el enable secret Cisco123, el dominio lab.local, claves RSA de 1024 bits y el usuario local netops con privilegio 15 y el secret Cisco123. En `line vty 0 4`, `login local` y `transport input ssh telnet`.
3. Da a NC1 192.168.50.10/24, a PC-ADMIN 192.168.50.20/24 y a PC1 192.168.50.21/24, todos con la puerta de enlace 192.168.50.1.
4. En PC-ADMIN, abre http://192.168.50.10 en el Web Browser y crea la cuenta de administrador (la solución usa admin y Cisco123). Luego inicia sesión.
5. Abre Provisioning. En CREDENTIALS, agrega el usuario netops, Cisco123, con la contraseña de enable Cisco123.
6. En DISCOVERY, agrega un descubrimiento CDP desde 192.168.50.1 con ese usuario. Cuando diga Complete, abre NETWORK DEVICE: R1, SW1 y SW2 aparecen como Managed.
7. Abre Assurance y mira la topología que dibujó el controlador.

## Comprueba tu trabajo

1. En el archivo de solución, en PC-ADMIN, Programming: ejecuta `Discover devices`, espera dos minutos y ejecuta `List devices`. `Discover devices` muestra el usuario que agregó y un `discoveryId`. Luego `List devices`: `3 devices`, y `192.168.50.1 R1 Managed`, `192.168.50.2 SW1 Managed` y `192.168.50.3 SW2 Managed`. Tu propio controlador muestra los mismos tres en NETWORK DEVICE.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../5-ai-and-network-operations/50-network-controller-sdn/images/check-1.png)

2. En SW1: `show cdp neighbors`. R1 en Gig 0/1 y SW2 en Gig 0/2, los vecinos que sigue un descubrimiento CDP en equipos reales.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../5-ai-and-network-operations/50-network-controller-sdn/images/check-2.png)

3. En PC-ADMIN, Desktop > Web Browser: `http://192.168.50.10`. La página User Login del Network Controller. En la solución se entra con admin y la contraseña Cisco123.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../5-ai-and-network-operations/50-network-controller-sdn/images/check-3.png)

## Trampas comunes del examen

- El controlador es el punto de gestión y control. Los switches y routers siguen reenviando cada paquete: apaga NC1 y PC1 sigue haciendo ping a PC-ADMIN.
- Northbound es la API entre el controlador y tus scripts o aplicaciones. Southbound es cómo el controlador habla con los equipos (SSH, Telnet, SNMP, NETCONF, OpenFlow).
- En equipos reales un descubrimiento CDP solo llega donde corre CDP, y el controlador necesita un acceso SSH o Telnet que funcione. El controlador de Packet Tracer es más permisivo: encuentra y gestiona un equipo con CDP apagado o sus líneas VTY cerradas, siempre que el equipo responda en su dirección.

<details>
<summary>Pistas</summary>

- Al abrir, Packet Tracer pregunta si el controlador puede usar la red externa. Responde No: aquí nada la necesita.
- La página web del controlador puede tardar dos minutos en responder después de abrir el archivo. Si el navegador muestra una página vacía, pulsa Go otra vez.
- Estos archivos no guardan un descubrimiento terminado. En la solución, los dos scripts guardados en PC-ADMIN agregan el usuario, lo inician y muestran el resultado.
- El controlador de Packet Tracer gestiona los modelos ISR4321, ISR4331, 2960-24TT y 3650-24PS. Cualquier otro aparece como Unsupported.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
hostname R1
enable secret Cisco123
ip domain-name lab.local
username netops privilege 15 secret Cisco123
cdp run
ip ssh version 2
interface GigabitEthernet0/0/0
 ip address 192.168.50.1 255.255.255.0
 no shutdown
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

**SW1**

```
hostname SW1
enable secret Cisco123
ip domain-name lab.local
username netops privilege 15 secret Cisco123
cdp run
ip ssh version 2
interface Vlan1
 ip address 192.168.50.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.50.1
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

**SW2**

```
hostname SW2
enable secret Cisco123
ip domain-name lab.local
username netops privilege 15 secret Cisco123
cdp run
ip ssh version 2
interface Vlan1
 ip address 192.168.50.3 255.255.255.0
 no shutdown
ip default-gateway 192.168.50.1
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `Discover devices` se detiene en su primera llamada con `TypeError: 'NoneType' does not support indexing on line 8`, y los pings de PC-ADMIN a 192.168.50.10 no reciben respuesta. Corrige esta primero. **Corrección:** En NC1, Config, vuelve a poner la dirección 192.168.50.10/24. Espera dos minutos al controlador y ejecuta `Discover devices` otra vez.

   ![Síntoma 1](../../5-ai-and-network-operations/50-network-controller-sdn/images/fault-1.png)

2. **Síntoma:** Con NC1 corregido y un descubrimiento nuevo, `List devices` muestra `192.168.50.3 None Unreachable` para SW2, y los pings de PC-ADMIN a 192.168.50.3 no reciben respuesta. **Corrección:** En SW2 (`enable` pide el secret Cisco123), `interface vlan 1`, `no shutdown`. Espera un minuto, ejecuta `Discover devices` otra vez, espera dos minutos y ejecuta `List devices`: SW2 vuelve como `Managed`.

   ![Síntoma 2](../../5-ai-and-network-operations/50-network-controller-sdn/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../36-snmp-y-syslog/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../03-switch-tabla-de-direcciones-mac/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20controller-based%20networking%20with%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20Network%20Controller%20NC1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%2C%20PC-ADMIN%20to%20SW1%20F0%2F2%20and%20PC1%20to%20SW2%20F0%2F1.%20Everything%20is%20in%20VLAN%201%20on%20192.168.50.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.50.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.50.2%2C%20SW2%20interface%20Vlan1%20is%20192.168.50.3%2C%20NC1%20is%20192.168.50.10%2C%20PC-ADMIN%20is%20192.168.50.20%20and%20PC1%20is%20192.168.50.21%2C%20all%20with%20the%20gateway%20192.168.50.1.%20R1%2C%20SW1%20and%20SW2%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC-ADMIN%20has%20two%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.50.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Arows%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29.json%28%29%5B%22response%22%5D%0Aprint%28str%28len%28rows%29%29%20%2B%20%22%20devices%22%29%0Afor%20d%20in%20rows%3A%0A%20%20%20%20print%28str%28d.get%28%22managementIpAddress%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22hostname%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22collectionStatus%22%29%29%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=50-network-controller-sdn-bottom).
