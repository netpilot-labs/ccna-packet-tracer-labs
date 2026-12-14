# Servidores de e-mail, web e DNS: laboratório do Cisco Packet Tracer (.pkt)

[English](../../email-web-dns-server-packet-tracer/) · [Español](../../es/servidor-de-correo-web-y-dns/) · Português

Um servidor DNS, um servidor web e um servidor de e-mail com dois usuários na mesma LAN, com o e-mail configurado em dois PCs.

**Download:** [`email-web-dns-server-packet-tracer.pkt`](../../email-web-dns-server-packet-tracer/email-web-dns-server-packet-tracer.pkt) (8 dispositivos, 7 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 1.1 (Componentes de rede), 4.3 (DHCP e DNS).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Roteador |
| SW1 | 2960-24TT | Switch |
| DNS1 | Server-PT | Servidor |
| WEB1 | Server-PT | Servidor |
| MAIL1 | Server-PT | Servidor |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Dê aos servidores DNS, web e de e-mail os endereços 192.168.1.2, .3 e .4.
2. Crie o registro DNS de www.netlab.com e a página web no servidor web.
3. Crie o domínio netlab.com e os usuários user1 e user2 no servidor de e-mail.
4. Configure o e-mail de user1 no PC1 e o de user2 no PC2.
5. Mande um e-mail de user1 para user2 e abra www.netlab.com pelo nome em todos os PCs.

## Confira seu trabalho

1. Em Desktop > Web Browser: `www.netlab.com` abre em todos os PCs.
2. No PC1, em Desktop > Email: mande uma mensagem para user2. No PC2, clique em Receive.

Passo a passo (em inglês): [Email, web and DNS servers no blog do NetPilot](https://netpilot.io/blog/configure-email-web-server-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer lab with email, web and DNS servers: a 2911 router, a 2960 switch, a DNS server (192.168.1.2), a web server (192.168.1.3) with a page at www.netlab.com, and a mail server (192.168.1.4) with domain netlab.com and users user1 / pass1 and user2 / pass2. Three PCs with static addresses. PC1 and PC2 have email set up for user1 and user2. user1 can send mail to user2, and every PC opens www.netlab.com by name. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20lab%20with%20email%2C%20web%20and%20DNS%20servers%3A%20a%202911%20router%2C%20a%202960%20switch%2C%20a%20DNS%20server%20%28192.168.1.2%29%2C%20a%20web%20server%20%28192.168.1.3%29%20with%20a%20page%20at%20www.netlab.com%2C%20and%20a%20mail%20server%20%28192.168.1.4%29%20with%20domain%20netlab.com%20and%20users%20user1%20%2F%20pass1%20and%20user2%20%2F%20pass2.%20Three%20PCs%20with%20static%20addresses.%20PC1%20and%20PC2%20have%20email%20set%20up%20for%20user1%20and%20user2.%20user1%20can%20send%20mail%20to%20user2%2C%20and%20every%20PC%20opens%20www.netlab.com%20by%20name.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
