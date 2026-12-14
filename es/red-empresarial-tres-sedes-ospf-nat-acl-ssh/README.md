# Red empresarial de tres sedes con OSPF, NAT, ACLs y SSH: laboratorio de Cisco Packet Tracer (.pkt)

[English](../../three-site-ospf-nat-acl-ssh/) · Español · [Português](../../pt/rede-empresa-tres-filiais-ospf-nat-acl-ssh/)

Tres sedes con routers ISR 4331 en un triángulo OSPF con un plan VLSM, PAT hacia un ISP, una ACL estándar y una extendida, y administración solo por SSH con syslog y NTP.

**Descarga:** [`three-site-ospf-nat-acl-ssh.pkt`](../../three-site-ospf-nat-acl-ssh/three-site-ospf-nat-acl-ssh.pkt) (14 dispositivos, 14 enlaces). Packet Tracer 9.0 o posterior.

**Verificado:** Abierto y comprobado en Cisco Packet Tracer 9.0.1 el 2026-12-14: todas las comprobaciones de abajo pasaron ahí.

**CCNA 200-301:** cubre los temas 1.6 (Direccionamiento IPv4 y subnetting), 3.4 (OSPFv2 de área única), 4.1 (NAT), 4.2 (NTP), 4.8 (Acceso remoto por SSH), 5.6 (Listas de control de acceso (ACL)).

## Qué hay en el archivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP | ISR4331 | Router |
| HQ | ISR4331 | Router |
| BR1 | ISR4331 | Router |
| BR2 | ISR4331 | Router |
| SW-HQ | 2960-24TT | Switch |
| SW-BR1 | 2960-24TT | Switch |
| SW-BR2 | 2960-24TT | Switch |
| SRV-HQ | Server-PT | Servidor |
| PC-HQ1 | PC-PT | PC |
| PC-HQ2 | PC-PT | PC |
| PC-BR1A | PC-PT | PC |
| PC-BR1B | PC-PT | PC |
| PC-BR2A | PC-PT | PC |
| PC-BR2B | PC-PT | PC |

Todos los dispositivos están configurados: abre la pestaña CLI, o Config en PCs y servidores, para ver los comandos.

## Tareas

Practica en un archivo nuevo de Packet Tracer con dispositivos sin configurar, o busca cada paso en este archivo:

1. Divide 172.16.0.0/16 en un plan VLSM para las tres LANs y los tres enlaces entre routers.
2. Configura OSPF área 0 en HQ, BR1 y BR2 y comprueba que cada LAN llega a todas las demás.
3. Conecta HQ al ISP en 203.0.113.0/30 y agrega PAT en HQ para las tres LANs.
4. Agrega la ACL estándar que deja llegar a las líneas VTY solo a la LAN de HQ, y la ACL extendida en BR2 que bloquea telnet desde la LAN de BR1.
5. En cada router: solo SSH versión 2 con el usuario local admin, el enable secret, un banner de inicio de sesión, y syslog y NTP hacia 172.16.0.10.

## Comprueba tu trabajo

1. Desde un PC de BR1, haz ping a un PC de HQ y a uno de BR2.
2. Desde un PC de HQ: `ssh -l admin 172.16.x.1` hacia HQ inicia sesión con el secret del enunciado.
3. En HQ: `show ip nat translations` después de un ping al ISP.

Guía paso a paso (en inglés): [Three-site enterprise network with OSPF, NAT, ACLs and SSH en el blog de NetPilot](https://netpilot.io/blog/configure-ssh-packet-tracer).

## El prompt que lo creó

[NetPilot](https://netpilot.io) creó este archivo a partir de este prompt en inglés, palabra por palabra. Puedes escribir el tuyo en español:

> Make a Cisco Packet Tracer file of a three-site enterprise network. Routers HQ, BR1 and BR2 (ISR 4331) in a triangle running OSPF area 0, each with a LAN switch and two PCs. Use a VLSM plan from 172.16.0.0/16. HQ connects to an ISP router (203.0.113.0/30) with PAT on HQ for all three LANs. Add a standard ACL that only lets the HQ LAN reach the VTY lines, and an extended ACL on BR2 that blocks BR1's LAN from telnet to BR2's LAN. On every router: SSH version 2 only with local user admin / secret NetPilot123, enable secret Cisco123, domain lab.local, RSA keys generated, a login banner, syslog and NTP to a server at HQ (172.16.0.10). Do not ask me questions.

## Crea tu propia versión

Cambia el prompt (otras direcciones, más dispositivos, otro modelo, un archivo para Packet Tracer 8.2) y recibe un `.pkt` nuevo:

- **App de NetPilot:** [abre este prompt en NetPilot](https://app.netpilot.io/?prompt=Make%20a%20Cisco%20Packet%20Tracer%20file%20of%20a%20three-site%20enterprise%20network.%20Routers%20HQ%2C%20BR1%20and%20BR2%20%28ISR%204331%29%20in%20a%20triangle%20running%20OSPF%20area%200%2C%20each%20with%20a%20LAN%20switch%20and%20two%20PCs.%20Use%20a%20VLSM%20plan%20from%20172.16.0.0%2F16.%20HQ%20connects%20to%20an%20ISP%20router%20%28203.0.113.0%2F30%29%20with%20PAT%20on%20HQ%20for%20all%20three%20LANs.%20Add%20a%20standard%20ACL%20that%20only%20lets%20the%20HQ%20LAN%20reach%20the%20VTY%20lines%2C%20and%20an%20extended%20ACL%20on%20BR2%20that%20blocks%20BR1%27s%20LAN%20from%20telnet%20to%20BR2%27s%20LAN.%20On%20every%20router%3A%20SSH%20version%202%20only%20with%20local%20user%20admin%20%2F%20secret%20NetPilot123%2C%20enable%20secret%20Cisco123%2C%20domain%20lab.local%2C%20RSA%20keys%20generated%2C%20a%20login%20banner%2C%20syslog%20and%20NTP%20to%20a%20server%20at%20HQ%20%28172.16.0.10%29.%20Do%20not%20ask%20me%20questions.), edítalo y descarga el archivo desde la tarjeta de exportación.
- **ChatGPT:** agrega [el plugin de NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) y pega el prompt.
- **Claude:** agrega [el conector de NetPilot](https://claude.ai/directory/netpilot) y pega el prompt.

[Todos los laboratorios de Packet Tracer](../README.md)
