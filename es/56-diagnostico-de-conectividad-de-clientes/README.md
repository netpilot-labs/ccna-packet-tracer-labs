# 56. Diagnóstico de la conectividad de clientes: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/) · Español · [Português](../../pt/56-diagnostico-de-conectividade-de-clientes/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SW2, SRV1, PC1, PC2, AP1, LAPTOP1](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/topology.png)

Tres clientes que deben abrir la misma página web por nombre: un PC con DHCP, un PC con dirección estática y un portátil por Wi-Fi. El archivo con fallas detiene a cada uno por un motivo distinto.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐⭐ · **Tiempo:** unos 40 minutos

**CCNA 200-301 v2.0:** 1.6 (Conectividad de clientes cableados e inalámbricos), 1.7 (DHCPv4: cliente, servidor y relay).

**v1.1, último día de examen 2 de febrero de 2027:** 1.10 (Ajustes IP del cliente), 4.6 (Cliente y relay DHCP).

## Qué aprendes

- Revisar el problema de un cliente en orden: enlace, dirección, puerta de enlace, nombre, página
- Leer `ipconfig /all` y saber qué línea está mal
- Distinguir una clave de Wi-Fi equivocada de un problema de DHCP

## Descarga

| Archivo | Qué es |
|---|---|
| [`client-connectivity-troubleshooting-start.pkt`](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/client-connectivity-troubleshooting-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`client-connectivity-troubleshooting-solution.pkt`](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/client-connectivity-troubleshooting-solution.pkt) | El laboratorio terminado |
| [`client-connectivity-troubleshooting-broken.pkt`](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/client-connectivity-troubleshooting-broken.pkt) | El laboratorio terminado con 4 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20client%20connectivity%20lab%20with%20wired%20and%20wireless%20clients.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20AccessPoint-PT%20AP1%2C%20one%20server%20SRV1%2C%20two%20PCs%20and%20one%20laptop.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20AP1%20on%20SW1%20F0%2F3%2C%20SRV1%20on%20SW2%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.2.1%2F24.%20R1%20is%20the%20DHCP%20server%20for%20192.168.1.0%2F24%3A%20pool%20CLIENTS%20with%20the%20default%20router%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10%2C%20with%20192.168.1.1%20to%20192.168.1.50%20excluded.%20SRV1%20is%20192.168.2.10%20with%20the%20gateway%20192.168.2.1%2C%20runs%20DNS%20with%20the%20A%20record%20intranet.netlab.com%20for%20192.168.2.10%2C%20and%20serves%20the%20web%20page%20Welcome%20to%20the%20intranet.%20PC1%20uses%20DHCP.%20PC2%20has%20the%20static%20address%20192.168.1.20%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10.%20AP1%20has%20the%20SSID%20OFFICE%20with%20WPA2-PSK%20and%20the%20key%20Client2026.%20LAPTOP1%20is%20wireless%20on%20the%20SSID%20OFFICE%20with%20the%20same%20key%20and%20uses%20DHCP.%20Every%20client%20opens%20intranet.netlab.com%20in%20its%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=56-client-connectivity-troubleshooting-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-18: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Access point |
| LAPTOP1 | Laptop-PT | Laptop |

## Tareas

Abre el archivo de inicio y:

1. En R1, G0/0 192.168.1.1/24 y G0/1 192.168.2.1/24, las dos activas.
2. En R1, excluye de 192.168.1.1 a 192.168.1.50 y crea el pool DHCP CLIENTS para 192.168.1.0/24 con el router predeterminado 192.168.1.1 y el servidor DNS 192.168.2.10.
3. Da a SRV1 192.168.2.10/24 con la puerta de enlace 192.168.2.1. Activa DNS con el registro A intranet.netlab.com para 192.168.2.10, y edita la página web para que diga Welcome to the intranet.
4. Pon PC1 en DHCP. Da a PC2 192.168.1.20/24, la puerta de enlace 192.168.1.1 y el servidor DNS 192.168.2.10.
5. En AP1, pon el SSID OFFICE con WPA2-PSK y la clave Client2026. Conecta LAPTOP1 a esa red y ponlo en DHCP.
6. Abre intranet.netlab.com en el navegador de cada cliente.

## Comprueba tu trabajo

