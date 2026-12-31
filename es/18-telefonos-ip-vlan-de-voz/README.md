# 18. Teléfonos IP en una VLAN de voz: laboratorio de Cisco Packet Tracer para el CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/18-ip-phones-voice-vlan/) · Español · [Português](../../pt/18-telefones-ip-vlan-de-voz/)

![Espacio de trabajo de Packet Tracer del laboratorio: R1, SW1, PC1, PHONE1, PHONE2](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/topology.png)

Dos teléfonos IP 7960 en un 3560-24PS reciben su dirección y su extensión de un router 2811, en una VLAN de voz junto a la VLAN de datos.

**Sección:** 2. Conmutación y acceso a la red · **Nivel:** ⭐⭐ · **Tiempo:** unos 40 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor y relay), 2.2.c (Puertos para teléfonos IP).

**v1.1, último día de examen 2 de febrero de 2027:** 1.1 (Componentes de red), 2.1 (VLANs).

## Qué aprendes

- Poner teléfonos y PCs en los mismos puertos de acceso con una VLAN de datos y otra de voz
- Entregar direcciones a los teléfonos con la opción 150 de DHCP apuntando al servidor de llamadas
- Registrar teléfonos en el servicio de telefonía del router y hacer una llamada

## Descarga

| Archivo | Qué es |
|---|---|
| [`ip-phones-voice-vlan-start.pkt`](../../2-switching-and-network-access/18-ip-phones-voice-vlan/ip-phones-voice-vlan-start.pkt) | Dispositivos colocados, nombrados y cableados, nada más configurado: haz aquí las tareas |
| [`ip-phones-voice-vlan-solution.pkt`](../../2-switching-and-network-access/18-ip-phones-voice-vlan/ip-phones-voice-vlan-solution.pkt) | El laboratorio terminado |
| [`ip-phones-voice-vlan-broken.pkt`](../../2-switching-and-network-access/18-ip-phones-voice-vlan/ip-phones-voice-vlan-broken.pkt) | El laboratorio terminado con 2 fallas plantadas para encontrar y corregir |

**¿Quieres este laboratorio con tus propias direcciones, o una nueva versión con fallas?** [Créalo a partir de este prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IP%20phones%20on%20a%20voice%20VLAN.%20One%202811%20router%20R1%20running%20the%20IP%20phone%20service%2C%20one%203560-24PS%20switch%20SW1%2C%20two%207960%20IP%20phones%20PHONE1%20and%20PHONE2%20and%20one%20PC%20PC1.%20R1%20Fa0%2F0%20to%20SW1%20G0%2F1%2C%20an%20802.1Q%20trunk%20with%20sub-interfaces%20Fa0%2F0.10%20%28data%20VLAN%2010%2C%2010.1.10.1%2F24%29%20and%20Fa0%2F0.20%20%28voice%20VLAN%2020%2C%2010.1.20.1%2F24%29.%20PHONE1%20on%20SW1%20F0%2F1%2C%20PHONE2%20on%20SW1%20F0%2F2%2C%20PC1%20on%20SW1%20F0%2F3.%20F0%2F1%20to%20F0%2F3%20are%20access%20ports%20in%20VLAN%2010%20with%20switchport%20voice%20vlan%2020.%20R1%20is%20the%20DHCP%20server%3A%20pool%20DATA%20for%2010.1.10.0%2F24%20with%20gateway%2010.1.10.1%2C%20pool%20VOICE%20for%2010.1.20.0%2F24%20with%20gateway%2010.1.20.1%20and%20option%20150%20ip%2010.1.20.1.%20telephony-service%20with%20max-ephones%202%2C%20max-dn%202%2C%20ip%20source-address%2010.1.20.1%20port%202000%20and%20auto%20assign%201%20to%202%2C%20ephone-dn%201%20number%201001%20and%20ephone-dn%202%20number%201002.%20Both%20phones%20register%20and%20call%20each%20other%2C%20PC1%20gets%20a%2010.1.10.x%20address.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=18-ip-phones-voice-vlan-top).

Packet Tracer 9.0 o posterior. Comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-15: todas las comprobaciones de abajo pasaron ahí y cada falla plantada mostró su síntoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2811 | Router |
| SW1 | 3560-24PS | Layer 3 switch |
| PC1 | PC-PT | PC |
| PHONE1 | 7960 | IP phone |
| PHONE2 | 7960 | IP phone |

## Tareas

Abre el archivo de inicio y:

1. En SW1, crea la VLAN 10 y la VLAN 20. Haz de F0/1 a F0/3 puertos de acceso en la VLAN 10 con `switchport voice vlan 20`, y de G0/1 un troncal.
2. En R1, crea Fa0/0.10 (10.1.10.1/24) y Fa0/0.20 (10.1.20.1/24) con `encapsulation dot1Q` y activa Fa0/0.
3. En R1, crea el pool DHCP DATA para 10.1.10.0/24 y el pool VOICE para 10.1.20.0/24 con `option 150 ip 10.1.20.1`.
4. En R1, `telephony-service` con max-ephones 2, max-dn 2, `ip source-address 10.1.20.1 port 2000` y `auto assign 1 to 2`.
5. Crea `ephone-dn 1` con el número 1001 y `ephone-dn 2` con el número 1002.
6. Espera a que los dos teléfonos muestren su número y llama de uno al otro.

## Comprueba tu trabajo

1. Haz clic en PHONE1 y luego en PHONE2, pestaña GUI. Uno muestra la extensión 1001 y el otro la 1002 (el orden sigue el orden en que se registran).

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-1.png)

   ![En Packet Tracer: Comprueba tu trabajo 1](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-1b.png)

