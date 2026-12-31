# 38. TFTP y FTP: guardar y restaurar una configuración: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../foundations/38-tftp-ftp-config-backup/) · Español · [Português](../../pt/38-backup-de-configuracao-tftp-ftp/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, SRV1, PC1](../../foundations/38-tftp-ftp-config-backup/images/topology.png)

Copia la configuración de un router y de un switch a un servidor con TFTP y FTP, y luego recupera una.

**Sección:** Fundamentos · **Nivel:** ⭐ · **Tiempo:** unos 25 minutos

**CCNA 200-301 v2.0:** No aparece en los temas de la v2.0: sigue siendo la base.

**v1.1, último día de examen 2 de febrero de 2027:** 4.9 (TFTP y FTP).

## Qué aprendes

- Guardar una configuración activa con TFTP
- Hacer lo mismo con FTP, que pide usuario y contraseña
- Restaurar una configuración y saber con qué se combina

## Descarga

| Archivo | Qué es |
|---|---|
| [`tftp-ftp-config-backup-start.pkt`](../../foundations/38-tftp-ftp-config-backup/tftp-ftp-config-backup-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`tftp-ftp-config-backup-solution.pkt`](../../foundations/38-tftp-ftp-config-backup/tftp-ftp-config-backup-solution.pkt) | El laboratorio terminado |
| [`tftp-ftp-config-backup-broken.pkt`](../../foundations/38-tftp-ftp-config-backup/tftp-ftp-config-backup-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20configurations%20with%20TFTP%20and%20FTP.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%2C%20up%2C%20with%20the%20default%20gateway%20192.168.1.1.%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV1%20runs%20the%20TFTP%20service%20and%20the%20FTP%20service%20with%20the%20FTP%20user%20backup%2C%20password%20Backup123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20backup%20and%20ip%20ftp%20password%20Backup123.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=38-tftp-ftp-config-backup-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |

## Tareas

Abre el archivo de inicio y:

1. Direcciona la LAN 192.168.1.0/24: R1 G0/0 .1, la interfaz Vlan1 de SW1 .2, activa, con `ip default-gateway 192.168.1.1`, SRV1 .10 y PC1 .11, los dos hosts con la puerta de enlace 192.168.1.1.
2. En SRV1, Services > TFTP, comprueba que el servicio está en On. Services > FTP: On, y agrega el usuario backup con la contraseña Backup123 y los cinco permisos.
3. En R1, `ip ftp username backup` e `ip ftp password Backup123`.
4. Guarda R1 y SW1 en el servidor con `copy running-config tftp:`.
5. Guarda R1 otra vez con `copy running-config ftp:`, con otro nombre de archivo.

## Comprueba tu trabajo

1. En R1: `copy running-config tftp:`, host 192.168.1.10, nombre de archivo R1-confg. En SRV1, Services > TFTP. R1 dice OK con el número de bytes, y R1-confg está en la lista de archivos de SRV1.

   ![En Packet Tracer: Comprueba tu trabajo 1](../../foundations/38-tftp-ftp-config-backup/images/check-1.png)

2. En R1: `copy running-config ftp:`, host 192.168.1.10, nombre de archivo R1-ftp. En SRV1, Services > FTP. La copia termina con OK, y R1-ftp está en la lista de archivos FTP.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../foundations/38-tftp-ftp-config-backup/images/check-2.png)

3. En R1: `hostname TEST`, y luego `copy tftp: running-config`, host 192.168.1.10, archivo R1-confg. El prompt pasa de TEST otra vez a R1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../foundations/38-tftp-ftp-config-backup/images/check-3.png)

## Trampas comunes del examen

- TFTP usa el puerto UDP 69. FTP usa los puertos TCP 20 y 21.
- Copiar a running-config combina con lo que ya hay. Copiar a startup-config reemplaza el archivo.

<details>
<summary>Pistas</summary>

- Haz ping al servidor antes de copiar: un timeout es una falla de alcance, no de TFTP.
- TFTP no tiene login. FTP necesita el usuario en el servidor y el mismo en el router.
- Un switch necesita una dirección en la interfaz Vlan1, y la interfaz activa.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip ftp username backup
ip ftp password Backup123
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
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** En R1, `copy running-config tftp:` funciona pero `copy running-config ftp:` termina con No such Account. `show running-config` tiene `ip ftp password Backup321`. **Corrección:** En R1, `ip ftp password Backup123`.

   ![Síntoma 1](../../foundations/38-tftp-ftp-config-backup/images/fault-1.png)

2. **Síntoma:** En SW1, `copy running-config tftp:` a 192.168.1.10 termina en timeout. `show ip interface brief` muestra Vlan1 administratively down. **Corrección:** En la interfaz Vlan1 de SW1, `no shutdown`.

   ![Síntoma 2](../../foundations/38-tftp-ftp-config-backup/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../37-qos-clasificacion-y-marcado/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../51-api-rest-y-json-con-network-controller/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20configurations%20with%20TFTP%20and%20FTP.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%2C%20up%2C%20with%20the%20default%20gateway%20192.168.1.1.%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV1%20runs%20the%20TFTP%20service%20and%20the%20FTP%20service%20with%20the%20FTP%20user%20backup%2C%20password%20Backup123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20backup%20and%20ip%20ftp%20password%20Backup123.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=38-tftp-ftp-config-backup-bottom).
