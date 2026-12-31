# Firewall ASA 5506-X: inside, outside, PAT e inspeção: laboratório do Cisco Packet Tracer (.pkt)

[English](../../asa-5506-firewall-inside-outside-nat/) · [Español](../../es/firewall-asa-5506-x-inside-outside-pat/) · Português

Um ASA 5506-X dá DHCP e PAT para fora aos PCs internos, inspeciona ICMP e HTTP para as respostas voltarem e não deixa entrar nada vindo de fora.

**Download:** [`asa-5506-firewall-inside-outside-nat.pkt`](../../asa-5506-firewall-inside-outside-nat/asa-5506-firewall-inside-outside-nat.pkt) (6 dispositivos, 5 links). Packet Tracer 9.0 ou mais recente.

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20ASA%20firewall%20lab%3A%20an%20ASA%205506-X%20with%20inside%20%28G1%2F2%2C%20192.168.1.1%2F24%2C%20security%20100%29%20and%20outside%20%28G1%2F1%2C%20209.165.200.226%2F29%2C%20security%200%29%2C%20a%202960%20switch%20with%20two%20inside%20PCs%20on%20DHCP%20from%20the%20ASA%2C%20an%20outside%20router%20R1%20%28209.165.200.225%29%20with%20a%20web%20server%20behind%20it%20at%2010.10.10.10.%20Dynamic%20PAT%20for%20inside%20to%20outside%2C%20an%20inspection%20policy%20so%20ICMP%20and%20HTTP%20replies%20come%20back%2C%20and%20a%20default%20route%20to%20R1.%20Inside%20PCs%20ping%20and%20open%20the%20web%20server.%20The%20outside%20cannot%20start%20a%20connection%20in.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-5506-firewall-inside-outside-nat-top).

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301 v2.0:** 4.3 (NAT e PAT).

**CCNA 200-301 v1.1:** 1.1 (Componentes de rede), 4.1 (NAT), 4.3 (DHCP e DNS).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Roteador |
| ASA1 | 5506-X | Firewall |
| SW1 | 2960-24TT | Switch |
| WEB | Server-PT | Servidor |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Dê nome e endereço às interfaces inside (G1/2, security 100) e outside (G1/1, security 0) do ASA.
2. Rode um servidor DHCP no lado inside para os dois PCs.
3. Crie uma rota padrão para o R1 em 209.165.200.225.
4. Configure PAT dinâmico de inside para outside.
5. Crie a política de inspeção para ICMP e HTTP e depois mostre que o lado outside não consegue abrir uma conexão para dentro.

## Confira seu trabalho

1. Um PC interno recebe um endereço 192.168.1.x por DHCP.
2. A partir dele, pingue 10.10.10.10 e abra `http://10.10.10.10`.
3. No ASA: `show xlate`.

Passo a passo (em inglês): [ASA 5506-X firewall: inside, outside, PAT and inspection no blog do NetPilot](https://netpilot.io/blog/configure-asa-firewall-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer ASA firewall lab: an ASA 5506-X with inside (G1/2, 192.168.1.1/24, security 100) and outside (G1/1, 209.165.200.226/29, security 0), a 2960 switch with two inside PCs on DHCP from the ASA, an outside router R1 (209.165.200.225) with a web server behind it at 10.10.10.10. Dynamic PAT for inside to outside, an inspection policy so ICMP and HTTP replies come back, and a default route to R1. Inside PCs ping and open the web server. The outside cannot start a connection in. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20ASA%20firewall%20lab%3A%20an%20ASA%205506-X%20with%20inside%20%28G1%2F2%2C%20192.168.1.1%2F24%2C%20security%20100%29%20and%20outside%20%28G1%2F1%2C%20209.165.200.226%2F29%2C%20security%200%29%2C%20a%202960%20switch%20with%20two%20inside%20PCs%20on%20DHCP%20from%20the%20ASA%2C%20an%20outside%20router%20R1%20%28209.165.200.225%29%20with%20a%20web%20server%20behind%20it%20at%2010.10.10.10.%20Dynamic%20PAT%20for%20inside%20to%20outside%2C%20an%20inspection%20policy%20so%20ICMP%20and%20HTTP%20replies%20come%20back%2C%20and%20a%20default%20route%20to%20R1.%20Inside%20PCs%20ping%20and%20open%20the%20web%20server.%20The%20outside%20cannot%20start%20a%20connection%20in.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-5506-firewall-inside-outside-nat-bottom), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

[Todos os laboratórios do Packet Tracer](../README.md)
