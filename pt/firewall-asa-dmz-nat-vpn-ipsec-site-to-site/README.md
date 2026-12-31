# Firewalls ASA 5506-X com DMZ, NAT e VPN site-to-site: laboratório do Cisco Packet Tracer (.pkt)

[English](../../asa-firewall-dmz-site-to-site-vpn/) · [Español](../../es/firewall-asa-dmz-nat-vpn-ipsec-sitio-a-sitio/) · Português

Dois sites, cada um atrás de um ASA 5506-X: PAT para a internet, um servidor web na DMZ publicado com NAT estático e uma VPN IPsec entre as LANs internas. O ASA do Packet Tracer não consegue mandar o mesmo host para a internet e também pela VPN, então em cada LAN interna a metade de baixo (PC-A1, PC-B1) usa a internet e a metade de cima (PC-A2, PC-B2) usa a VPN.

**Download:** [`asa-firewall-dmz-site-to-site-vpn.pkt`](../../asa-firewall-dmz-site-to-site-vpn/asa-firewall-dmz-site-to-site-vpn.pkt) (13 dispositivos, 12 links). Packet Tracer 9.0 ou mais recente.

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Two%20sites%2C%20each%20behind%20an%20ASA%205506-X%2C%20a%20DMZ%20web%20server%20at%20one%2C%20NAT%20to%20an%20ISP%2C%20and%20a%20site-to-site%20IPsec%20VPN%20between%20the%20inside%20LANs.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-firewall-dmz-site-to-site-vpn-top).

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-16: todos os testes abaixo passaram lá.

**CCNA 200-301 v2.0:** 4.3 (NAT e PAT), 4.5 (VPNs IPsec), 4.6 (Listas de controle de acesso IPv4).

**CCNA 200-301 v1.1:** 4.1 (NAT), 5.5 (VPN IPsec), 5.6 (Listas de controle de acesso).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP | 2911 | Roteador |
| ASA-A | 5506-X | Firewall |
| ASA-B | 5506-X | Firewall |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| ISP-SW | 2960-24TT | Switch |
| WEB-DMZ | Server-PT | Servidor |
| Inet-Server | Server-PT | Servidor |
| Inet-PC | PC-PT | PC |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. No ASA-A, dê nome e endereço a outside (G1/1, security 0), inside (G1/2, security 100) e dmz (G1/3, security 50). No ASA-B, a outside e inside.
2. Dê a cada ASA uma rota padrão para o roteador ISP.
3. Configure PAT dinâmico para a interface outside, para 10.1.0.0/25 no ASA-A e 10.2.0.0/25 no ASA-B.
4. Publique o servidor web da DMZ 172.16.1.10 como 203.0.113.10 com NAT estático e libere o tráfego web para ele na lista de acesso da outside.
5. Nos dois ASAs, monte a VPN de 10.1.0.128/25 para 10.2.0.128/25: uma política IKEv1, um transform set, um tunnel group com a chave compartilhada e um crypto map na outside.
6. Suba o túnel a partir do PC-B2 e confira com `show crypto isakmp sa`.

## Confira seu trabalho

1. Inicie a VPN pelo site B, antes que o PC-A2 envie qualquer coisa: no PC-B2, `ping -n 30 10.1.0.130`. Mais ou menos os 11 primeiros pings dão timeout enquanto o túnel sobe, e depois todos respondem. Se o PC-A2 pingar primeiro, o túnel não sobe no Packet Tracer.
2. Depois, no PC-A2, `ping -n 10 10.2.0.130`: os 10 respondem.
3. No ASA-A, `show crypto isakmp sa`: uma SA ativa com o peer 198.51.100.2, no estado QM_IDLE.
4. No PC-A1 e no PC-B1, pingue 192.0.2.10 (o primeiro ou os dois primeiros podem dar timeout) e abra `http://192.0.2.10`.
5. No PC-A1, abra `http://172.16.1.10`: a página da DMZ carrega.
6. No Inet-PC, abra `http://203.0.113.10`: a mesma página da DMZ carrega. Um ping do Inet-PC para 10.1.0.10 não recebe resposta desse PC.

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Two sites, each behind an ASA 5506-X, a DMZ web server at one, NAT to an ISP, and a site-to-site IPsec VPN between the inside LANs. As a Packet Tracer file.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Two%20sites%2C%20each%20behind%20an%20ASA%205506-X%2C%20a%20DMZ%20web%20server%20at%20one%2C%20NAT%20to%20an%20ISP%2C%20and%20a%20site-to-site%20IPsec%20VPN%20between%20the%20inside%20LANs.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=asa-firewall-dmz-site-to-site-vpn-bottom), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

[Todos os laboratórios do Packet Tracer](../README.md)
