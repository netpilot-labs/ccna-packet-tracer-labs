# 55. Registros DNS: A, AAAA y CNAME, y las fallas que causan: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/) · Español · [Português](../../pt/55-registros-dns-a-aaaa-cname/)

![Espacio de trabajo de Packet Tracer del laboratorio: SW1, SRV-DNS, SRV-WEB, PC1, PC2](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/topology.png)

Un servidor web responde por IPv4, por IPv6 y con un segundo nombre, y tres registros DNS lo hacen posible.

**Sección:** 4. Servicios de red y seguridad · **Nivel:** ⭐⭐ · **Tiempo:** unos 30 minutos

**CCNA 200-301 v2.0:** 4.4 (Problemas de registros DNS).

**v1.1, último día de examen 2 de febrero de 2027:** 4.3 (DHCP y DNS).

## Qué aprendes

- Agregar registros A, AAAA y CNAME en un servidor DNS
- Ver qué registro usó una PC por la dirección a la que hace ping
- Distinguir un registro incorrecto de un servidor caído

## Descarga

| Archivo | Qué es |
|---|---|
| [`dns-records-a-aaaa-cname-start.pkt`](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/dns-records-a-aaaa-cname-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`dns-records-a-aaaa-cname-solution.pkt`](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/dns-records-a-aaaa-cname-solution.pkt) | El laboratorio terminado |
| [`dns-records-a-aaaa-cname-broken.pkt`](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/dns-records-a-aaaa-cname-broken.pkt) | El laboratorio terminado con 3 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20DNS%20records.%20One%202960%20switch%20SW1%2C%20two%20servers%20and%20two%20PCs%3A%20SRV-DNS%20on%20SW1%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%2C%20PC1%20on%20F0%2F3%20and%20PC2%20on%20F0%2F4%2C%20all%20in%20VLAN%201%20on%20the%20same%20LAN%2C%20with%20no%20router%20and%20no%20default%20gateway.%20SRV-DNS%20is%20192.168.1.2%2F24%20and%202001%3Adb8%3Aa%3A%3A2%2F64.%20SRV-WEB%20is%20192.168.1.3%2F24%20and%202001%3Adb8%3Aa%3A%3A3%2F64.%20PC1%20uses%20IPv4%20only%3A%20192.168.1.10%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%20no%20IPv6%20address%20or%20IPv6%20DNS%20server.%20PC2%20uses%20IPv4%20and%20IPv6%3A%20192.168.1.11%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%202001%3Adb8%3Aa%3A%3A11%2F64%20with%20the%20IPv6%20DNS%20server%202001%3Adb8%3Aa%3A%3A2.%20SRV-DNS%20runs%20DNS%20with%20exactly%20three%20records%3A%20an%20A%20record%20web.lab.local%20for%20192.168.1.3%2C%20an%20AAAA%20record%20web.lab.local%20for%202001%3Adb8%3Aa%3A%3A3%2C%20and%20a%20CNAME%20record%20www.lab.local%20that%20points%20to%20web.lab.local.%20SRV-WEB%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Welcome%20to%20web.lab.local.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=55-dns-records-a-aaaa-cname-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-16: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SRV-DNS | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Da a SRV-DNS 192.168.1.2/24 y 2001:db8:a::2/64, y a SRV-WEB 192.168.1.3/24 y 2001:db8:a::3/64. No hay router, así que ningún equipo necesita puerta de enlace.
2. Da a PC1 192.168.1.10/24 y el servidor DNS 192.168.1.2. Deja vacía su configuración IPv6.
3. Da a PC2 192.168.1.11/24 con el servidor DNS 192.168.1.2, y 2001:db8:a::11/64 con el servidor DNS IPv6 2001:db8:a::2.
4. En SRV-DNS, Services > DNS, pon el servicio en On y agrega un registro A web.lab.local con 192.168.1.3 y un registro AAAA web.lab.local con 2001:db8:a::3.
5. En la misma página, agrega un registro CNAME www.lab.local con el nombre de host web.lab.local.
6. En SRV-WEB, Services > HTTP, edita index.html para que diga Welcome to web.lab.local.

## Comprueba tu trabajo

1. En PC1, Command Prompt: `ping web.lab.local`. PC1 hace ping a 192.168.1.3, el registro A, y recibe respuestas.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/check-1.png)

