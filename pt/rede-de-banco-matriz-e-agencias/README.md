# Rede de banco: matriz e três agências: laboratório do Cisco Packet Tracer (.pkt)

[English](../../bank-network-head-office-branches/) · [Español](../../es/red-bancaria-oficina-central-y-sucursales/) · Português

Uma matriz com dois roteadores de borda para dois provedores, núcleo com HSRP, VLANs de departamento e de voz, um server farm e Wi-Fi para funcionários, mais três agências, tudo em OSPF área 0.

**Download:** [`bank-network-head-office-branches.pkt`](../../bank-network-head-office-branches/bank-network-head-office-branches.pkt) (30 dispositivos, 29 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 1.2 (Arquiteturas de topologia de rede), 2.1 (VLANs), 3.4 (OSPFv2 de área única), 3.5 (Redundância de primeiro salto), 4.3 (DHCP e DNS).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP1 | 2911 | Roteador |
| ISP2 | 2911 | Roteador |
| Edge1 | ISR4331 | Roteador |
| Edge2 | ISR4331 | Roteador |
| Branch1 | 2911 | Roteador |
| Branch2 | 2911 | Roteador |
| Branch3 | 2911 | Roteador |
| HQ-Acc | 3560-24PS | Switch camada 3 |
| B1-SW | 3560-24PS | Switch camada 3 |
| B2-SW | 3560-24PS | Switch camada 3 |
| B3-SW | 3560-24PS | Switch camada 3 |
| Core1 | 3650-24PS | Switch camada 3 |
| Core2 | 3650-24PS | Switch camada 3 |
| DHCP-SRV | Server-PT | Servidor |
| DNS-SRV | Server-PT | Servidor |
| WEB-SRV | Server-PT | Servidor |
| HQ-Teller-PC | PC-PT | PC |
| HQ-Loan-PC | PC-PT | PC |
| B1-PC1 | PC-PT | PC |
| B1-PC2 | PC-PT | PC |
| B2-PC1 | PC-PT | PC |
| B2-PC2 | PC-PT | PC |
| B3-PC1 | PC-PT | PC |
| B3-PC2 | PC-PT | PC |
| HQ-AP | AccessPoint-PT | Ponto de acesso |
| HQ-Laptop | Laptop-PT | Notebook |
| HQ-Phone | 7960 | Telefone IP |
| B1-Phone | 7960 | Telefone IP |
| B2-Phone | 7960 | Telefone IP |
| B3-Phone | 7960 | Telefone IP |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Na matriz, crie VLANs para Management, Tellers, Loans, Servers e Voice, e configure HSRP para cada uma nos dois switches de núcleo.
2. Ligue os dois roteadores de borda aos dois provedores.
3. Coloque os servidores DHCP, DNS e web no server farm, o access point na rede dos funcionários e os telefones IP na VLAN de voz.
4. Em cada agência, configure o roteador, o switch, dois PCs e um telefone IP.
5. Rode OSPF área 0 entre todos os sites e abra o servidor web da matriz pelo nome a partir de cada agência.

## Confira seu trabalho

1. De um PC em cada agência, Desktop > Web Browser abre o servidor web da matriz pelo nome.
2. Num switch de núcleo da matriz: `show standby brief`.

Passo a passo (em inglês): [Bank network: head office and three branches no blog do NetPilot](https://netpilot.io/blog/how-to-design-office-network-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer bank network: a head office and three branches. Head office: two ISR 4331 edge routers to two ISPs, two 3650 core switches with HSRP, VLANs for Management, Tellers, Loans, Servers and Voice, a server farm with DHCP, DNS and a web server, a wireless access point for staff and IP phones on the voice VLAN. Each branch: one 2911 router, one 2960 switch, two PCs and an IP phone. OSPF area 0 between all sites. A PC in every branch must reach the head office web server by name. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20bank%20network%3A%20a%20head%20office%20and%20three%20branches.%20Head%20office%3A%20two%20ISR%204331%20edge%20routers%20to%20two%20ISPs%2C%20two%203650%20core%20switches%20with%20HSRP%2C%20VLANs%20for%20Management%2C%20Tellers%2C%20Loans%2C%20Servers%20and%20Voice%2C%20a%20server%20farm%20with%20DHCP%2C%20DNS%20and%20a%20web%20server%2C%20a%20wireless%20access%20point%20for%20staff%20and%20IP%20phones%20on%20the%20voice%20VLAN.%20Each%20branch%3A%20one%202911%20router%2C%20one%202960%20switch%2C%20two%20PCs%20and%20an%20IP%20phone.%20OSPF%20area%200%20between%20all%20sites.%20A%20PC%20in%20every%20branch%20must%20reach%20the%20head%20office%20web%20server%20by%20name.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