1. En PC1, Desktop > Command Prompt: `ipconfig /all`. Una dirección de 192.168.1.51 en adelante, la puerta de enlace 192.168.1.1 y el servidor DNS 192.168.2.10.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/check-1.png)

2. En LAPTOP1, Desktop > Web Browser: `intranet.netlab.com`. La página Welcome to the intranet.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/check-2.png)

3. En PC2, Command Prompt: `nslookup intranet.netlab.com`. El servidor 192.168.2.10 responde con 192.168.2.10. El primer intento puede agotar el tiempo.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/check-3.png)

## Trampas comunes del examen

- Una puerta de enlace equivocada nunca se nota dentro de la LAN: el cliente sigue haciendo ping a sus vecinos.
- Cuando la dirección funciona y el nombre no, la falla es de DNS, no de enrutamiento.

<details>
<summary>Pistas</summary>

- Una dirección que empieza por 169.254 significa que ningún servidor DHCP respondió, y un PC con el enlace caído muestra 0.0.0.0 en Packet Tracer: mira el enlace y el Wi-Fi antes que el pool.
- Haz ping a la puerta de enlace, después a la dirección del servidor y después a su nombre. El primero que falla indica la capa.
- Después de corregir un pool, un cliente guarda la respuesta vieja hasta que vuelve a pedir: `ipconfig /renew`.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip dhcp excluded-address 192.168.1.1 192.168.1.50
!
ip dhcp pool CLIENTS
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.2.10
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW2**

```
hostname SW2
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** La luz del enlace de PC1 está en rojo, y su `ipconfig` muestra la dirección 0.0.0.0. **Corrección:** En SW1 F0/1, `no shutdown`.

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-1.png)

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-1b.png)

2. **Síntoma:** PC2 hace ping a 192.168.1.1 pero no a 192.168.2.10. Su `ipconfig` muestra la puerta de enlace 192.168.1.254. **Corrección:** En PC2, pon la puerta de enlace 192.168.1.1.

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-2.png)

3. **Síntoma:** LAPTOP1 no tiene línea inalámbrica hacia AP1 y tiene una dirección 169.254. **Corrección:** En LAPTOP1, pon la clave WPA2 Client2026.

   ![Síntoma 3](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-3.png)

4. **Síntoma:** Con el enlace de PC1 corregido y después de `ipconfig /renew`, PC1 hace ping a 192.168.2.10 pero no abre intranet.netlab.com. Su `ipconfig /all` muestra el servidor DNS 192.168.2.100. LAPTOP1 recibe su servidor DNS del mismo pool. **Corrección:** En R1, en el pool CLIENTS, `dns-server 192.168.2.10`, y después `ipconfig /renew` en PC1 y LAPTOP1.

   ![Síntoma 4](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-4.png)

   ![Síntoma 4](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-4b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../34-relay-dhcp-ip-helper-address/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../10-vlans-puertos-de-acceso-datos-y-voz/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20client%20connectivity%20lab%20with%20wired%20and%20wireless%20clients.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20AccessPoint-PT%20AP1%2C%20one%20server%20SRV1%2C%20two%20PCs%20and%20one%20laptop.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20AP1%20on%20SW1%20F0%2F3%2C%20SRV1%20on%20SW2%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.2.1%2F24.%20R1%20is%20the%20DHCP%20server%20for%20192.168.1.0%2F24%3A%20pool%20CLIENTS%20with%20the%20default%20router%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10%2C%20with%20192.168.1.1%20to%20192.168.1.50%20excluded.%20SRV1%20is%20192.168.2.10%20with%20the%20gateway%20192.168.2.1%2C%20runs%20DNS%20with%20the%20A%20record%20intranet.netlab.com%20for%20192.168.2.10%2C%20and%20serves%20the%20web%20page%20Welcome%20to%20the%20intranet.%20PC1%20uses%20DHCP.%20PC2%20has%20the%20static%20address%20192.168.1.20%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10.%20AP1%20has%20the%20SSID%20OFFICE%20with%20WPA2-PSK%20and%20the%20key%20Client2026.%20LAPTOP1%20is%20wireless%20on%20the%20SSID%20OFFICE%20with%20the%20same%20key%20and%20uses%20DHCP.%20Every%20client%20opens%20intranet.netlab.com%20in%20its%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=56-client-connectivity-troubleshooting-bottom).
