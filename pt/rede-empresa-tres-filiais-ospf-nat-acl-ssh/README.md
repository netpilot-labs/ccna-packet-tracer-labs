# Rede de empresa com três sites, OSPF, NAT, ACLs e SSH: laboratório do Cisco Packet Tracer (.pkt)

[English](../../three-site-ospf-nat-acl-ssh/) · [Español](../../es/red-empresarial-tres-sedes-ospf-nat-acl-ssh/) · Português

Três sites com ISR 4331 num triângulo OSPF, um plano VLSM, PAT para um provedor, uma ACL padrão e uma estendida, e gerência só por SSH com syslog e NTP.

**Download:** [`three-site-ospf-nat-acl-ssh.pkt`](../../three-site-ospf-nat-acl-ssh/three-site-ospf-nat-acl-ssh.pkt) (14 dispositivos, 14 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 1.6 (Endereçamento IPv4 e sub-redes), 3.4 (OSPFv2 de área única), 4.1 (NAT), 4.2 (NTP), 4.8 (Acesso remoto por SSH), 5.6 (Listas de controle de acesso).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP | ISR4331 | Roteador |
| HQ | ISR4331 | Roteador |
| BR1 | ISR4331 | Roteador |
| BR2 | ISR4331 | Roteador |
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

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Divida 172.16.0.0/16 num plano VLSM para as três LANs e os três links entre roteadores.
2. Rode OSPF área 0 no HQ, no BR1 e no BR2 e confira que cada LAN alcança todas as outras.
3. Ligue o HQ ao ISP em 203.0.113.0/30 e configure PAT no HQ para as três LANs.
4. Crie a ACL padrão que deixa só a LAN do HQ chegar às linhas VTY, e a ACL estendida no BR2 que bloqueia telnet vindo da LAN do BR1.
5. Em todos os roteadores: só SSH versão 2, com o usuário local admin, o enable secret, um banner de login, e syslog e NTP para 172.16.0.10.

## Confira seu trabalho

1. De um PC no BR1, pingue um PC no HQ e um no BR2.
2. De um PC no HQ: `ssh -l admin 172.16.x.1` até o HQ entra com o secret do prompt.
3. No HQ: `show ip nat translations` depois de um ping até o ISP.

Passo a passo (em inglês): [Three-site enterprise network with OSPF, NAT, ACLs and SSH no blog do NetPilot](https://netpilot.io/blog/configure-ssh-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Make a Cisco Packet Tracer file of a three-site enterprise network. Routers HQ, BR1 and BR2 (ISR 4331) in a triangle running OSPF area 0, each with a LAN switch and two PCs. Use a VLSM plan from 172.16.0.0/16. HQ connects to an ISP router (203.0.113.0/30) with PAT on HQ for all three LANs. Add a standard ACL that only lets the HQ LAN reach the VTY lines, and an extended ACL on BR2 that blocks BR1's LAN from telnet to BR2's LAN. On every router: SSH version 2 only with local user admin / secret NetPilot123, enable secret Cisco123, domain lab.local, RSA keys generated, a login banner, syslog and NTP to a server at HQ (172.16.0.10). Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Make%20a%20Cisco%20Packet%20Tracer%20file%20of%20a%20three-site%20enterprise%20network.%20Routers%20HQ%2C%20BR1%20and%20BR2%20%28ISR%204331%29%20in%20a%20triangle%20running%20OSPF%20area%200%2C%20each%20with%20a%20LAN%20switch%20and%20two%20PCs.%20Use%20a%20VLSM%20plan%20from%20172.16.0.0%2F16.%20HQ%20connects%20to%20an%20ISP%20router%20%28203.0.113.0%2F30%29%20with%20PAT%20on%20HQ%20for%20all%20three%20LANs.%20Add%20a%20standard%20ACL%20that%20only%20lets%20the%20HQ%20LAN%20reach%20the%20VTY%20lines%2C%20and%20an%20extended%20ACL%20on%20BR2%20that%20blocks%20BR1%27s%20LAN%20from%20telnet%20to%20BR2%27s%20LAN.%20On%20every%20router%3A%20SSH%20version%202%20only%20with%20local%20user%20admin%20%2F%20secret%20NetPilot123%2C%20enable%20secret%20Cisco123%2C%20domain%20lab.local%2C%20RSA%20keys%20generated%2C%20a%20login%20banner%2C%20syslog%20and%20NTP%20to%20a%20server%20at%20HQ%20%28172.16.0.10%29.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
