# 51. Llamadas a una API REST y JSON desde un PC al Network Controller: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../foundations/51-rest-api-json-network-controller/) · Español · [Português](../../pt/51-api-rest-e-json-com-network-controller/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, PC1, NC1](../../foundations/51-rest-api-json-network-controller/images/topology.png)

Tus primeras llamadas a una API, de un PC a un controlador. Cuatro scripts cortos de Python piden un ticket, inician un descubrimiento, listan los equipos y sacan un valor del JSON que vuelve.

**Sección:** Fundamentos · **Nivel:** ⭐⭐⭐ · **Tiempo:** unos 40 minutos

**CCNA 200-301 v2.0:** No aparece en los temas de la v2.0: sigue siendo la base.

**v1.1, último día de examen 2 de febrero de 2027:** 6.5 (APIs REST), 6.7 (JSON).

## Qué aprendes

- Unir cada verbo HTTP con su trabajo: POST crea, GET lee, PUT actualiza, DELETE borra
- Pedir un ticket a una API REST y enviarlo en una cabecera
- Leer una respuesta JSON: objetos, arreglos, claves y valores

## Descarga

| Archivo | Qué es |
|---|---|
| [`rest-api-json-network-controller-start.pkt`](../../foundations/51-rest-api-json-network-controller/rest-api-json-network-controller-start.pkt) | Dispositivos colocados y cableados, sin configurar: haz aquí las tareas |
| [`rest-api-json-network-controller-solution.pkt`](../../foundations/51-rest-api-json-network-controller/rest-api-json-network-controller-solution.pkt) | El laboratorio terminado |
| [`rest-api-json-network-controller-broken.pkt`](../../foundations/51-rest-api-json-network-controller/rest-api-json-network-controller-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20REST%20API%20calls%20to%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20one%20Network%20Controller%20NC1%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%20and%20PC1%20to%20SW1%20F0%2F2.%20Everything%20is%20in%20VLAN%201%20on%20192.168.51.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.51.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.51.2%2C%20NC1%20is%20192.168.51.10%20and%20PC1%20is%20192.168.51.20%2C%20all%20with%20the%20gateway%20192.168.51.1.%20R1%20and%20SW1%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20version%202%20%28ip%20ssh%20version%202%29%2C%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC1%20has%20four%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Get%20ticket%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Aprint%28reply.status_code%29%0Aprint%28reply.text%29%0Aprint%28requests.get%28base%20%2B%20%22%2Fnetwork-device%22%29.status_code%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.51.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29%0Aprint%28answer.status_code%29%0Aprint%28answer.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Show%20SW1%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%2Fip-address%2F192.168.51.2%22%2C%20headers%3Dkind%29%0Adevice%20%3D%20answer.json%28%29%0Aprint%28device%5B%22hostname%22%5D%29%0Aprint%28device%5B%22managementIpAddress%22%5D%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=51-rest-api-json-network-controller-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | ISR4331 | Router |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| NC1 | NetworkController | NetworkController |

## Tareas

Abre el archivo de inicio y:

1. En R1, G0/0/0 192.168.51.1/24, activa. En SW1, interface Vlan1 192.168.51.2/24, activa, con la puerta de enlace 192.168.51.1. Da a NC1 192.168.51.10/24 y a PC1 192.168.51.20/24, los dos con la puerta de enlace 192.168.51.1.
2. En R1 y SW1: el enable secret Cisco123, el dominio lab.local, claves RSA de 1024 bits y el usuario local netops con privilegio 15 y el secret Cisco123. En `line vty 0 4`, `login local` y `transport input ssh telnet`.
3. En PC1, abre http://192.168.51.10 en el Web Browser y crea la cuenta de administrador admin con la contraseña Cisco123.
4. En PC1, Programming, crea un proyecto de Python que envíe POST a `http://192.168.51.10/api/v1/ticket` con el usuario y la contraseña en JSON. Imprime el código de estado y el cuerpo.
5. Envía GET a `/network-device` sin el ticket y después con él en la cabecera `X-Auth-Token`, y compara los dos códigos de estado.
6. Agrega el usuario de los equipos con POST a `/global-credential/cli` e inicia un descubrimiento CDP desde 192.168.51.1 con POST a `/discovery`. El script `Discover devices` del archivo de solución muestra los dos cuerpos.
7. Después de dos minutos, envía GET a `/network-device/ip-address/192.168.51.2` e imprime solo el hostname del JSON.

## Comprueba tu trabajo

1. En el archivo de solución, en PC1, Programming: ejecuta `Get ticket`. 201, después un JSON con un `serviceTicket`, y después 403 para la llamada que no envió ticket.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../foundations/51-rest-api-json-network-controller/images/check-1.png)

