# IPv6 básico: SLAAC e rotas estáticas IPv6: laboratório do Cisco Packet Tracer (.pkt)

[English](../../ipv6-slaac-static-routing-packet-tracer/) · [Español](../../es/ipv6-slaac-rutas-estaticas/) · Português

Dois roteadores 1941 com roteamento unicast IPv6, SLAAC nas duas LANs e rotas estáticas IPv6 entre eles.

**Download:** [`ipv6-slaac-static-routing-packet-tracer.pkt`](../../ipv6-slaac-static-routing-packet-tracer/ipv6-slaac-static-routing-packet-tracer.pkt) (8 dispositivos, 7 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 1.8 (Endereçamento e prefixo IPv6), 1.9 (Tipos de endereço IPv6), 3.3 (Roteamento estático IPv4 e IPv6).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Roteador |
| R2 | 1941 | Roteador |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Ative `ipv6 unicast-routing` nos dois roteadores.
2. Enderece o link entre roteadores com 2001:db8:12::/64 e configure os endereços link-local FE80::1 e FE80::2.
3. Dê a cada LAN o seu /64 e deixe os PCs pegarem endereço por SLAAC.
4. Crie em cada roteador uma rota estática IPv6 para a outra LAN.
5. Pingue cada PC a partir de todos os outros por IPv6.

## Confira seu trabalho

1. Em cada PC, Desktop > IP Configuration > IPv6 Automatic recebe um endereço 2001:db8:1:: ou 2001:db8:2::.
2. Pingue de um lado ao outro dos roteadores por IPv6. Depois, `show ipv6 route` mostra as rotas estáticas.

Passo a passo (em inglês): [IPv6 basics: SLAAC and IPv6 static routes no blog do NetPilot](https://netpilot.io/blog/configure-ipv6-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer IPv6 basics lab: two 1941 routers R1 and R2 joined on 2001:db8:12::/64, each with a 2960 switch and two PCs. R1's LAN 2001:db8:1::/64 and R2's LAN 2001:db8:2::/64 give PCs addresses by SLAAC, ipv6 unicast-routing on, IPv6 static routes between the routers, link-local addresses FE80::1 and FE80::2. Every PC pings every other PC over IPv6. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IPv6%20basics%20lab%3A%20two%201941%20routers%20R1%20and%20R2%20joined%20on%202001%3Adb8%3A12%3A%3A%2F64%2C%20each%20with%20a%202960%20switch%20and%20two%20PCs.%20R1%27s%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20and%20R2%27s%20LAN%202001%3Adb8%3A2%3A%3A%2F64%20give%20PCs%20addresses%20by%20SLAAC%2C%20ipv6%20unicast-routing%20on%2C%20IPv6%20static%20routes%20between%20the%20routers%2C%20link-local%20addresses%20FE80%3A%3A1%20and%20FE80%3A%3A2.%20Every%20PC%20pings%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
