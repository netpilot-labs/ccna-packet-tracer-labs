# Telefones IP e VLAN de voz com modelos exatos: 2811, 3650, 3560, hub e AP: laboratório do Cisco Packet Tracer (.pkt)

[English](../../ip-phones-voice-vlan-cme-exact-models/) · [Español](../../es/telefonia-ip-vlan-de-voz-cme/) · Português

Um laboratório montado com uma lista exata de equipamentos e portas: um 2811 com o serviço de telefonia, um núcleo 3650-24PS, um switch de andar 3560-24PS, um hub, um access point e dois telefones IP 7960, com uma nota por sub-rede na área de trabalho.

**Download:** [`ip-phones-voice-vlan-cme-exact-models.pkt`](../../ip-phones-voice-vlan-cme-exact-models/ip-phones-voice-vlan-cme-exact-models.pkt) (10 dispositivos, 8 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 1.1 (Componentes de rede), 2.1 (VLANs), 2.2 (Troncos e 802.1Q).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| EDGE | 2811 | Roteador |
| CORE | 3650-24PS | Switch camada 3 |
| FLOOR1 | 3560-24PS | Switch camada 3 |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Ponto de acesso |
| LAP1 | Laptop-PT | Notebook |
| HUB1 | Hub-PT | Hub |
| PHONE1 | 7960 | Telefone IP |
| PHONE2 | 7960 | Telefone IP |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Coloque cada equipamento com o modelo e o nome exatos do prompt e cabeie cada porta como na lista.
2. Crie a VLAN de dados 10 e a VLAN de voz 20 e faça o roteamento das duas no CORE.
3. No FLOOR1, configure as portas dos telefones com a VLAN de dados e `switchport voice vlan 20`.
4. No EDGE, configure o serviço de telefonia com os ramais 1001 e 1002.
5. Ligue de um telefone para o outro e pingue o PC2 e o LAP1 a partir do PC1.

## Confira seu trabalho

1. Cada equipamento tem o nome e o modelo do prompt e está na porta indicada.
2. PHONE1 e PHONE2 mostram cada um um dos ramais 1001 e 1002 (qual telefone fica com qual depende da ordem de registro). Disque o ramal do outro telefone: ele toca.
3. O PC1 pinga o PC2 e o LAP1.

Passo a passo (em inglês): [IP phones and a voice VLAN on exact models: 2811, 3650, 3560, hub and AP no blog do NetPilot](https://netpilot.io/blog/configure-voip-cisco-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer file with exactly these devices and models: router EDGE (2811) running the IP phone service, switch CORE (3650-24PS), switch FLOOR1 (3560-24PS), a hub HUB1, an AccessPoint-PT AP1, two IP phones (7960) PHONE1 and PHONE2, PC1 and PC2 and a Laptop LAP1 on AP1. EDGE Fa0/0 to CORE G1/0/1. CORE G1/0/2 to FLOOR1 G0/1. FLOOR1 Fa0/1 to HUB1. PC1 on HUB1, PC2 on FLOOR1 Fa0/2, phones on FLOOR1 Fa0/3 and Fa0/4, AP1 on CORE G1/0/3. Data VLAN 10 (10.1.10.0/24) and voice VLAN 20 (10.1.20.0/24), CORE routes both, phones get extensions 1001 and 1002. Put a note on the canvas next to each network with its subnet. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20file%20with%20exactly%20these%20devices%20and%20models%3A%20router%20EDGE%20%282811%29%20running%20the%20IP%20phone%20service%2C%20switch%20CORE%20%283650-24PS%29%2C%20switch%20FLOOR1%20%283560-24PS%29%2C%20a%20hub%20HUB1%2C%20an%20AccessPoint-PT%20AP1%2C%20two%20IP%20phones%20%287960%29%20PHONE1%20and%20PHONE2%2C%20PC1%20and%20PC2%20and%20a%20Laptop%20LAP1%20on%20AP1.%20EDGE%20Fa0%2F0%20to%20CORE%20G1%2F0%2F1.%20CORE%20G1%2F0%2F2%20to%20FLOOR1%20G0%2F1.%20FLOOR1%20Fa0%2F1%20to%20HUB1.%20PC1%20on%20HUB1%2C%20PC2%20on%20FLOOR1%20Fa0%2F2%2C%20phones%20on%20FLOOR1%20Fa0%2F3%20and%20Fa0%2F4%2C%20AP1%20on%20CORE%20G1%2F0%2F3.%20Data%20VLAN%2010%20%2810.1.10.0%2F24%29%20and%20voice%20VLAN%2020%20%2810.1.20.0%2F24%29%2C%20CORE%20routes%20both%2C%20phones%20get%20extensions%201001%20and%201002.%20Put%20a%20note%20on%20the%20canvas%20next%20to%20each%20network%20with%20its%20subnet.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
