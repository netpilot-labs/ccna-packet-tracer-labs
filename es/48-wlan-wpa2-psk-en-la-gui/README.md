# 48. Una WLAN con WPA2 PSK en la GUI del controlador: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/) · Español · [Português](../../pt/48-wlan-wpa2-psk-na-gui/)

![Espacio de trabajo de Packet Tracer del laboratorio: MLS1, PC-ADMIN, LAP1, WLC1, LAPTOP1, PHONE1](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/topology.png)

En la GUI web de un WLC-2504 creas una WLAN con WPA2-PSK, la unes a la VLAN del personal y conectas un portátil y un teléfono.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐ · **Tiempo:** unos 25 minutos

**CCNA 200-301 v2.0:** 1.5 (Principios inalámbricos), 1.6 (Conectividad de clientes cableados e inalámbricos), 2.2.b (Puertos para puntos de acceso).

**v1.1, último día de examen 2 de febrero de 2027:** 2.9 (Configuración WLAN por GUI), 5.9 (Protocolos de seguridad inalámbrica), 5.10 (WLAN con WPA2 PSK).

## Qué aprendes

- Crear en el controlador una interfaz dinámica para la VLAN de los clientes
- Crear en la GUI una WLAN con WPA2 y clave compartida
- Comprobar en qué VLAN queda un cliente inalámbrico

## Descarga

| Archivo | Qué es |
|---|---|
| [`wlan-wpa2-psk-gui-start.pkt`](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/wlan-wpa2-psk-gui-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`wlan-wpa2-psk-gui-solution.pkt`](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/wlan-wpa2-psk-gui-solution.pkt) | El laboratorio terminado |
| [`wlan-wpa2-psk-gui-broken.pkt`](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/wlan-wpa2-psk-gui-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20with%20WPA2-PSK%20on%20a%20controller.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20one%20LAP-PT%20lightweight%20access%20point%20LAP1%2C%20one%20admin%20PC%20PC-ADMIN%2C%20one%20laptop%20LAPTOP1%20and%20one%20smartphone%20PHONE1.%20WLC1%20port%201%20to%20MLS1%20F0%2F1%2C%20LAP1%20to%20MLS1%20F0%2F2%20and%20PC-ADMIN%20to%20MLS1%20F0%2F3.%20VLAN%2010%20MGMT%20is%2010.10.10.0%2F24%20and%20VLAN%2040%20STAFF%20is%2010.10.40.0%2F24.%20MLS1%20routes%20both%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20both%2C%20with%20.1%20to%20.30%20excluded%20in%20each.%20MLS1%20F0%2F1%20and%20F0%2F2%20are%20802.1Q%20trunks%20with%20native%20VLAN%2010%20that%20allow%20VLANs%2010%20and%2040%2C%20and%20F0%2F3%20is%20an%20access%20port%20in%20VLAN%2010.%20WLC1%20has%20the%20management%20address%2010.10.10.5%20with%20the%20gateway%2010.10.10.1%2C%20and%20a%20dynamic%20interface%20staff%20in%20VLAN%2040%20at%2010.10.40.5%20with%20the%20gateway%2010.10.40.1.%20LAP1%20gets%20its%20address%20by%20DHCP%20in%20VLAN%2010%20and%20joins%20WLC1.%20PC-ADMIN%20is%2010.10.10.10%20with%20the%20gateway%2010.10.10.1%20and%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.10.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20WLAN%20CORP%20on%20WLC1%20uses%20the%20interface%20staff%20and%20WPA2-PSK%20with%20the%20key%20NetLab2026.%20LAPTOP1%20and%20PHONE1%20join%20CORP%20with%20that%20key%2C%20get%20addresses%20by%20DHCP%20in%20VLAN%2040%20and%20ping%2010.10.40.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=48-wlan-wpa2-psk-gui-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| MLS1 | 3560-24PS | Layer 3 switch |
| PC-ADMIN | PC-PT | PC |
| LAP1 | LAP-PT | Lightweight access point |
| WLC1 | WLC-2504 | Wireless LAN controller |
| LAPTOP1 | Laptop-PT | Laptop |
| PHONE1 | SMARTPHONE-PT | Smartphone |

## Tareas

Abre el archivo de inicio y:

1. En MLS1: `ip routing`, VLAN 10 MGMT y 40 STAFF, `interface vlan 10` 10.10.10.1/24 e `interface vlan 40` 10.10.40.1/24.
2. En MLS1, un pool DHCP por VLAN con su .1 como puerta de enlace, y .1 a .30 excluidas en las dos.
3. En MLS1, F0/1 (WLC1) y F0/2 (LAP1) como trunks 802.1Q con VLAN nativa 10 y las VLAN 10 y 40 permitidas. F0/3 como puerto de acceso en la VLAN 10.
4. Da a WLC1 la dirección de gestión 10.10.10.5/24 con la puerta de enlace 10.10.10.1 (Config > Management), y a PC-ADMIN 10.10.10.10/24 con la misma puerta de enlace. Deja que LAP1 tome su dirección por DHCP y se una a WLC1.
5. En PC-ADMIN, Desktop > Web Browser, abre http://10.10.10.5 y crea la cuenta de administrador (la solución usa admin y Cisco123). Luego inicia sesión en https://10.10.10.5. En Controller > Interfaces, añade la interfaz staff: VLAN 40, puerto 1, 10.10.40.5/24, puerta de enlace y servidor DHCP primario 10.10.40.1.
6. En WLANs, crea CORP: activada, interfaz staff, y en la pestaña Security WPA2 con PSK y la clave NetLab2026. Conecta LAPTOP1 y PHONE1 a CORP con esa clave, los dos por DHCP.

## Comprueba tu trabajo

1. En PC-ADMIN, Desktop > Web Browser: `https://10.10.10.5`. Se abre la página de inicio de sesión Wireless LAN Controller. En los archivos de solución y con fallas, entra como admin con la contraseña Cisco123.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/check-1.png)

