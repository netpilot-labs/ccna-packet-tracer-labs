# Laboratórios para iniciantes: NAT estático, PAT com ACL e rotas estáticas: laboratório do Cisco Packet Tracer (.pkt)

[English](../../static-nat-pat-static-routing-beginner/) · [Español](../../es/nat-estatico-pat-rutas-estaticas-principiantes/) · Português

Três laboratórios pequenos num arquivo só, cada um com todos os comandos no running config, para o `show running-config` mostrar como foi feito.

**Download:** [`static-nat-pat-static-routing-beginner.pkt`](../../static-nat-pat-static-routing-beginner/static-nat-pat-static-routing-beginner.pkt) (12 dispositivos, 9 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 3.3 (Roteamento estático IPv4 e IPv6), 4.1 (NAT), 5.6 (Listas de controle de acesso).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Roteador |
| R2 | 1941 | Roteador |
| R3 | 1941 | Roteador |
| R4 | 1941 | Roteador |
| SW2 | 2960-24TT | Switch |
| WebSrv | Server-PT | Servidor |
| OutSrv2 | Server-PT | Servidor |
| OutPC1 | PC-PT | PC |
| PC2A | PC-PT | PC |
| PC2B | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. NAT estático: mapeie o servidor web 192.168.1.10 para 203.0.113.10 e marque as interfaces inside e outside.
2. PAT: escreva uma ACL estendida para 192.168.2.0/24 e use com `overload` na interface outside.
3. Rotas estáticas: em cada roteador, crie uma rota para a LAN do outro roteador.
4. Encontre cada parte no `show running-config` e faça a verificação dela.

## Confira seu trabalho

1. NAT estático: `show ip nat translations` no roteador dele lista 192.168.1.10 para 203.0.113.10.
2. PAT: pingue para fora a partir de um PC 192.168.2.x e depois rode `show ip nat translations`.
3. Rotas estáticas: os dois PCs se pingam. Depois, `show ip route` mostra as rotas `S`.

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> I am a beginner. Build one Cisco Packet Tracer file with three small labs side by side: (1) static NAT: a 1941 router maps a web server 192.168.1.10 to 203.0.113.10. (2) PAT: a 1941 router with an extended ACL lets 192.168.2.0/24 out on its outside address. (3) static routing between two 1941 routers, each with one PC. Keep every command in the running config so I can see them with show running-config, and tell me how to check each one. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=I%20am%20a%20beginner.%20Build%20one%20Cisco%20Packet%20Tracer%20file%20with%20three%20small%20labs%20side%20by%20side%3A%20%281%29%20static%20NAT%3A%20a%201941%20router%20maps%20a%20web%20server%20192.168.1.10%20to%20203.0.113.10.%20%282%29%20PAT%3A%20a%201941%20router%20with%20an%20extended%20ACL%20lets%20192.168.2.0%2F24%20out%20on%20its%20outside%20address.%20%283%29%20static%20routing%20between%20two%201941%20routers%2C%20each%20with%20one%20PC.%20Keep%20every%20command%20in%20the%20running%20config%20so%20I%20can%20see%20them%20with%20show%20running-config%2C%20and%20tell%20me%20how%20to%20check%20each%20one.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
