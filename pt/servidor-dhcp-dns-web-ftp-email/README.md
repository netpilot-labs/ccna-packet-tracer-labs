# Laboratório de serviços de servidor: DHCP, DNS, web, FTP e e-mail: laboratório do Cisco Packet Tracer (.pkt)

[English](../../server-dhcp-dns-web-ftp-email/) · [Español](../../es/servidores-dhcp-dns-web-ftp-correo/) · Português

Três redes pequenas ligadas por um roteador 2911 usam um único servidor para DHCP (por um relay), DNS, uma página web, FTP com uma conta de usuário e e-mail com duas caixas postais.

**Download:** [`server-dhcp-dns-web-ftp-email.pkt`](../../server-dhcp-dns-web-ftp-email/server-dhcp-dns-web-ftp-email.pkt) (11 dispositivos, 10 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 4.3 (DHCP e DNS), 4.6 (Cliente DHCP e relay), 4.9 (TFTP e FTP).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Roteador |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| SW-C | 2960-24TT | Switch |
| Server1 | Server-PT | Servidor |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |
| PC-C1 | PC-PT | PC |
| PC-C2 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Dê a cada rede de alojamento a sua sub-rede (192.168.10, 20 e 30.0/24) numa interface própria do roteador.
2. No servidor em 192.168.100.10, crie um pool DHCP por alojamento e configure `ip helper-address` no roteador.
3. Crie o registro DNS e a página web de www.hostel.lab.
4. Crie o usuário FTP student e os usuários de e-mail alice e bob no domínio hostel.lab.
5. Configure o e-mail de alice no PC-A1 e o de bob no PC-B1, e troque uma mensagem entre os dois.

## Confira seu trabalho

1. Um PC de cada rede recebe endereço por DHCP.
2. Em Desktop > Web Browser: `www.hostel.lab` mostra o texto de boas-vindas.
3. No Command Prompt: `ftp 192.168.100.10`, entre como student.
4. Em Desktop > Email no PC-A1: mande uma mensagem para bob. No PC-B1, clique em Receive.

Passo a passo (em inglês): [Server services lab: DHCP, DNS, web, FTP and email no blog do NetPilot](https://netpilot.io/blog/configure-email-web-server-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer lab of three small hostel networks (Hostel A, B, C) joined by a 2911 router, each with its own 2960 switch, two PCs and its own subnet 192.168.10/20/30.0/24. One server at 192.168.100.10 runs DHCP for all three hostels (the router relays), DNS, a web page at www.hostel.lab that says 'Welcome to the hostel network', FTP with user student / student123, and email on the domain hostel.lab with two mail users, alice and bob (passwords alice123 and bob123). Set up email for alice on PC-A1 and for bob on PC-B1. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20lab%20of%20three%20small%20hostel%20networks%20%28Hostel%20A%2C%20B%2C%20C%29%20joined%20by%20a%202911%20router%2C%20each%20with%20its%20own%202960%20switch%2C%20two%20PCs%20and%20its%20own%20subnet%20192.168.10%2F20%2F30.0%2F24.%20One%20server%20at%20192.168.100.10%20runs%20DHCP%20for%20all%20three%20hostels%20%28the%20router%20relays%29%2C%20DNS%2C%20a%20web%20page%20at%20www.hostel.lab%20that%20says%20%27Welcome%20to%20the%20hostel%20network%27%2C%20FTP%20with%20user%20student%20%2F%20student123%2C%20and%20email%20on%20the%20domain%20hostel.lab%20with%20two%20mail%20users%2C%20alice%20and%20bob%20%28passwords%20alice123%20and%20bob123%29.%20Set%20up%20email%20for%20alice%20on%20PC-A1%20and%20for%20bob%20on%20PC-B1.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