2. En LAPTOP1, Desktop > Command Prompt: `ipconfig`, luego `ping 10.10.40.1`. Una dirección 10.10.40.x desde .31, y respuestas de MLS1.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/check-2.png)

3. En PHONE1, Desktop > IP Configuration. Luego mira el espacio de trabajo. PHONE1 también tiene una dirección 10.10.40.x, y los dos clientes muestran una línea inalámbrica a LAP1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/check-3.png)

## Trampas comunes del examen

- WPA2-PSK es Personal: una clave para todos. WPA2-Enterprise usa 802.1X y un servidor RADIUS.
- En el controlador, las interfaces son lógicas (management, dinámicas) y los puertos son físicos.

<details>
<summary>Pistas</summary>

- LAP1 no tiene ajustes propios: toma todas las WLAN de WLC1.
- Una WLAN se crea desactivada. Marca Enabled en su pestaña General.
- La VLAN del cliente viene de la interfaz que usa la WLAN.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**MLS1**

```
hostname MLS1
ip routing
vlan 10
 name MGMT
vlan 40
 name STAFF
ip dhcp excluded-address 10.10.10.1 10.10.10.30
ip dhcp excluded-address 10.10.40.1 10.10.40.30
ip dhcp pool MGMT
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
ip dhcp pool STAFF
 network 10.10.40.0 255.255.255.0
 default-router 10.10.40.1
interface Vlan10
 ip address 10.10.10.1 255.255.255.0
 no shutdown
interface Vlan40
 ip address 10.10.40.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,40
interface FastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,40
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 10
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** LAPTOP1 no recibe dirección de la red (169.254.x.x) y no hace ping a 10.10.40.1, mientras PHONE1 está conectado a CORP. **Corrección:** En LAPTOP1, pon la clave WPA2-PSK de CORP en NetLab2026 (era NetLab2025).

   ![Síntoma 1](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/fault-1.png)

   ![Síntoma 1](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/fault-1b.png)

2. **Síntoma:** PHONE1 recibe una dirección 10.10.10.x en lugar de una 10.10.40.x. **Corrección:** En PC-ADMIN, abre https://10.10.10.5 y entra como admin con Cisco123. En WLANs, pon la interfaz de la WLAN CORP en staff (era management). Luego vuelve a conectar PHONE1.

   ![Síntoma 2](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../19-controlador-inalambrico-aps-ligeros-wlan-gui/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../20-proyecto-campus-vlans-hsrp-etherchannel-dhcp/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20with%20WPA2-PSK%20on%20a%20controller.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20one%20LAP-PT%20lightweight%20access%20point%20LAP1%2C%20one%20admin%20PC%20PC-ADMIN%2C%20one%20laptop%20LAPTOP1%20and%20one%20smartphone%20PHONE1.%20WLC1%20port%201%20to%20MLS1%20F0%2F1%2C%20LAP1%20to%20MLS1%20F0%2F2%20and%20PC-ADMIN%20to%20MLS1%20F0%2F3.%20VLAN%2010%20MGMT%20is%2010.10.10.0%2F24%20and%20VLAN%2040%20STAFF%20is%2010.10.40.0%2F24.%20MLS1%20routes%20both%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20both%2C%20with%20.1%20to%20.30%20excluded%20in%20each.%20MLS1%20F0%2F1%20and%20F0%2F2%20are%20802.1Q%20trunks%20with%20native%20VLAN%2010%20that%20allow%20VLANs%2010%20and%2040%2C%20and%20F0%2F3%20is%20an%20access%20port%20in%20VLAN%2010.%20WLC1%20has%20the%20management%20address%2010.10.10.5%20with%20the%20gateway%2010.10.10.1%2C%20and%20a%20dynamic%20interface%20staff%20in%20VLAN%2040%20at%2010.10.40.5%20with%20the%20gateway%2010.10.40.1.%20LAP1%20gets%20its%20address%20by%20DHCP%20in%20VLAN%2010%20and%20joins%20WLC1.%20PC-ADMIN%20is%2010.10.10.10%20with%20the%20gateway%2010.10.10.1%20and%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.10.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20WLAN%20CORP%20on%20WLC1%20uses%20the%20interface%20staff%20and%20WPA2-PSK%20with%20the%20key%20NetLab2026.%20LAPTOP1%20and%20PHONE1%20join%20CORP%20with%20that%20key%2C%20get%20addresses%20by%20DHCP%20in%20VLAN%2040%20and%20ping%2010.10.40.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=48-wlan-wpa2-psk-gui-bottom).
