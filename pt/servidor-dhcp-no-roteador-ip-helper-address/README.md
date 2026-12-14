# DHCP no roteador para VLANs e uma LAN remota com ip helper-address: laboratório do Cisco Packet Tracer (.pkt)

[English](../../dhcp-server-router-packet-tracer/) · [Español](../../es/servidor-dhcp-en-router-ip-helper-address/) · Português

Um roteador 1941 serve DHCP para duas VLANs por router-on-a-stick e para a LAN de um segundo roteador por um relay DHCP.

**Download:** [`dhcp-server-router-packet-tracer.pkt`](../../dhcp-server-router-packet-tracer/dhcp-server-router-packet-tracer.pkt) (10 dispositivos, 9 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 2.1 (VLANs), 4.3 (DHCP e DNS), 4.6 (Cliente DHCP e relay).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Roteador |
| R2 | 2911 | Roteador |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| PC5 | PC-PT | PC |
| PC6 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Configure router-on-a-stick no R1 para a VLAN 10 e a VLAN 20, com gateway .1.
2. No R1, exclua os dez primeiros endereços de cada rede e crie um pool DHCP por rede com DNS 8.8.8.8.
3. Crie um pool para a LAN do R2, 192.168.30.0/24, e configure `ip helper-address` na interface de LAN do R2.
4. Configure todos os PCs em DHCP e confira de qual pool veio cada endereço.

## Confira seu trabalho

1. Em cada PC, Desktop > IP Configuration > DHCP recebe um endereço do seu próprio pool.
2. No R1: `show ip dhcp binding` lista todos os PCs.

Passo a passo (em inglês): [DHCP on a router for VLANs and a remote LAN with ip helper-address no blog do NetPilot](https://netpilot.io/blog/configure-dhcp-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer DHCP lab: a 1941 router R1 is the DHCP server for two VLANs on a 2960 switch through router-on-a-stick, VLAN 10 192.168.10.0/24 and VLAN 20 192.168.20.0/24, gateway .1, the first ten addresses excluded, DNS 8.8.8.8. A second router R2 has a LAN 192.168.30.0/24 whose PCs get addresses from R1 through ip helper-address. Two PCs per network, all on DHCP. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20DHCP%20lab%3A%20a%201941%20router%20R1%20is%20the%20DHCP%20server%20for%20two%20VLANs%20on%20a%202960%20switch%20through%20router-on-a-stick%2C%20VLAN%2010%20192.168.10.0%2F24%20and%20VLAN%2020%20192.168.20.0%2F24%2C%20gateway%20.1%2C%20the%20first%20ten%20addresses%20excluded%2C%20DNS%208.8.8.8.%20A%20second%20router%20R2%20has%20a%20LAN%20192.168.30.0%2F24%20whose%20PCs%20get%20addresses%20from%20R1%20through%20ip%20helper-address.%20Two%20PCs%20per%20network%2C%20all%20on%20DHCP.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
