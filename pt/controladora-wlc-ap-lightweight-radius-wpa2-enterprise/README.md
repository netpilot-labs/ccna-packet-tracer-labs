# Controladora WLC com APs lightweight e WPA2-Enterprise: laboratório do Cisco Packet Tracer (.pkt)

[English](../../wireless-lan-controller-lightweight-ap-radius/) · [Español](../../es/controlador-wlc-ap-ligeros-wpa2-enterprise-radius/) · Português

Uma WLC-2504 gerencia dois access points lightweight, com uma WLAN de funcionários em WPA2-Enterprise contra um servidor RADIUS e uma WLAN de visitantes em WPA2-PSK.

**Download:** [`wireless-lan-controller-lightweight-ap-radius.pkt`](../../wireless-lan-controller-lightweight-ap-radius/wireless-lan-controller-lightweight-ap-radius.pkt) (9 dispositivos, 6 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 2.6 (Arquiteturas sem fio e modos de AP), 2.7 (Conexões dos componentes da WLAN), 2.9 (Configuração de WLAN pela interface gráfica), 5.8 (AAA), 5.9 (Protocolos de segurança sem fio), 5.10 (WLAN com WPA2 PSK).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Roteador |
| SW1 | 3650-24PS | Switch camada 3 |
| PoE1 | 3560-24PS | Switch camada 3 |
| RADIUS | Server-PT | Servidor |
| LAP1 | LAP-PT | Ponto de acesso lightweight |
| LAP2 | LAP-PT | Ponto de acesso lightweight |
| WLC1 | WLC-2504 | Controladora wireless |
| Laptop-Guest | Laptop-PT | Notebook |
| Laptop-Staff | Laptop-PT | Notebook |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. No 3650, crie a VLAN 10 de gerência, a VLAN 20 STAFF e a VLAN 30 GUEST, e faça o roteamento entre elas.
2. Dê à WLC o endereço 10.0.10.5 e deixe os dois APs lightweight pegarem endereço por DHCP e se associarem a ela.
3. Aponte a WLC para o servidor RADIUS 10.0.10.20 com a chave Radius123, e crie o usuário staff1 no servidor.
4. Crie a WLAN STAFF com WPA2-Enterprise e a WLAN GUEST com WPA2-PSK Guest2026.
5. Conecte um notebook a cada WLAN e pingue o seu gateway.

## Confira seu trabalho

1. Os dois access points LAP-PT se associam à controladora (as luzes do link ficam verdes).
2. O Laptop-Staff entra na STAFF com o usuário do RADIUS e pinga o seu gateway. O Laptop-Guest entra na GUEST e pinga o seu gateway.

Passo a passo (em inglês): [Wireless LAN controller with lightweight APs and WPA2-Enterprise no blog do NetPilot](https://netpilot.io/blog/configure-wireless-cisco-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer controller-based wireless lab: a WLC-2504, two LAP-PT lightweight access points, a 3650 layer-3 switch and a 1941 router. VLAN 10 management (10.0.10.0/24, the WLC at .5 and the APs by DHCP), VLAN 20 STAFF and VLAN 30 GUEST. WLAN STAFF uses WPA2-Enterprise against a RADIUS server (10.0.10.20, key Radius123, user staff1 / Staff123). WLAN GUEST uses WPA2-PSK Guest2026. One laptop joins each WLAN and pings its gateway. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20controller-based%20wireless%20lab%3A%20a%20WLC-2504%2C%20two%20LAP-PT%20lightweight%20access%20points%2C%20a%203650%20layer-3%20switch%20and%20a%201941%20router.%20VLAN%2010%20management%20%2810.0.10.0%2F24%2C%20the%20WLC%20at%20.5%20and%20the%20APs%20by%20DHCP%29%2C%20VLAN%2020%20STAFF%20and%20VLAN%2030%20GUEST.%20WLAN%20STAFF%20uses%20WPA2-Enterprise%20against%20a%20RADIUS%20server%20%2810.0.10.20%2C%20key%20Radius123%2C%20user%20staff1%20%2F%20Staff123%29.%20WLAN%20GUEST%20uses%20WPA2-PSK%20Guest2026.%20One%20laptop%20joins%20each%20WLAN%20and%20pings%20its%20gateway.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
