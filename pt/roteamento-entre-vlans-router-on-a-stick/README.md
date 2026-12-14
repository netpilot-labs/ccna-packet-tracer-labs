# Roteamento entre VLANs com router-on-a-stick: laboratório do Cisco Packet Tracer (.pkt)

[English](../../router-on-a-stick-inter-vlan-routing/) · [Español](../../es/enrutamiento-inter-vlan-router-on-a-stick/) · Português

Um roteador 2911 faz o roteamento entre três VLANs de um switch 2960 por um único tronco 802.1Q, com dois PCs em cada VLAN.

**Download:** [`router-on-a-stick-inter-vlan-routing.pkt`](../../router-on-a-stick-inter-vlan-routing/router-on-a-stick-inter-vlan-routing.pkt) (8 dispositivos, 7 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 1.6 (Endereçamento IPv4 e sub-redes), 2.1 (VLANs), 2.2 (Troncos e 802.1Q).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Roteador |
| SW1 | 2960-24TT | Switch |
| PC-S1 | PC-PT | PC |
| PC-S2 | PC-PT | PC |
| PC-H1 | PC-PT | PC |
| PC-H2 | PC-PT | PC |
| PC-I1 | PC-PT | PC |
| PC-I2 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. No SW1, crie a VLAN 10 Sales, a VLAN 20 HR e a VLAN 30 IT, e coloque duas portas de PC em cada uma.
2. Configure a G0/1 do SW1 como tronco 802.1Q.
3. No R1, ative a G0/0 e crie as subinterfaces G0/0.10, G0/0.20 e G0/0.30 com `encapsulation dot1Q` e o gateway .1 de cada VLAN.
4. Dê a cada PC o seu endereço estático (.10 ou .11) e o gateway padrão da sua VLAN.
5. Pingue de cada VLAN para as outras duas.

## Confira seu trabalho

1. No PC-S1, em Desktop > Command Prompt: `ping 192.168.20.10` e `ping 192.168.30.11`. O primeiro ping pode dar timeout enquanto o ARP resolve.
2. No R1: `show ip interface brief` mostra G0/0.10, G0/0.20 e G0/0.30 em up.

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build me a Cisco Packet Tracer file for router-on-a-stick inter-VLAN routing. One 2911 router R1, one 2960 switch SW1, and six PCs: two in each of VLAN 10 (Sales, 192.168.10.0/24), VLAN 20 (HR, 192.168.20.0/24) and VLAN 30 (IT, 192.168.30.0/24). R1 G0/0 is an 802.1Q trunk to SW1 G0/1 with sub-interfaces G0/0.10, G0/0.20, G0/0.30 using .1 as each gateway. PCs use static addresses .10 and .11. Every PC must ping every other PC. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20router-on-a-stick%20inter-VLAN%20routing.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20and%20six%20PCs%3A%20two%20in%20each%20of%20VLAN%2010%20%28Sales%2C%20192.168.10.0%2F24%29%2C%20VLAN%2020%20%28HR%2C%20192.168.20.0%2F24%29%20and%20VLAN%2030%20%28IT%2C%20192.168.30.0%2F24%29.%20R1%20G0%2F0%20is%20an%20802.1Q%20trunk%20to%20SW1%20G0%2F1%20with%20sub-interfaces%20G0%2F0.10%2C%20G0%2F0.20%2C%20G0%2F0.30%20using%20.1%20as%20each%20gateway.%20PCs%20use%20static%20addresses%20.10%20and%20.11.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
