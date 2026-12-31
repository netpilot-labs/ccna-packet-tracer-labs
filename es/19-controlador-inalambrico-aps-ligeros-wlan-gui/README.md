# 19. Un controlador de LAN inalámbrica, APs ligeros y la GUI de WLAN: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/) · Español · [Português](../../pt/19-controladora-wireless-aps-lightweight-wlan-gui/)

![Espacio de trabajo de Packet Tracer del laboratorio: MLS1, SRV1, PC-ADMIN, LAP1, LAP2, WLC1, LAPTOP-GUEST, LAPTOP-STAFF](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/topology.png)

Un WLC-2504 maneja dos puntos de acceso ligeros con una WLAN de personal en WPA2-Enterprise y una de invitados en WPA2-PSK, configuradas desde su GUI web.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐⭐⭐ · **Tiempo:** unos 50 minutos

**CCNA 200-301 v2.0:** 1.5 (Principios inalámbricos), 2.2.b (Puertos para puntos de acceso).

**v1.1, último día de examen 2 de febrero de 2027:** 2.6 (Arquitecturas inalámbricas y modos de AP), 2.7 (Conexiones de componentes WLAN), 2.9 (Configuración WLAN por GUI).

## Qué aprendes

- Unir APs ligeros a un controlador de LAN inalámbrica
- Crear WLANs en la GUI del controlador y atar cada una a una VLAN
- Usar WPA2-Enterprise con un servidor RADIUS y WPA2-PSK lado a lado

## Descarga

| Archivo | Qué es |
|---|---|
| [`wlc-lightweight-aps-wlan-gui-start.pkt`](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/wlc-lightweight-aps-wlan-gui-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`wlc-lightweight-aps-wlan-gui-solution.pkt`](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/wlc-lightweight-aps-wlan-gui-solution.pkt) | El laboratorio terminado |
| [`wlc-lightweight-aps-wlan-gui-broken.pkt`](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/wlc-lightweight-aps-wlan-gui-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20controller%20lab.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20two%20LAP-PT%20lightweight%20access%20points%20LAP1%20and%20LAP2%2C%20one%20server%20SRV1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20two%20laptops%20LAPTOP-STAFF%20and%20LAPTOP-GUEST.%20VLAN%2010%20MGMT%20%2810.0.10.0%2F24%29%2C%20VLAN%2020%20STAFF%20%2810.0.20.0%2F24%29%20and%20VLAN%2030%20GUEST%20%2810.0.30.0%2F24%29%2C%20MLS1%20routes%20all%20three%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20each%20%2810.0.10.1%20to%20.30%20excluded%29.%20WLC1%20on%20MLS1%20F0%2F1%20%28802.1Q%20trunk%2C%20native%20VLAN%2010%29%20with%20management%20address%2010.0.10.5.%20LAP1%20on%20MLS1%20F0%2F2%20and%20LAP2%20on%20MLS1%20F0%2F3%2C%20both%20802.1Q%20trunks%20with%20native%20VLAN%2010%2C%20get%20addresses%20by%20DHCP%20and%20join%20WLC1.%20SRV1%20on%20MLS1%20F0%2F4%20in%20VLAN%2010%20at%2010.0.10.20%20runs%20RADIUS%20with%20client%20WLC1%2010.0.10.5%2C%20key%20Radius123%20and%20user%20staff1%20password%20Staff123.%20PC-ADMIN%20on%20MLS1%20F0%2F5%20in%20VLAN%2010%20at%2010.0.10.50%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.0.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20On%20WLC1%3A%20WLAN%20STAFF%20on%20VLAN%2020%20with%20WPA2-Enterprise%20against%20RADIUS%20server%2010.0.10.20%2C%20WLAN%20GUEST%20on%20VLAN%2030%20with%20WPA2-PSK%20key%20Guest2026.%20LAPTOP-STAFF%20joins%20STAFF%20as%20staff1%20and%20LAPTOP-GUEST%20joins%20GUEST%2C%20each%20by%20DHCP%2C%20and%20each%20pings%20its%20gateway.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=19-wlc-lightweight-aps-wlan-gui-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| MLS1 | 3560-24PS | Layer 3 switch |
| SRV1 | Server-PT | Server |
| PC-ADMIN | PC-PT | PC |
| LAP1 | LAP-PT | Lightweight access point |
| LAP2 | LAP-PT | Lightweight access point |
| WLC1 | WLC-2504 | Wireless LAN controller |
| LAPTOP-GUEST | Laptop-PT | Laptop |
| LAPTOP-STAFF | Laptop-PT | Laptop |

## Tareas

Abre el archivo de inicio y:

1. En MLS1, crea las VLANs 10 MGMT, 20 STAFF y 30 GUEST con SVIs en .1, `ip routing` y un pool DHCP por VLAN (10.0.10.1 a .30 excluidas).
2. Haz de MLS1 F0/1 a F0/3 (WLC1, LAP1 y LAP2) troncales 802.1Q con VLAN nativa 10, y de F0/4 y F0/5 puertos de acceso en la VLAN 10.
3. Da a WLC1 la dirección de gestión 10.0.10.5 y deja que LAP1 y LAP2 reciban dirección por DHCP y se unan a él.
4. Da a SRV1 la dirección 10.0.10.20/24 y a PC-ADMIN la 10.0.10.50/24, los dos con puerta de enlace 10.0.10.1. En SRV1, activa AAA con el cliente WLC1 10.0.10.5, la clave Radius123 y el usuario staff1 con contraseña Staff123.
5. En PC-ADMIN, abre http://10.0.10.5 y crea la cuenta de administrador (la solución usa admin y Cisco123). Luego inicia sesión en https://10.0.10.5 y crea la WLAN STAFF (VLAN 20, WPA2-Enterprise, RADIUS 10.0.10.20) y la WLAN GUEST (VLAN 30, WPA2-PSK Guest2026).
6. Une LAPTOP-STAFF a STAFF como staff1 y LAPTOP-GUEST a GUEST, y haz ping a cada puerta de enlace.

## Comprueba tu trabajo

1. En PC-ADMIN, Desktop > Web Browser: `https://10.0.10.5`. Se abre la página de inicio de sesión del Wireless LAN Controller. En los archivos de solución y con fallas, entra como admin con la contraseña Cisco123.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/check-1.png)

