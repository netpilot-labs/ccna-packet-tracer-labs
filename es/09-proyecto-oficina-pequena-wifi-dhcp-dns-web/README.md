# 9. Proyecto: una oficina pequeña con red inalámbrica, DHCP, DNS y servidor web: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/) · Español · [Português](../../pt/09-projeto-pequeno-escritorio-wifi-dhcp-dns-web/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SRV1, PC1, PC2, AP1, LAP1, LAP2, LAP3, PHONE1](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/topology.png)

El proyecto de la sección 1: un router, un switch, un servidor de DHCP, DNS y web, un access point con WPA2-PSK, tres laptops, un teléfono y dos PCs por cable.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐⭐ · **Tiempo:** unos 60 minutos

**CCNA 200-301 v2.0:** 1.5 (Principios inalámbricos), 1.6 (Conectividad de clientes cableados e inalámbricos).

**v1.1, último día de examen 2 de febrero de 2027:** 1.1 (Componentes de red), 1.2 (Arquitecturas de topología), 1.11 (Principios inalámbricos), 4.3 (DHCP y DNS), 5.10 (WLAN con WPA2 PSK).

## Qué aprendes

- Poner a trabajar los servicios DHCP, DNS y web de un servidor para toda una oficina
- Conectar clientes por cable e inalámbricos a una misma LAN
- Encontrar una falla a partir de lo que ve un cliente: sin dirección, sin puerta de enlace, sin Wi-Fi

## Descarga

| Archivo | Qué es |
|---|---|
| [`project-small-office-wireless-dhcp-dns-web-start.pkt`](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/project-small-office-wireless-dhcp-dns-web-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`project-small-office-wireless-dhcp-dns-web-solution.pkt`](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/project-small-office-wireless-dhcp-dns-web-solution.pkt) | El laboratorio terminado |
| [`project-small-office-wireless-dhcp-dns-web-broken.pkt`](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/project-small-office-wireless-dhcp-dns-web-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20small%20office%20network.%20One%201941%20router%20R1%20with%20G0%2F0%20192.168.1.1%2F24%20cabled%20to%202960%20switch%20SW1%20G0%2F1.%20Server%20SRV1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20runs%20DHCP%20for%20192.168.1.100%20to%20192.168.1.150%20with%20gateway%20192.168.1.1%20and%20DNS%20192.168.1.10%2C%20DNS%20with%20an%20A%20record%20for%20www.office.lab%20to%20192.168.1.10%2C%20and%20a%20web%20page.%20An%20AccessPoint-PT%20AP1%20on%20SW1%20F0%2F2%20with%20SSID%20OFFICE%20and%20WPA2-PSK%20key%20Office2026.%20Three%20wireless%20laptops%20LAP1%20to%20LAP3%20and%20one%20smartphone%20PHONE1%20on%20that%20SSID%2C%20and%20two%20wired%20PCs%20PC1%20and%20PC2%20on%20SW1%20F0%2F3%20and%20F0%2F4%2C%20all%20by%20DHCP.%20Every%20client%20gets%20an%20address%20from%20SRV1%20and%20opens%20www.office.lab.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=09-project-small-office-wireless-dhcp-dns-web-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Access point |
| LAP1 | Laptop-PT | Laptop |
| LAP2 | Laptop-PT | Laptop |
| LAP3 | Laptop-PT | Laptop |
| PHONE1 | SMARTPHONE-PT | Smartphone |

## Tareas

Abre el archivo de inicio y:

1. En R1, pon 192.168.1.1/24 en G0/0 y actívala.
2. En SRV1, pon 192.168.1.10/24 y luego activa DHCP (192.168.1.100 a .150, puerta de enlace .1, DNS .10), DNS (www.office.lab hacia .10) y HTTP.
3. En AP1, configura el SSID OFFICE con WPA2-PSK y la clave Office2026.
4. Conecta LAP1 a LAP3 y PHONE1 a OFFICE con DHCP, y pon PC1 y PC2 en DHCP.
5. Abre www.office.lab desde un cliente inalámbrico y desde uno por cable.

## Comprueba tu trabajo

1. Mira el área de trabajo. Líneas inalámbricas de AP1 a LAP1, LAP2, LAP3 y PHONE1.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/check-1.png)

2. En LAP1, Desktop > Command Prompt: `ipconfig /all`. Una dirección entre 192.168.1.100 y .150, puerta de enlace 192.168.1.1, DNS 192.168.1.10.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/check-2.png)

3. En PC2, Desktop > Web Browser: `www.office.lab`. La página web de SRV1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/check-3.png)

## Trampas comunes del examen

- La puerta de enlace que recibe un cliente sale del pool DHCP, no del router.
- Los clientes que no se conectan al Wi-Fi nunca piden una dirección. Arregla la clave antes que el DHCP.

<details>
<summary>Pistas</summary>

- Los servidores de Packet Tracer traen DHCP y DNS apagados. Activa cada uno.
- Un pool DHCP necesita sus propios campos de puerta de enlace y DNS, no solo el rango.
- Un access point pasa los clientes a la LAN cableada, así que el DHCP del servidor les llega.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c1900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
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
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 spanning-tree portfast
interface FastEthernet0/3
 switchport mode access
 spanning-tree portfast
interface FastEthernet0/4
 switchport mode access
 spanning-tree portfast
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** PC1 recibe dirección y `nslookup www.office.lab` responde, pero `ipconfig` muestra la puerta de enlace 192.168.1.254, así que nada fuera de la LAN responde. **Corrección:** En el pool DHCP de SRV1, pon la puerta de enlace 192.168.1.1.

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/fault-1.png)

2. **Síntoma:** Ningún cliente inalámbrico muestra una línea hacia AP1. **Corrección:** En AP1, pon la clave Office2026 (tenía Office2025).

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/fault-2.png)

3. **Síntoma:** PC2 no abre www.office.lab, e `ipconfig /all` muestra 192.168.1.200 con el servidor DNS 8.8.8.8. **Corrección:** Vuelve a poner PC2 en DHCP.

   ![Síntoma 3](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/fault-3.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../08-redes-inalambricas-wifi-ssid-canales/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../33-servidor-dhcp-en-un-router/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20small%20office%20network.%20One%201941%20router%20R1%20with%20G0%2F0%20192.168.1.1%2F24%20cabled%20to%202960%20switch%20SW1%20G0%2F1.%20Server%20SRV1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20runs%20DHCP%20for%20192.168.1.100%20to%20192.168.1.150%20with%20gateway%20192.168.1.1%20and%20DNS%20192.168.1.10%2C%20DNS%20with%20an%20A%20record%20for%20www.office.lab%20to%20192.168.1.10%2C%20and%20a%20web%20page.%20An%20AccessPoint-PT%20AP1%20on%20SW1%20F0%2F2%20with%20SSID%20OFFICE%20and%20WPA2-PSK%20key%20Office2026.%20Three%20wireless%20laptops%20LAP1%20to%20LAP3%20and%20one%20smartphone%20PHONE1%20on%20that%20SSID%2C%20and%20two%20wired%20PCs%20PC1%20and%20PC2%20on%20SW1%20F0%2F3%20and%20F0%2F4%2C%20all%20by%20DHCP.%20Every%20client%20gets%20an%20address%20from%20SRV1%20and%20opens%20www.office.lab.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=09-project-small-office-wireless-dhcp-dns-web-bottom).
