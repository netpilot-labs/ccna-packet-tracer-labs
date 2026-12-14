# Rede sem fio de escritório pequeno com WPA2, DHCP, DNS e servidor web: laboratório do Cisco Packet Tracer (.pkt)

[English](../../small-office-wireless-wpa2-dhcp-dns-web/) · [Español](../../es/red-inalambrica-oficina-wpa2-dhcp-dns-web/) · Português

Um roteador 1941, um switch 2960, um access point com WPA2-PSK, um servidor de DHCP, DNS e página web, três notebooks sem fio, um smartphone e dois PCs cabeados.

**Download:** [`small-office-wireless-wpa2-dhcp-dns-web.pkt`](../../small-office-wireless-wpa2-dhcp-dns-web/small-office-wireless-wpa2-dhcp-dns-web.pkt) (10 dispositivos, 5 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 1.2 (Arquiteturas de topologia de rede), 1.11 (Princípios de redes sem fio), 4.3 (DHCP e DNS), 5.9 (Protocolos de segurança sem fio), 5.10 (WLAN com WPA2 PSK).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Roteador |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Servidor |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Ponto de acesso |
| LAP1 | Laptop-PT | Notebook |
| LAP2 | Laptop-PT | Notebook |
| LAP3 | Laptop-PT | Notebook |
| PHONE1 | SMARTPHONE-PT | Smartphone |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Enderece a LAN 192.168.1.0/24: roteador .1, servidor .10.
2. No servidor, ative DHCP, DNS e a página web de www.office.lab.
3. No access point, configure o SSID OFFICE com WPA2-PSK e a chave Office2026.
4. Coloque placas sem fio nos notebooks e no smartphone e conecte todos à OFFICE.
5. Abra www.office.lab a partir de um cliente sem fio.

## Confira seu trabalho

1. Cada notebook e o celular mostram um link sem fio até o AP1 e um endereço 192.168.1.x vindo do servidor.
2. Num notebook, em Desktop > Web Browser: `www.office.lab` abre.

Passo a passo (em inglês): [Small office wireless network with WPA2, DHCP, DNS and a web server no blog do NetPilot](https://netpilot.io/blog/configure-wireless-cisco-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer small office network: a 1941 router, a 2960 switch, a server that runs DHCP, DNS and a web page at www.office.lab, an AccessPoint-PT with SSID OFFICE and WPA2-PSK key Office2026, three wireless laptops and one smartphone on that SSID, and two wired PCs. LAN 192.168.1.0/24, router .1, server .10. Every wireless client gets an address from the server and opens www.office.lab. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20small%20office%20network%3A%20a%201941%20router%2C%20a%202960%20switch%2C%20a%20server%20that%20runs%20DHCP%2C%20DNS%20and%20a%20web%20page%20at%20www.office.lab%2C%20an%20AccessPoint-PT%20with%20SSID%20OFFICE%20and%20WPA2-PSK%20key%20Office2026%2C%20three%20wireless%20laptops%20and%20one%20smartphone%20on%20that%20SSID%2C%20and%20two%20wired%20PCs.%20LAN%20192.168.1.0%2F24%2C%20router%20.1%2C%20server%20.10.%20Every%20wireless%20client%20gets%20an%20address%20from%20the%20server%20and%20opens%20www.office.lab.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