2. Mira el área de trabajo. Hay líneas inalámbricas de los puntos de acceso a LAPTOP-STAFF y LAPTOP-GUEST. Las dos laptops pueden elegir el mismo punto de acceso.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/check-2.png)

3. En LAPTOP-STAFF, Desktop > Command Prompt: `ipconfig` y `ping 10.0.20.1`. En LAPTOP-GUEST: `ping 10.0.30.1`. LAPTOP-STAFF tiene una dirección 10.0.20.x y las dos laptops reciben respuesta de su puerta de enlace.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/check-3b.png)

## Trampas comunes del examen

- WPA2-Enterprise pide a cada usuario un nombre y una contraseña que valida RADIUS. WPA2-PSK comparte una sola clave.
- Un puerto de AP en la VLAN equivocada le da una dirección al AP pero ningún controlador al que unirse. Sirven un troncal con la VLAN de gestión como nativa o un puerto de acceso en ella.

<details>
<summary>Pistas</summary>

- Un AP ligero no tiene configuración propia: encuentra el controlador en su VLAN y toma de él las WLANs.
- El puerto del controlador lleva etiquetadas las VLANs de las WLANs, así que el puerto del switch es troncal.
- La clave RADIUS debe coincidir en el controlador y en el servidor.
- En el archivo de inicio, PC-ADMIN puede mostrar una dirección 192.168.1.x: un controlador sin configurar tiene su propio servidor DHCP. La dirección que pones a mano la reemplaza.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**MLS1**

