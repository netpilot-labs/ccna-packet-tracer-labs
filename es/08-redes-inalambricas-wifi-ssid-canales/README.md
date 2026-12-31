# 8. Conceptos básicos de redes inalámbricas: SSID, canales y un router hogareño: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/) · Español · [Português](../../pt/08-redes-sem-fio-wifi-ssid-canais/)

![Espacio de trabajo de Packet Tracer del laboratorio: PC1, HOME-RTR, Laptop1, Phone1](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/topology.png)

Un router hogareño con un SSID y WPA2-PSK, una laptop y un teléfono por Wi-Fi, y un PC por cable. El canal 6 lo configuras tú.

**Sección:** 1. Infraestructura de red y conectividad · **Nivel:** ⭐ · **Tiempo:** unos 20 minutos

**CCNA 200-301 v2.0:** 1.5 (Principios inalámbricos), 1.6 (Conectividad de clientes cableados e inalámbricos).

**v1.1, último día de examen 2 de febrero de 2027:** 1.11 (Principios inalámbricos).

## Qué aprendes

- Para qué sirven un SSID, un canal y una clave precompartida
- Por qué los canales 1, 6 y 11 de 2.4 GHz no se superponen
- Conectar clientes inalámbricos y comprobar que recibieron una dirección

## Descarga

| Archivo | Qué es |
|---|---|
| [`wireless-basics-ssid-channels-start.pkt`](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/wireless-basics-ssid-channels-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`wireless-basics-ssid-channels-solution.pkt`](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/wireless-basics-ssid-channels-solution.pkt) | El laboratorio terminado |
| [`wireless-basics-ssid-channels-broken.pkt`](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/wireless-basics-ssid-channels-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20basics%20lab.%20One%20HomeRouter-PT-AC%20named%20HOME-RTR%20with%20LAN%20192.168.0.1%2F24%20handing%20out%20addresses%20by%20DHCP%2C%20wireless%20SSID%20HOME-LAB%20on%202.4%20GHz%20channel%206%20with%20WPA2-PSK%20key%20Practice2026.%20Two%20wireless%20clients%2C%20Laptop1%20and%20Phone1%2C%20join%20HOME-LAB%20and%20get%20addresses%20by%20DHCP.%20One%20wired%20PC%2C%20PC1%2C%20on%20the%20home%20router%27s%20Ethernet%201%20port%2C%20also%20by%20DHCP.%20Every%20client%20must%20ping%20192.168.0.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=08-wireless-basics-ssid-channels-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| PC1 | PC-PT | PC |
| HOME-RTR | HomeRouter-PT-AC | WirelessRouterNewGeneration |
| Laptop1 | Laptop-PT | Laptop |
| Phone1 | SMARTPHONE-PT | Smartphone |

## Tareas

Abre el archivo de inicio y:

1. En HOME-RTR, GUI > Wireless > Basic Wireless Settings: pon el SSID HOME-LAB de 2.4 GHz y el canal 6 en Standard Channel, y guarda.
2. En la seguridad inalámbrica, elige WPA2 Personal con la clave Practice2026.
3. Comprueba que la LAN sea 192.168.0.1/24 con el servidor DHCP activo.
4. En Laptop1 y Phone1, Config > Wireless0: cambia el SSID que aparece por HOME-LAB y pon WPA2-PSK y la clave, con DHCP.
5. Pon PC1 en DHCP y haz ping a 192.168.0.1 desde cada cliente.

## Comprueba tu trabajo

1. Mira el área de trabajo. Líneas de señal inalámbrica de HOME-RTR a Laptop1 y a Phone1.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-1.png)

2. En Laptop1, Desktop > Command Prompt: `ipconfig` y luego `ping 192.168.0.1`. Una dirección 192.168.0.x y respuesta del router.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-2.png)

3. En HOME-RTR, GUI > Status > Wireless Network. Luego Status > Local Network > DHCP Client Table. En Wireless 2.4G, el SSID HOME-LAB y WPA2 Personal. La tabla de clientes muestra tres direcciones, sin el nombre de los equipos. El archivo de la solución abre en el canal 1, como en estas imágenes. En tu propio laboratorio, Standard Channel es el 6 que pusiste en la tarea 1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-3b.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-3c.png)

## Trampas comunes del examen

- Ocultar el SSID no es seguridad. Lo que protege es WPA2 con una clave fuerte.
- En 2.4 GHz solo los canales 1, 6 y 11 no se superponen en el plan de 20 MHz.

<details>
<summary>Pistas</summary>

- El SSID y la clave tienen que coincidir en el router y en el cliente, letra por letra.
- En Packet Tracer la línea inalámbrica aparece solo cuando el cliente ya se conectó.
- Un cliente que se conectó pero muestra 169.254.x no recibió DHCP.

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** Laptop1 no muestra línea inalámbrica hacia HOME-RTR. **Corrección:** En Laptop1, pon la clave Practice2026 (tenía Practice2025).

   ![Síntoma 1](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/fault-1.png)

2. **Síntoma:** Phone1 no muestra línea inalámbrica hacia HOME-RTR. **Corrección:** En Phone1, pon el SSID HOME-LAB (tenía HOME-LAB2).

   ![Síntoma 2](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../07-direccionamiento-ipv6-link-local-eui-64/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../09-proyecto-oficina-pequena-wifi-dhcp-dns-web/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20basics%20lab.%20One%20HomeRouter-PT-AC%20named%20HOME-RTR%20with%20LAN%20192.168.0.1%2F24%20handing%20out%20addresses%20by%20DHCP%2C%20wireless%20SSID%20HOME-LAB%20on%202.4%20GHz%20channel%206%20with%20WPA2-PSK%20key%20Practice2026.%20Two%20wireless%20clients%2C%20Laptop1%20and%20Phone1%2C%20join%20HOME-LAB%20and%20get%20addresses%20by%20DHCP.%20One%20wired%20PC%2C%20PC1%2C%20on%20the%20home%20router%27s%20Ethernet%201%20port%2C%20also%20by%20DHCP.%20Every%20client%20must%20ping%20192.168.0.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=08-wireless-basics-ssid-channels-bottom).
