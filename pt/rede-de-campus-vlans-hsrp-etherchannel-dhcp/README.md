# Rede de campus com VLANs, HSRP, EtherChannel e DHCP: laboratório do Cisco Packet Tracer (.pkt)

[English](../../campus-vlans-hsrp-etherchannel-dhcp/) · [Español](../../es/red-de-campus-vlan-hsrp-etherchannel-dhcp/) · Português

Dois switches de núcleo 3650 dividem o gateway de cada VLAN com HSRP e chegam a quatro switches de acesso por EtherChannel LACP, com DHCP para todas as VLANs e um servidor DNS e web.

**Download:** [`campus-vlans-hsrp-etherchannel-dhcp.pkt`](../../campus-vlans-hsrp-etherchannel-dhcp/campus-vlans-hsrp-etherchannel-dhcp.pkt) (11 dispositivos, 23 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 2.1 (VLANs), 2.2 (Troncos e 802.1Q), 2.4 (EtherChannel (LACP)), 3.5 (Redundância de primeiro salto), 4.3 (DHCP e DNS).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| CORE1 | 3650-24PS | Switch camada 3 |
| CORE2 | 3650-24PS | Switch camada 3 |
| ACC1 | 2960-24TT | Switch |
| ACC2 | 2960-24TT | Switch |
| ACC3 | 2960-24TT | Switch |
| ACC4 | 2960-24TT | Switch |
| SRV1 | Server-PT | Servidor |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Crie as VLANs 10 ADMIN, 20 STAFF, 30 STUDENTS, 40 VOICE e 50 SERVERS em todos os switches.
2. Ligue cada switch de núcleo a cada switch de acesso com um tronco EtherChannel LACP, e os dois núcleos entre si com um EtherChannel LACP de dois links.
3. Dê aos dois núcleos um endereço em cada VLAN e um grupo HSRP com o gateway virtual .1, com o CORE1 ativo.
4. Faça do CORE1 o servidor DHCP das VLANs 10 a 40.
5. Coloque o servidor na VLAN 50 em 10.10.50.10, com DNS e a página web de www.campus.lab.
6. Configure todos os PCs em DHCP e abra www.campus.lab a partir de um deles.

## Confira seu trabalho

1. Um PC em qualquer switch de acesso: Desktop > IP Configuration > DHCP recebe um endereço 10.10.x.x.
2. Em Desktop > Web Browser: `www.campus.lab` abre.
3. No CORE1: `show standby brief` e `show etherchannel summary`.

Passo a passo (em inglês): [Campus network with VLANs, HSRP, EtherChannel and DHCP no blog do NetPilot](https://netpilot.io/blog/how-to-design-campus-university-network-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer campus lab: two 3650 core switches CORE1 and CORE2 with HSRP for every VLAN (CORE1 active), each core joined to four 2960 access switches ACC1 to ACC4 with LACP EtherChannel, and a two-link LACP EtherChannel between the cores. Five named VLANs: 10 ADMIN, 20 STAFF, 30 STUDENTS, 40 VOICE, 50 SERVERS, subnets 10.10.<vlan>.0/24, HSRP virtual gateway .1. CORE1 is the DHCP server for VLANs 10 to 40. A server in VLAN 50 (10.10.50.10) runs DNS and a web page for www.campus.lab. One PC per access switch on DHCP. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20campus%20lab%3A%20two%203650%20core%20switches%20CORE1%20and%20CORE2%20with%20HSRP%20for%20every%20VLAN%20%28CORE1%20active%29%2C%20each%20core%20joined%20to%20four%202960%20access%20switches%20ACC1%20to%20ACC4%20with%20LACP%20EtherChannel%2C%20and%20a%20two-link%20LACP%20EtherChannel%20between%20the%20cores.%20Five%20named%20VLANs%3A%2010%20ADMIN%2C%2020%20STAFF%2C%2030%20STUDENTS%2C%2040%20VOICE%2C%2050%20SERVERS%2C%20subnets%2010.10.%3Cvlan%3E.0%2F24%2C%20HSRP%20virtual%20gateway%20.1.%20CORE1%20is%20the%20DHCP%20server%20for%20VLANs%2010%20to%2040.%20A%20server%20in%20VLAN%2050%20%2810.10.50.10%29%20runs%20DNS%20and%20a%20web%20page%20for%20www.campus.lab.%20One%20PC%20per%20access%20switch%20on%20DHCP.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
