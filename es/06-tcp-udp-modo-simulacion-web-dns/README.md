# 6. TCP y UDP en modo simulación: una página web y una consulta DNS: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../foundations/06-tcp-udp-web-dns-simulation/) · Español · [Português](../../pt/06-tcp-udp-modo-simulacao-web-dns/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, SRV1, PC1](../../foundations/06-tcp-udp-web-dns-simulation/images/topology.png)

Un PC y un servidor en un switch: abre una página web por su nombre y mira en modo simulación cómo la consulta DNS viaja por UDP y la página viaja por TCP.

**Sección:** Fundamentos · **Nivel:** ⭐ · **Tiempo:** unos 25 minutos

**CCNA 200-301 v2.0:** No aparece en los temas de la v2.0: sigue siendo la base.

**v1.1, último día de examen 2 de febrero de 2027:** 1.5 (TCP y UDP).

## Qué aprendes

- DNS en el puerto UDP 53 y HTTP en el puerto TCP 80
- El saludo de tres vías de TCP antes de la petición HTTP
- Leer las capas de cada paquete en el modo simulación de Packet Tracer

## Descarga

| Archivo | Qué es |
|---|---|
| [`tcp-udp-web-dns-simulation-start.pkt`](../../foundations/06-tcp-udp-web-dns-simulation/tcp-udp-web-dns-simulation-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`tcp-udp-web-dns-simulation-solution.pkt`](../../foundations/06-tcp-udp-web-dns-simulation/tcp-udp-web-dns-simulation-solution.pkt) | El laboratorio terminado |
| [`tcp-udp-web-dns-simulation-broken.pkt`](../../foundations/06-tcp-udp-web-dns-simulation/tcp-udp-web-dns-simulation-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20TCP%20and%20UDP%20with%20a%20web%20page%20and%20a%20DNS%20lookup.%20One%202960%20switch%20SW1.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20server%20SRV1%20on%20SW1%20F0%2F2%20at%20192.168.1.100%2C%20mask%20255.255.255.0.%20SRV1%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Hello%20from%20SRV1%20and%20DNS%20with%20an%20A%20record%20for%20www.lab.local%20pointing%20to%20192.168.1.100.%20PC1%20uses%20192.168.1.100%20as%20its%20DNS%20server.%20PC1%20must%20open%20www.lab.local%20in%20its%20web%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=06-tcp-udp-web-dns-simulation-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Dale a PC1 192.168.1.10/24 y a SRV1 192.168.1.100/24, con SRV1 como servidor DNS de PC1.
2. En SRV1, Services > DNS: actívalo y agrega un registro A www.lab.local hacia 192.168.1.100.
3. En SRV1, Services > HTTP: edita index.html para que diga Hello from SRV1.
4. Pasa a modo simulación, filtra por DNS, TCP y HTTP, y abre http://www.lab.local desde el navegador web de PC1.

## Comprueba tu trabajo

1. En PC1, Desktop > Web Browser: `http://www.lab.local`. La página Hello from SRV1.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../foundations/06-tcp-udp-web-dns-simulation/images/check-1.png)

2. En PC1, Desktop > Command Prompt: `nslookup www.lab.local`. Address 192.168.1.100 desde el servidor 192.168.1.100.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../foundations/06-tcp-udp-web-dns-simulation/images/check-2.png)

3. En modo simulación, abre el primer evento DNS y luego lee la lista de eventos. La consulta DNS va por UDP al puerto 53. Los eventos TCP van de PC1 a SRV1 y vuelven antes del primer evento HTTP.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../foundations/06-tcp-udp-web-dns-simulation/images/check-3.png)

## Trampas comunes del examen

- Las respuestas DNS van por UDP, pero una respuesta grande o una transferencia de zona usa el puerto TCP 53.
- TCP es orientado a conexión, con números de secuencia y acuses de recibo. UDP no tiene ninguno de los dos.

<details>
<summary>Pistas</summary>

- Activa DNS en la pestaña Services de SRV1: Packet Tracer lo trae apagado.
- En modo simulación, usa Edit Filters para mostrar solo DNS, TCP y HTTP.
- Haz clic en el cuadro de color de un evento para ver sus capas OSI.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
!
interface FastEthernet0/2
 switchport mode access
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** `nslookup www.lab.local` se queda sin respuesta en PC1, e `ipconfig /all` muestra el servidor DNS 192.168.1.1. **Corrección:** Pon el servidor DNS de PC1 en 192.168.1.100 (tenía 192.168.1.1, que no existe).

   ![Síntoma 1](../../foundations/06-tcp-udp-web-dns-simulation/images/fault-1.png)

2. **Síntoma:** En SRV1, Services > DNS muestra www.lab.local como 192.168.1.101, una dirección que ningún dispositivo tiene, así que la página sigue sin abrir después de la primera corrección. **Corrección:** En el servicio DNS de SRV1, apunta el registro A a 192.168.1.100.

   ![Síntoma 2](../../foundations/06-tcp-udp-web-dns-simulation/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../03-switch-tabla-de-direcciones-mac/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../32-ntp-cliente-servidor/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20TCP%20and%20UDP%20with%20a%20web%20page%20and%20a%20DNS%20lookup.%20One%202960%20switch%20SW1.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20server%20SRV1%20on%20SW1%20F0%2F2%20at%20192.168.1.100%2C%20mask%20255.255.255.0.%20SRV1%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Hello%20from%20SRV1%20and%20DNS%20with%20an%20A%20record%20for%20www.lab.local%20pointing%20to%20192.168.1.100.%20PC1%20uses%20192.168.1.100%20as%20its%20DNS%20server.%20PC1%20must%20open%20www.lab.local%20in%20its%20web%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=06-tcp-udp-web-dns-simulation-bottom).
