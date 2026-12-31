# 35. Servidores DNS, web y correo: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/35-dns-web-email-servers/) · Español · [Português](../../pt/35-servidores-dns-web-e-email/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SW2, SRV-DNS, SRV-MAIL, SRV-WEB, PC1, PC2, PC3](../../4-network-services-and-security/35-dns-web-email-servers/images/topology.png)

Tres servidores en su propia LAN dan a tres PCs resolución de nombres, una página web y correo, a través de un router.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 4.4 (Problemas de registros DNS).

**v1.1, último día de examen 2 de febrero de 2027:** 4.3 (DHCP y DNS).

## Qué aprendes

- Agregar registros DNS y seguir una consulta con `nslookup`
- Servir una página web y abrirla por nombre
- Configurar un servidor de correo, dos buzones y dos clientes

## Descarga

| Archivo | Qué es |
|---|---|
| [`dns-web-email-servers-start.pkt`](../../4-network-services-and-security/35-dns-web-email-servers/dns-web-email-servers-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`dns-web-email-servers-solution.pkt`](../../4-network-services-and-security/35-dns-web-email-servers/dns-web-email-servers-solution.pkt) | El laboratorio terminado |
| [`dns-web-email-servers-broken.pkt`](../../4-network-services-and-security/35-dns-web-email-servers/dns-web-email-servers-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DNS%2C%20web%20and%20email%20servers.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20and%20three%20servers.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20F0%2F2%20and%20PC3%20on%20F0%2F3.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20SRV-DNS%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%20and%20SRV-MAIL%20on%20F0%2F3.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20PC1%2C%20PC2%20and%20PC3%20are%20192.168.1.11%2C%20192.168.1.12%20and%20192.168.1.13%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.2.%20R1%20G0%2F1%20is%20192.168.2.1%2F24%20and%20SRV-DNS%20is%20192.168.2.2%2C%20SRV-WEB%20192.168.2.3%20and%20SRV-MAIL%20192.168.2.4%2C%20each%20with%20the%20gateway%20192.168.2.1.%20SRV-DNS%20has%20the%20A%20records%20www.netlab.com%20for%20192.168.2.3%20and%20mail.netlab.com%20for%20192.168.2.4.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20netlab.com.%20SRV-MAIL%20has%20the%20mail%20domain%20netlab.com%20with%20the%20users%20user1%20%28password%20pass1%29%20and%20user2%20%28password%20pass2%29.%20Email%20is%20set%20up%20for%20user1%20on%20PC1%20and%20for%20user2%20on%20PC2%2C%20both%20on%20the%20mail%20server%20192.168.2.4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=35-dns-web-email-servers-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV-DNS | Server-PT | Server |
| SRV-MAIL | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. En R1, G0/0 192.168.1.1/24 y G0/1 192.168.2.1/24, las dos activas.
2. Da a PC1, PC2 y PC3 192.168.1.11, .12 y .13, puerta de enlace 192.168.1.1, servidor DNS 192.168.2.2. Da a SRV-DNS 192.168.2.2, SRV-WEB 192.168.2.3 y SRV-MAIL 192.168.2.4, puerta de enlace 192.168.2.1.
3. En SRV-DNS, Services > DNS, pon el servicio en On y agrega los registros A www.netlab.com con 192.168.2.3 y mail.netlab.com con 192.168.2.4.
4. En SRV-WEB, Services > HTTP, edita index.html para que diga Welcome to netlab.com.
5. En SRV-MAIL, Services > EMAIL, pon el dominio netlab.com y agrega user1 (contraseña pass1) y user2 (contraseña pass2).
6. En PC1, Desktop > Email, configura user1 con 192.168.2.4 como servidor de entrada y de salida. Haz lo mismo con user2 en PC2.

## Comprueba tu trabajo

1. En PC3, Desktop > Web Browser: `www.netlab.com`. La página Welcome to netlab.com.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/35-dns-web-email-servers/images/check-1.png)

2. En PC3, Command Prompt: `nslookup www.netlab.com`. El servidor 192.168.2.2 responde con 192.168.2.3.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/35-dns-web-email-servers/images/check-2.png)

3. En PC1, Desktop > Email, Compose: envía un mensaje a user2 en el dominio netlab.com. En PC2, Desktop > Email, Receive. PC1 indica que el envío funcionó, y el mensaje de user1 está en la bandeja de PC2.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/35-dns-web-email-servers/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/35-dns-web-email-servers/images/check-3b.png)

## Trampas comunes del examen

- DNS solo convierte el nombre en una dirección. La página web la sigue dando SRV-WEB.
- SMTP envía el correo y POP3 lo recoge. Packet Tracer los muestra como servidor de salida y de entrada.

<details>
<summary>Pistas</summary>

- Prueba la dirección IP del servidor cuando un nombre falla: si funciona, mira el DNS.
- Una dirección de correo es el nombre de usuario más el dominio puesto en el servidor de correo.
- Los servidores también necesitan puerta de enlace, o sus respuestas nunca salen de la LAN.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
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

1. **Síntoma:** En PC1, `www.netlab.com` no se abre, pero `http://192.168.2.3` sí. `nslookup www.netlab.com` responde 192.168.2.30. **Corrección:** En SRV-DNS, cambia el registro A de www.netlab.com a 192.168.2.3.

   ![Síntoma 1](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-1.png)

   ![Síntoma 1](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-1b.png)

   ![Síntoma 1](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-1c.png)

2. **Síntoma:** En PC3, `nslookup www.netlab.com` termina con DNS request timed out, y PC1 sí recibe respuesta. La misma salida nombra el servidor al que preguntó, 192.168.2.3. **Corrección:** En PC3, pon el servidor DNS 192.168.2.2.

   ![Síntoma 2](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-2.png)

3. **Síntoma:** PC1 no puede enviar correo (Connection timeout) ni hacer ping a 192.168.2.4, y R1 sí le hace ping. El `ipconfig` de SRV-MAIL muestra la puerta de enlace 192.168.2.254. **Corrección:** En SRV-MAIL, pon la puerta de enlace 192.168.2.1.

   ![Síntoma 3](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-3.png)

   ![Síntoma 3](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-3b.png)

   ![Síntoma 3](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-3c.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../31-pat-overload-rutas-estaticas/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../55-registros-dns-a-aaaa-cname/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DNS%2C%20web%20and%20email%20servers.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20and%20three%20servers.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20F0%2F2%20and%20PC3%20on%20F0%2F3.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20SRV-DNS%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%20and%20SRV-MAIL%20on%20F0%2F3.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20PC1%2C%20PC2%20and%20PC3%20are%20192.168.1.11%2C%20192.168.1.12%20and%20192.168.1.13%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.2.%20R1%20G0%2F1%20is%20192.168.2.1%2F24%20and%20SRV-DNS%20is%20192.168.2.2%2C%20SRV-WEB%20192.168.2.3%20and%20SRV-MAIL%20192.168.2.4%2C%20each%20with%20the%20gateway%20192.168.2.1.%20SRV-DNS%20has%20the%20A%20records%20www.netlab.com%20for%20192.168.2.3%20and%20mail.netlab.com%20for%20192.168.2.4.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20netlab.com.%20SRV-MAIL%20has%20the%20mail%20domain%20netlab.com%20with%20the%20users%20user1%20%28password%20pass1%29%20and%20user2%20%28password%20pass2%29.%20Email%20is%20set%20up%20for%20user1%20on%20PC1%20and%20for%20user2%20on%20PC2%2C%20both%20on%20the%20mail%20server%20192.168.2.4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=35-dns-web-email-servers-bottom).