2. En un teléfono, levanta el auricular y marca la extensión del otro. El otro teléfono suena. Contesta y la llamada se conecta.

   ![En Packet Tracer: Comprueba tu trabajo 2](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-2.png)

3. En SW1: `show interfaces f0/1 switchport`. En PC1, Desktop > Command Prompt: `ipconfig`. Access Mode VLAN: 10, Voice VLAN: 20. PC1 tiene una dirección 10.1.10.x con puerta de enlace 10.1.10.1.

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-3.png)

   ![En Packet Tracer: Comprueba tu trabajo 3](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-3b.png)

## Trampas comunes del examen

- El teléfono envía la voz etiquetada en la VLAN de voz y pasa el PC que tiene detrás sin etiqueta en la VLAN de acceso.
- `switchport voice vlan` en un puerto troncal no hace nada: va en puertos de acceso.

<details>
<summary>Pistas</summary>

- Los teléfonos toman energía del puerto del 3560-24PS. Con un switch sin PoE, cada teléfono necesita su adaptador.
- La opción 150 le dice al teléfono dónde está su servidor de llamadas. Sin ella recibe dirección pero no número.
- Un teléfono puede tardar uno o dos minutos en registrarse después de un cambio.

</details>

<details>
<summary>Configuraciones completas de la solución</summary>

**R1**

```
hostname R1
!
ip dhcp excluded-address 10.1.10.1
ip dhcp excluded-address 10.1.20.1
!
ip dhcp pool DATA
 network 10.1.10.0 255.255.255.0
 default-router 10.1.10.1
!
ip dhcp pool VOICE
 network 10.1.20.0 255.255.255.0
 default-router 10.1.20.1
 option 150 ip 10.1.20.1
!
interface FastEthernet0/0
 no ip address
 no shutdown
!
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.1.10.1 255.255.255.0
!
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.1.20.1 255.255.255.0
!
telephony-service
 max-ephones 2
 max-dn 2
 ip source-address 10.1.20.1 port 2000
 auto assign 1 to 2
!
ephone-dn 1
 number 1001
!
ephone-dn 2
 number 1002
!
end
```

**SW1**

```
hostname SW1
!
no ip routing
mls qos
!
vlan 10
 name DATA
vlan 20
 name VOICE
!
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust device cisco-phone
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust device cisco-phone
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust device cisco-phone
 spanning-tree portfast
!
end
```

</details>

<details>
<summary>Las fallas del archivo con fallas</summary>

1. **Síntoma:** Ningún teléfono muestra una extensión. PHONE1 se queda en Configuring CM List, aunque `show ip dhcp binding` en R1 tiene una concesión 10.1.20.x. **Corrección:** En el pool VOICE de R1, `option 150 ip 10.1.20.1`.

   ![Síntoma 1](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/fault-1.png)

   ![Síntoma 1](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/fault-1b.png)

2. **Síntoma:** PHONE2 se queda en Configuring Vlan y no muestra extensión. **Corrección:** En SW1 F0/2, `switchport voice vlan 20`.

   ![Síntoma 2](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/fault-2.png)

</details>

¿Te sirvió este laboratorio? [Dale una estrella al repositorio](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que otros estudiantes de CCNA lo encuentren.

---

[← Anterior](../16-etherchannel-lacp-capa-2-y-capa-3/) · [Todos los laboratorios CCNA](../README.md) · [Siguiente →](../19-controlador-inalambrico-aps-ligeros-wlan-gui/)

¿Lo quieres con tus propias direcciones o dispositivos? Se creó a partir de un solo prompt: [crea tu propia versión](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IP%20phones%20on%20a%20voice%20VLAN.%20One%202811%20router%20R1%20running%20the%20IP%20phone%20service%2C%20one%203560-24PS%20switch%20SW1%2C%20two%207960%20IP%20phones%20PHONE1%20and%20PHONE2%20and%20one%20PC%20PC1.%20R1%20Fa0%2F0%20to%20SW1%20G0%2F1%2C%20an%20802.1Q%20trunk%20with%20sub-interfaces%20Fa0%2F0.10%20%28data%20VLAN%2010%2C%2010.1.10.1%2F24%29%20and%20Fa0%2F0.20%20%28voice%20VLAN%2020%2C%2010.1.20.1%2F24%29.%20PHONE1%20on%20SW1%20F0%2F1%2C%20PHONE2%20on%20SW1%20F0%2F2%2C%20PC1%20on%20SW1%20F0%2F3.%20F0%2F1%20to%20F0%2F3%20are%20access%20ports%20in%20VLAN%2010%20with%20switchport%20voice%20vlan%2020.%20R1%20is%20the%20DHCP%20server%3A%20pool%20DATA%20for%2010.1.10.0%2F24%20with%20gateway%2010.1.10.1%2C%20pool%20VOICE%20for%2010.1.20.0%2F24%20with%20gateway%2010.1.20.1%20and%20option%20150%20ip%2010.1.20.1.%20telephony-service%20with%20max-ephones%202%2C%20max-dn%202%2C%20ip%20source-address%2010.1.20.1%20port%202000%20and%20auto%20assign%201%20to%202%2C%20ephone-dn%201%20number%201001%20and%20ephone-dn%202%20number%201002.%20Both%20phones%20register%20and%20call%20each%20other%2C%20PC1%20gets%20a%2010.1.10.x%20address.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=18-ip-phones-voice-vlan-bottom).
