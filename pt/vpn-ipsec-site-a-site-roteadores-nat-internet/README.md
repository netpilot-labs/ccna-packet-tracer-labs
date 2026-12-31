# VPN IPsec site a site entre dois roteadores, com NAT para a internet: laboratório do Cisco Packet Tracer (.pkt)

[English](../../router-site-to-site-ipsec-vpn-nat-internet/) · [Español](../../es/vpn-ipsec-sitio-a-sitio-routers-nat-internet/) · Português

Dois escritórios, cada um atrás de um roteador 2911, ligados por um roteador ISP que não tem rota para nenhum dos dois. O tráfego entre os escritórios passa por um túnel IPsec e todo o resto sai com PAT para um servidor web na internet. O ponto a estudar é a lista de acesso do NAT, que deixa o tráfego da VPN de fora.

**Download:** [`router-site-to-site-ipsec-vpn-nat-internet.pkt`](../../router-site-to-site-ipsec-vpn-nat-internet/router-site-to-site-ipsec-vpn-nat-internet.pkt) (10 dispositivos, 9 links). Packet Tracer 9.0 ou mais recente.

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Two%20offices%20with%20a%202911%20router%20each%2C%20joined%20through%20an%20ISP%20router%20that%20knows%20nothing%20about%20the%20office%20networks.%20Build%20a%20site-to-site%20IPsec%20VPN%20between%20the%20two%20routers%2C%20PCs%20in%20each%20office%20still%20reach%20a%20web%20server%20on%20the%20internet%20with%20NAT%2C%20and%20tell%20me%20how%20to%20prove%20the%20traffic%20is%20encrypted.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=router-site-to-site-ipsec-vpn-nat-internet-top).

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-27: todos os testes abaixo passaram lá.

**CCNA 200-301 v2.0:** 4.3 (NAT e PAT), 4.5 (VPNs IPsec).

**CCNA 200-301 v1.1:** 4.1 (NAT), 5.5 (VPN IPsec).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Roteador |
| ISP | 2911 | Roteador |
| R2 | 2911 | Roteador |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| Web | Server-PT | Servidor |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Enderece o escritório A 192.168.1.0/24 (R1 G0/1 .1, PC-A1 .10, PC-A2 .11) e o escritório B 192.168.2.0/24 (R2 G0/1 .1, PC-B1 .10, PC-B2 .11), cada PC com o seu roteador como gateway.
2. Enderece o lado da internet: R1 G0/0 198.51.100.2/30 para ISP G0/0 .1, R2 G0/0 198.51.100.6/30 para ISP G0/1 .5, e ISP G0/2 203.0.113.1/24 para o servidor Web .10. R1 e R2 têm uma rota padrão para o ISP. O ISP não tem rota para os escritórios.
3. No R1 e no R2, monte o túnel: `crypto isakmp policy 10` (AES 256, SHA, chave pré-compartilhada, grupo 2), a chave para o endereço do outro roteador, o transform set `esp-aes 256 esp-sha-hmac`, a lista de acesso 101 da própria LAN para a outra LAN e um crypto map na G0/0.
4. Nos dois, a lista de acesso 110 primeiro nega a própria LAN para a outra LAN e depois permite a própria LAN para qualquer destino. Use-a em `ip nat inside source list 110 interface GigabitEthernet0/0 overload`.
5. Prove a criptografia: no modo Simulation, filtre por ICMP, envie um ping do PC-A1 para o PC-B1 e abra o pacote no ISP. Procure ESP entre 198.51.100.2 e 198.51.100.6.

## Confira seu trabalho

1. Do PC-A1, envie pings seguidos para o PC-B1 (192.168.2.10), com Add Simple PDU por exemplo. Os primeiros 8, mais ou menos, falham enquanto o túnel sobe, e depois todos passam. A partir daí, o PC-B1 pinga o PC-A1 (192.168.1.10) sempre.
2. No R1, `show crypto ipsec sa`: os contadores de pacotes criptografados e descriptografados estão acima de zero.
3. No PC-A1 e no PC-B1, Desktop > Web Browser: `http://203.0.113.10` abre a página do servidor web da internet.

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Two offices with a 2911 router each, joined through an ISP router that knows nothing about the office networks. Build a site-to-site IPsec VPN between the two routers, PCs in each office still reach a web server on the internet with NAT, and tell me how to prove the traffic is encrypted. As a Packet Tracer file.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Two%20offices%20with%20a%202911%20router%20each%2C%20joined%20through%20an%20ISP%20router%20that%20knows%20nothing%20about%20the%20office%20networks.%20Build%20a%20site-to-site%20IPsec%20VPN%20between%20the%20two%20routers%2C%20PCs%20in%20each%20office%20still%20reach%20a%20web%20server%20on%20the%20internet%20with%20NAT%2C%20and%20tell%20me%20how%20to%20prove%20the%20traffic%20is%20encrypted.%20As%20a%20Packet%20Tracer%20file%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=router-site-to-site-ipsec-vpn-nat-internet-bottom), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

[Todos os laboratórios do Packet Tracer](../README.md)
