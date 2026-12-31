# WAN serial com PPP CHAP, HDLC, OSPF, EIGRP, RIPv2 e eBGP: laboratório do Cisco Packet Tracer (.pkt)

[English](../../serial-wan-ppp-chap-bgp-multi-protocol/) · [Español](../../es/wan-serial-ppp-chap-ospf-eigrp-rip-bgp/) · Português

Quatro roteadores 2911 numa corrente de links seriais (PPP com CHAP, HDLC, PPP) rodam OSPF, EIGRP e RIPv2 com redistribuição, e eBGP com um provedor.

**Download:** [`serial-wan-ppp-chap-bgp-multi-protocol.pkt`](../../serial-wan-ppp-chap-bgp-multi-protocol/serial-wan-ppp-chap-bgp-multi-protocol.pkt) (9 dispositivos, 8 links). Packet Tracer 9.0 ou mais recente.

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20WAN%20lab%20with%20four%202911%20routers%20R1%20to%20R4%20joined%20in%20a%20chain%20by%20serial%20links%20%28add%20the%20HWIC-2T%20modules%29.%20R1-R2%20serial%20uses%20PPP%20with%20CHAP%2C%20R2-R3%20uses%20HDLC%2C%20R3-R4%20uses%20PPP.%20R1%20and%20R2%20run%20OSPF%20with%20R1%20in%20area%201%20and%20R2%20the%20ABR%20to%20area%200%2C%20R3%20runs%20EIGRP%20100%20with%20R2%2C%20and%20R4%20runs%20RIPv2%20with%20R3.%20Redistribute%20so%20every%20LAN%20reaches%20every%20LAN.%20R4%20also%20has%20eBGP%20AS%2065002%20to%20an%20ISP%20router%20in%20AS%2065001%20advertising%20a%20loopback%208.8.8.8%2F32.%20Each%20router%20has%20one%20LAN%20with%20one%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=serial-wan-ppp-chap-bgp-multi-protocol-top).

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301 v2.0:** 3.1 (Tabela de roteamento).

**CCNA 200-301 v1.1:** 1.2 (Arquiteturas de topologia), 3.1 (Tabela de roteamento), 3.2 (Decisões de encaminhamento), 3.4 (OSPFv2 de área única).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Roteador |
| R2 | 2911 | Roteador |
| R3 | 2911 | Roteador |
| R4 | 2911 | Roteador |
| ISP | 2911 | Roteador |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Adicione módulos HWIC-2T e ligue do R1 ao R4 em corrente com links seriais.
2. Configure PPP com CHAP no R1-R2, HDLC no R2-R3 e PPP no R3-R4.
3. Rode OSPF no R1 (área 1) e no R2 (o ABR para a área 0), EIGRP 100 entre R2 e R3, e RIPv2 entre R3 e R4.
4. Redistribua entre os protocolos até cada LAN alcançar todas as outras.
5. No R4, suba o eBGP AS 65002 com o ISP no AS 65001, que anuncia 8.8.8.8/32.
6. Leia o `show ip route` no R1 e diga a origem de cada rota.

## Confira seu trabalho

1. No R1: `show interfaces serial0/0/0` mostra encapsulamento PPP, up e up.
2. Do PC1, pingue o PC4 e o `8.8.8.8`.
3. No R4: `show ip bgp summary` mostra o vizinho do ISP estabelecido.

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer WAN lab with four 2911 routers R1 to R4 joined in a chain by serial links (add the HWIC-2T modules). R1-R2 serial uses PPP with CHAP, R2-R3 uses HDLC, R3-R4 uses PPP. R1 and R2 run OSPF with R1 in area 1 and R2 the ABR to area 0, R3 runs EIGRP 100 with R2, and R4 runs RIPv2 with R3. Redistribute so every LAN reaches every LAN. R4 also has eBGP AS 65002 to an ISP router in AS 65001 advertising a loopback 8.8.8.8/32. Each router has one LAN with one PC. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20WAN%20lab%20with%20four%202911%20routers%20R1%20to%20R4%20joined%20in%20a%20chain%20by%20serial%20links%20%28add%20the%20HWIC-2T%20modules%29.%20R1-R2%20serial%20uses%20PPP%20with%20CHAP%2C%20R2-R3%20uses%20HDLC%2C%20R3-R4%20uses%20PPP.%20R1%20and%20R2%20run%20OSPF%20with%20R1%20in%20area%201%20and%20R2%20the%20ABR%20to%20area%200%2C%20R3%20runs%20EIGRP%20100%20with%20R2%2C%20and%20R4%20runs%20RIPv2%20with%20R3.%20Redistribute%20so%20every%20LAN%20reaches%20every%20LAN.%20R4%20also%20has%20eBGP%20AS%2065002%20to%20an%20ISP%20router%20in%20AS%2065001%20advertising%20a%20loopback%208.8.8.8%2F32.%20Each%20router%20has%20one%20LAN%20with%20one%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=serial-wan-ppp-chap-bgp-multi-protocol-bottom), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

[Todos os laboratórios do Packet Tracer](../README.md)