2. En PC2, Command Prompt: `ping web.lab.local`. El mismo nombre, pero PC2 hace ping a 2001:DB8:A::3, el registro AAAA, y recibe respuestas.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/check-2.png)

3. En PC1, Command Prompt: `nslookup www.lab.local`. La respuesta es el nombre web.lab.local con la dirección 192.168.1.3: el alias llevó al nombre real.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/check-3.png)

4. En PC1, Desktop > Web Browser: `http://www.lab.local`. La página Welcome to web.lab.local.

   ![En Packet Tracer: Comprueba tu trabajo 4](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/check-4.png)

## Trampas comunes del examen

- A asocia un nombre a una dirección IPv4 y AAAA a una dirección IPv6. Un nombre puede tener los dos, y cada uno puede estar mal por separado.
- Un CNAME apunta a un nombre, nunca a una dirección.
- En Packet Tracer una PC con servidor DNS IPv6 no puede hacer ping a un alias, así que prueba www.lab.local desde PC1. Una PC real sí puede.

<details>
<summary>Pistas</summary>

- Primero haz ping a SRV-WEB por dirección. Si funciona y el nombre falla, el error está en el registro, no en el servidor.
- Lee la dirección en la primera línea del ping: es lo que dice el registro DNS.
- Un alias solo funciona si el nombre al que apunta tiene su propio registro.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 1
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 1
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 1
!
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 1
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** En PC1, `ping web.lab.local` va a 192.168.1.30 y no recibe respuesta, mientras que `ping 192.168.1.3` funciona. **Corrección:** En SRV-DNS, cambia el registro A de web.lab.local a 192.168.1.3.

   ![Síntoma 1](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/fault-1.png)

2. **Síntoma:** En PC2, `ping web.lab.local` va a 2001:DB8:A::30 y no recibe respuesta, mientras que `ping 2001:db8:a::3` funciona. **Corrección:** En SRV-DNS, cambia el registro AAAA de web.lab.local a 2001:db8:a::3.

   ![Síntoma 2](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/fault-2.png)

3. **Síntoma:** En PC1, `ping www.lab.local` no encuentra el host, incluso cuando web.lab.local ya funciona. El registro CNAME en SRV-DNS apunta a wed.lab.local, que no tiene registro. **Corrección:** En SRV-DNS, apunta el registro CNAME www.lab.local a web.lab.local.

   ![Síntoma 3](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/fault-3.png)

   ![Síntoma 3](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/fault-3b.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../35-servidores-dns-web-y-correo/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../41-acl-estandar/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20DNS%20records.%20One%202960%20switch%20SW1%2C%20two%20servers%20and%20two%20PCs%3A%20SRV-DNS%20on%20SW1%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%2C%20PC1%20on%20F0%2F3%20and%20PC2%20on%20F0%2F4%2C%20all%20in%20VLAN%201%20on%20the%20same%20LAN%2C%20with%20no%20router%20and%20no%20default%20gateway.%20SRV-DNS%20is%20192.168.1.2%2F24%20and%202001%3Adb8%3Aa%3A%3A2%2F64.%20SRV-WEB%20is%20192.168.1.3%2F24%20and%202001%3Adb8%3Aa%3A%3A3%2F64.%20PC1%20uses%20IPv4%20only%3A%20192.168.1.10%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%20no%20IPv6%20address%20or%20IPv6%20DNS%20server.%20PC2%20uses%20IPv4%20and%20IPv6%3A%20192.168.1.11%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%202001%3Adb8%3Aa%3A%3A11%2F64%20with%20the%20IPv6%20DNS%20server%202001%3Adb8%3Aa%3A%3A2.%20SRV-DNS%20runs%20DNS%20with%20exactly%20three%20records%3A%20an%20A%20record%20web.lab.local%20for%20192.168.1.3%2C%20an%20AAAA%20record%20web.lab.local%20for%202001%3Adb8%3Aa%3A%3A3%2C%20and%20a%20CNAME%20record%20www.lab.local%20that%20points%20to%20web.lab.local.%20SRV-WEB%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Welcome%20to%20web.lab.local.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=55-dns-records-a-aaaa-cname-bottom).