2. Ejecuta `Discover devices`, espera dos minutos y ejecuta `List devices`. 200, y después un JSON cuyo `response` es un arreglo con un objeto para R1 y otro para SW1.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../foundations/51-rest-api-json-network-controller/images/check-2.png)

   ![En Packet Tracer: Comprueba tu trabajo 2](../../foundations/51-rest-api-json-network-controller/images/check-2b.png)

3. Ejecuta `Show SW1`. Dos líneas: SW1 y 192.168.51.2, dos valores sacados del JSON por su clave.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../foundations/51-rest-api-json-network-controller/images/check-3.png)

## Trampas comunes del examen

- Los códigos que empiezan por 2 dicen que funcionó (200 OK, 201 Created). Con 4, la petición está mal (401 o 403 sin acceso válido, 404 no existe esa dirección). El controlador de Packet Tracer responde 403 si falta el ticket. Con 5, falló el servidor.
- Las claves JSON distinguen mayúsculas y minúsculas y van siempre entre comillas dobles. `{ }` es un objeto, `[ ]` es un arreglo, y no hay coma después del último elemento.
- De CRUD a HTTP: crear es POST, leer es GET, actualizar es PUT o PATCH, borrar es DELETE.

<details>
<summary>Pistas</summary>

- Al abrir, Packet Tracer pregunta si el controlador puede usar la red externa. Responde No: PC1 está dentro del laboratorio.
- El controlador puede tardar dos minutos en responder después de abrir el archivo. Ejecuta el script otra vez si la primera llamada falla.
- El orden es siempre el mismo: POST para pedir un ticket, guardar el `serviceTicket` y enviarlo en `X-Auth-Token` en cada llamada siguiente.
- En Python, `reply.json()` convierte el texto JSON en un diccionario, así que `reply.json()["response"]["serviceTicket"]` baja por dos claves.
- Los cuatro scripts están guardados en el archivo de solución, en PC1, Programming.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
hostname R1
enable secret Cisco123
username netops privilege 15 secret Cisco123
ip domain-name lab.local
ip ssh version 2
cdp run
interface GigabitEthernet0/0/0
 ip address 192.168.51.1 255.255.255.0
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
username netops privilege 15 secret Cisco123
ip domain-name lab.local
ip ssh version 2
cdp run
interface Vlan1
 ip address 192.168.51.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.51.1
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `Get ticket` imprime 404 y Not Found en lugar de 201, ningún `serviceTicket`, y luego 403. **Corrección:** En `Get ticket`, la dirección termina en `/ticket`, no en `/tickets`.

   ![Síntoma 1](../../foundations/51-rest-api-json-network-controller/images/fault-1.png)

2. **Síntoma:** `List devices` imprime 403 y "Ticket-based authorization: empty ticket.", aunque el mismo acceso funciona en `Discover devices`. **Corrección:** En `List devices`, el ticket va en la cabecera `X-Auth-Token`, no en `X-Token`.

   ![Síntoma 2](../../foundations/51-rest-api-json-network-controller/images/fault-2.png)

3. **Síntoma:** Después de un descubrimiento, `Show SW1` se detiene con `KeyError: hostName on line 11`. **Corrección:** En `Show SW1`, la clave es `hostname`, toda en minúsculas.

   ![Síntoma 3](../../foundations/51-rest-api-json-network-controller/images/fault-3.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../38-copia-de-configuracion-tftp-ftp/) · [Todos los laboratorios CCNA](../README.md)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20REST%20API%20calls%20to%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20one%20Network%20Controller%20NC1%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%20and%20PC1%20to%20SW1%20F0%2F2.%20Everything%20is%20in%20VLAN%201%20on%20192.168.51.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.51.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.51.2%2C%20NC1%20is%20192.168.51.10%20and%20PC1%20is%20192.168.51.20%2C%20all%20with%20the%20gateway%20192.168.51.1.%20R1%20and%20SW1%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20version%202%20%28ip%20ssh%20version%202%29%2C%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC1%20has%20four%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Get%20ticket%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Aprint%28reply.status_code%29%0Aprint%28reply.text%29%0Aprint%28requests.get%28base%20%2B%20%22%2Fnetwork-device%22%29.status_code%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.51.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29%0Aprint%28answer.status_code%29%0Aprint%28answer.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Show%20SW1%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%2Fip-address%2F192.168.51.2%22%2C%20headers%3Dkind%29%0Adevice%20%3D%20answer.json%28%29%0Aprint%28device%5B%22hostname%22%5D%29%0Aprint%28device%5B%22managementIpAddress%22%5D%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=51-rest-api-json-network-controller-bottom).