```
hostname MLS1
ip routing
vlan 10
 name MGMT
vlan 20
 name STAFF
vlan 30
 name GUEST
ip dhcp excluded-address 10.0.10.1 10.0.10.30
ip dhcp excluded-address 10.0.20.1 10.0.20.30
ip dhcp excluded-address 10.0.30.1 10.0.30.30
ip dhcp pool MGMT
 network 10.0.10.0 255.255.255.0
 default-router 10.0.10.1
ip dhcp pool STAFF
 network 10.0.20.0 255.255.255.0
 default-router 10.0.20.1
ip dhcp pool GUEST
 network 10.0.30.0 255.255.255.0
 default-router 10.0.30.1
interface Vlan10
 ip address 10.0.10.1 255.255.255.0
 no shutdown
interface Vlan20
 ip address 10.0.20.1 255.255.255.0
 no shutdown
interface Vlan30
 ip address 10.0.30.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/5
 switchport mode access
 switchport access vlan 10
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** LAPTOP-GUEST no muestra línea inalámbrica ni dirección. (LAPTOP-STAFF también falla hasta corregir la falla 2.) **Corrección:** En PC-ADMIN, entra en https://10.0.10.5 como admin con Cisco123 y pon la clave de la WLAN GUEST en Guest2026 (era Guest2025).

   ![Síntoma 1](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/fault-1.png)

   ![Síntoma 1](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/fault-1b.png)

2. **Síntoma:** LAPTOP-STAFF no se conecta a STAFF con staff1 y Staff123. **Corrección:** En PC-ADMIN, entra en https://10.0.10.5 como admin con Cisco123 y pon el secreto compartido del servidor RADIUS en Radius123 (era Radius321).

   ![Síntoma 2](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/fault-2.png)

3. **Síntoma:** LAP2 nunca se une a WLC1 y recibe una dirección 10.0.20.x. **Corrección:** En MLS1 F0/3, escribe `switchport trunk encapsulation dot1q`, `switchport mode trunk` y `switchport trunk native vlan 10`, como en F0/2 (era un puerto de acceso en la VLAN 20). `show interfaces trunk` muestra entonces Fa0/3 con VLAN nativa 10. LAP2 puede conservar su dirección 10.0.20.x anterior, así que reinicia el puerto: `shutdown`, espera 10 segundos, `no shutdown`. En cerca de un minuto LAP2 toma una dirección 10.0.10.x, y se une a WLC1.

   ![Síntoma 3](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/fault-3.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../18-telefonos-ip-vlan-de-voz/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../48-wlan-wpa2-psk-en-la-gui/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20controller%20lab.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20two%20LAP-PT%20lightweight%20access%20points%20LAP1%20and%20LAP2%2C%20one%20server%20SRV1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20two%20laptops%20LAPTOP-STAFF%20and%20LAPTOP-GUEST.%20VLAN%2010%20MGMT%20%2810.0.10.0%2F24%29%2C%20VLAN%2020%20STAFF%20%2810.0.20.0%2F24%29%20and%20VLAN%2030%20GUEST%20%2810.0.30.0%2F24%29%2C%20MLS1%20routes%20all%20three%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20each%20%2810.0.10.1%20to%20.30%20excluded%29.%20WLC1%20on%20MLS1%20F0%2F1%20%28802.1Q%20trunk%2C%20native%20VLAN%2010%29%20with%20management%20address%2010.0.10.5.%20LAP1%20on%20MLS1%20F0%2F2%20and%20LAP2%20on%20MLS1%20F0%2F3%2C%20both%20802.1Q%20trunks%20with%20native%20VLAN%2010%2C%20get%20addresses%20by%20DHCP%20and%20join%20WLC1.%20SRV1%20on%20MLS1%20F0%2F4%20in%20VLAN%2010%20at%2010.0.10.20%20runs%20RADIUS%20with%20client%20WLC1%2010.0.10.5%2C%20key%20Radius123%20and%20user%20staff1%20password%20Staff123.%20PC-ADMIN%20on%20MLS1%20F0%2F5%20in%20VLAN%2010%20at%2010.0.10.50%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.0.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20On%20WLC1%3A%20WLAN%20STAFF%20on%20VLAN%2020%20with%20WPA2-Enterprise%20against%20RADIUS%20server%2010.0.10.20%2C%20WLAN%20GUEST%20on%20VLAN%2030%20with%20WPA2-PSK%20key%20Guest2026.%20LAPTOP-STAFF%20joins%20STAFF%20as%20staff1%20and%20LAPTOP-GUEST%20joins%20GUEST%2C%20each%20by%20DHCP%2C%20and%20each%20pings%20its%20gateway.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=19-wlc-lightweight-aps-wlan-gui-bottom).
