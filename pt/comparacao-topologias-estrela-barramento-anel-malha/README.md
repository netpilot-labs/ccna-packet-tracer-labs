# Topologias em estrela, barramento, anel e malha comparadas: laboratório do Cisco Packet Tracer (.pkt)

[English](../../star-bus-ring-mesh-topology-comparison/) · [Español](../../es/comparacion-topologias-estrella-bus-anillo-malla/) · Português

Quatro redes separadas em um só arquivo, com quatro PCs em cada uma e um rótulo acima de cada rede. A estrela é um switch. O barramento é uma linha de quatro hubs, porque o Packet Tracer não tem um dispositivo de barramento e um hub compartilha um único meio, como um barramento. O anel são quatro switches em loop, e a malha são quatro switches com um cabo entre cada par. Nenhum roteador une as redes, então você testa cada uma separadamente. A malha fica na borda direita: role para a direita ou diminua o zoom para ver tudo.

**Download:** [`star-bus-ring-mesh-topology-comparison.pkt`](../../star-bus-ring-mesh-topology-comparison/star-bus-ring-mesh-topology-comparison.pkt) (29 dispositivos, 29 links). Packet Tracer 9.0 ou mais recente.

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=For%20my%20project%20I%20need%20one%20Packet%20Tracer%20file%20that%20compares%20a%20star%2C%20a%20bus%2C%20a%20ring%20and%20a%20mesh%20network%20side%20by%20side%2C%20four%20PCs%20in%20each%2C%20with%20a%20label%20above%20each%20one%2C%20so%20I%20can%20ping%20inside%20each%20network%20and%20show%20what%20happens%20when%20a%20cable%20is%20cut%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=star-bus-ring-mesh-topology-comparison-top).

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-27: todos os testes abaixo passaram lá.

**CCNA 200-301 v2.0:** 2.4 (Conectividade de camada 2 e 3 com show, ping e traceroute).

**CCNA 200-301 v1.1:** 1.13 (Conceitos de switching).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW-Star | 2960-24TT | Switch |
| Ring-SW1 | 2960-24TT | Switch |
| Ring-SW2 | 2960-24TT | Switch |
| Ring-SW3 | 2960-24TT | Switch |
| Ring-SW4 | 2960-24TT | Switch |
| Mesh-SW1 | 2960-24TT | Switch |
| Mesh-SW2 | 2960-24TT | Switch |
| Mesh-SW3 | 2960-24TT | Switch |
| Mesh-SW4 | 2960-24TT | Switch |
| Star-PC1 | PC-PT | PC |
| Star-PC2 | PC-PT | PC |
| Star-PC3 | PC-PT | PC |
| Star-PC4 | PC-PT | PC |
| Bus-PC1 | PC-PT | PC |
| Bus-PC2 | PC-PT | PC |
| Bus-PC3 | PC-PT | PC |
| Bus-PC4 | PC-PT | PC |
| Ring-PC1 | PC-PT | PC |
| Ring-PC2 | PC-PT | PC |
| Ring-PC3 | PC-PT | PC |
| Ring-PC4 | PC-PT | PC |
| Mesh-PC1 | PC-PT | PC |
| Mesh-PC2 | PC-PT | PC |
| Mesh-PC3 | PC-PT | PC |
| Mesh-PC4 | PC-PT | PC |
| Bus-H1 | Hub-PT | Hub |
| Bus-H2 | Hub-PT | Hub |
| Bus-H3 | Hub-PT | Hub |
| Bus-H4 | Hub-PT | Hub |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Monte a estrela: SW-Star com Star-PC1 a Star-PC4 em F0/1 a F0/4. Os PCs vão de 192.168.1.1 a 192.168.1.4, máscara 255.255.255.0.
2. Monte o barramento: os hubs Bus-H1 a Bus-H4 ligados em linha, um PC em cada um, de 192.168.2.1 a 192.168.2.4.
3. Monte o anel: Ring-SW1 a Ring-SW4 ligados em loop, um PC em cada um, de 192.168.3.1 a 192.168.3.4.
4. Monte a malha: Mesh-SW1 a Mesh-SW4 com os seis cabos entre eles, um PC em cada um, de 192.168.4.1 a 192.168.4.4.
5. Nos switches do anel e da malha, execute `show spanning-tree` e anote quais portas estão bloqueadas (BLK) antes de cortar qualquer cabo.
6. Antes de cada corte, escreva quais PCs você espera perder. Depois apague o cabo de um PC na estrela, o cabo entre Bus-H2 e Bus-H3 no barramento, e um cabo entre switches no anel e na malha, e compare.

## Confira seu trabalho

1. Em cada uma das quatro redes, pingue de cada PC para os outros três: todos respondem.
2. Apague o cabo entre Ring-SW1 e Ring-SW2 e deixe o spanning tree estabilizar (cerca de 30 segundos, ou clique duas vezes em Fast Forward Time). A porta que estava bloqueada abre, o Ring-PC1 pinga o Ring-PC2 (192.168.3.2) e o Ring-PC3 pinga o Ring-PC4 (192.168.3.4).
3. Apague o cabo entre Mesh-SW1 e Mesh-SW2 e espere do mesmo jeito. Um link bloqueado abre, o Mesh-PC1 pinga o Mesh-PC2 (192.168.4.2) e o Mesh-PC3 pinga o Mesh-PC4 (192.168.4.4).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> For my project I need one Packet Tracer file that compares a star, a bus, a ring and a mesh network side by side, four PCs in each, with a label above each one, so I can ping inside each network and show what happens when a cable is cut.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=For%20my%20project%20I%20need%20one%20Packet%20Tracer%20file%20that%20compares%20a%20star%2C%20a%20bus%2C%20a%20ring%20and%20a%20mesh%20network%20side%20by%20side%2C%20four%20PCs%20in%20each%2C%20with%20a%20label%20above%20each%20one%2C%20so%20I%20can%20ping%20inside%20each%20network%20and%20show%20what%20happens%20when%20a%20cable%20is%20cut%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=star-bus-ring-mesh-topology-comparison-bottom), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

[Todos os laboratórios do Packet Tracer](../README.md)
