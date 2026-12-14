# IPv6 dual stack com OSPFv3, SLAAC e DHCPv6 stateless: laboratório do Cisco Packet Tracer (.pkt)

[English](../../ipv6-dual-stack-ospfv3-dhcpv6/) · [Español](../../es/ipv6-doble-pila-ospfv3-slaac-dhcpv6/) · Português

Três roteadores 2911 rodam OSPFv2 e OSPFv3 lado a lado. Um site usa IPv6 estático nos PCs, o outro usa SLAAC com DHCPv6 stateless para o DNS.

**Download:** [`ipv6-dual-stack-ospfv3-dhcpv6.pkt`](../../ipv6-dual-stack-ospfv3-dhcpv6/ipv6-dual-stack-ospfv3-dhcpv6.pkt) (9 dispositivos, 8 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 1.8 (Endereçamento e prefixo IPv6), 1.9 (Tipos de endereço IPv6), 3.4 (OSPFv2 de área única).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Roteador |
| R2 | 2911 | Roteador |
| R3 | 2911 | Roteador |
| SW1 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Enderece os três links entre roteadores com IPv4 10.0.x.0/30 e IPv6 2001:db8:0:x::/64.
2. Ative `ipv6 unicast-routing` e rode OSPFv2 e OSPFv3 na área 0 em todos os roteadores.
3. Dê aos PCs da LAN do R1 endereços IPv6 estáticos em 2001:db8:1::/64.
4. Na LAN do R3, dê endereços aos PCs por SLAAC e o servidor DNS 2001:db8:1::100 por DHCPv6 stateless.
5. Pingue cada PC a partir de todos os outros por IPv6 e encontre o endereço link-local de cada interface de roteador.

## Confira seu trabalho

1. Num PC da LAN do R3, Desktop > IP Configuration > IPv6 Automatic mostra um endereço 2001:db8:3::.
2. Desse PC, pingue o endereço IPv6 de um PC da LAN do R1.
3. No R2: `show ipv6 ospf neighbor`.

Passo a passo (em inglês): [IPv6 dual stack with OSPFv3, SLAAC and stateless DHCPv6 no blog do NetPilot](https://netpilot.io/blog/configure-ipv6-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer IPv6 lab: three 2911 routers R1, R2, R3 in a line, dual stack (IPv4 10.0.x.0/30 between them and IPv6 2001:db8:0:x::/64), OSPFv2 and OSPFv3 area 0. R1's LAN 2001:db8:1::/64 has two PCs with static IPv6 addresses. R3's LAN 2001:db8:3::/64 gives its two PCs addresses by SLAAC with stateless DHCPv6 for the DNS server 2001:db8:1::100. Every PC pings every other PC over IPv6. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IPv6%20lab%3A%20three%202911%20routers%20R1%2C%20R2%2C%20R3%20in%20a%20line%2C%20dual%20stack%20%28IPv4%2010.0.x.0%2F30%20between%20them%20and%20IPv6%202001%3Adb8%3A0%3Ax%3A%3A%2F64%29%2C%20OSPFv2%20and%20OSPFv3%20area%200.%20R1%27s%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20has%20two%20PCs%20with%20static%20IPv6%20addresses.%20R3%27s%20LAN%202001%3Adb8%3A3%3A%3A%2F64%20gives%20its%20two%20PCs%20addresses%20by%20SLAAC%20with%20stateless%20DHCPv6%20for%20the%20DNS%20server%202001%3Adb8%3A1%3A%3A100.%20Every%20PC%20pings%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
