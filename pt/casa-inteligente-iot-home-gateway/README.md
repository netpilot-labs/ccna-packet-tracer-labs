# Casa inteligente IoT com home gateway e servidor IoT: laboratório do Cisco Packet Tracer (.pkt)

[English](../../iot-smart-home-packet-tracer/) · [Español](../../es/casa-inteligente-iot/) · Português

Um home gateway, um servidor IoT, uma porta, uma lâmpada, um sensor de movimento e uma webcam inteligentes registrados nele, e um smartphone que controla tudo.

**Download:** [`iot-smart-home-packet-tracer.pkt`](../../iot-smart-home-packet-tracer/iot-smart-home-packet-tracer.pkt) (7 dispositivos, 1 link). Packet Tracer 9.0 ou mais recente.

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IoT%20smart%20home%3A%20a%20home%20gateway%20%28DLC100%29%20with%20SSID%20HOME%2C%20a%20server%20running%20the%20IoT%20service%20with%20user%20admin%20%2F%20admin123%2C%20and%20a%20smart%20door%2C%20smart%20lamp%20%28light%29%2C%20motion%20detector%20and%20webcam%20all%20registered%20to%20the%20IoT%20server%2C%20plus%20a%20smartphone%20on%20the%20same%20wireless%20that%20logs%20in%20and%20controls%20them.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=iot-smart-home-packet-tracer-top).

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301 v2.0:** 1.5 (Princípios de wireless).

**CCNA 200-301 v1.1:** 1.1 (Componentes de rede), 1.2 (Arquiteturas de topologia), 1.11 (Princípios de wireless).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| IoTServer | Server-PT | Servidor |
| Phone1 | SMARTPHONE-PT | Smartphone |
| HG1 | DLC100 | Home gateway |
| Door1 | Door | MCUComponent |
| Lamp1 | Light | MCUComponent |
| Motion1 | Motion Detector | MCUComponent |
| Cam1 | Webcam | MCUComponent |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Configure o SSID do home gateway como HOME.
2. Ative o serviço IoT no servidor com o usuário admin / admin123.
3. Conecte a porta, a lâmpada, o sensor de movimento e a webcam à HOME e registre cada um no servidor IoT.
4. Conecte o smartphone à HOME, entre no servidor IoT e ligue e desligue a lâmpada.

## Confira seu trabalho

1. Espere uns 2 minutos para os dispositivos se registrarem no servidor IoT.
2. No smartphone, em Desktop > IoT Monitor: use o endereço do servidor 192.168.25.10 (não o 192.168.25.1 do home gateway) e entre como admin / admin123. Door1, Lamp1, Motion1 e Cam1 aparecem na lista.
3. Ligue e desligue a lâmpada pelo celular.

Passo a passo (em inglês): [IoT smart home with a home gateway and IoT server no blog do NetPilot](https://netpilot.io/blog/build-smart-home-iot-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer IoT smart home: a home gateway (DLC100) with SSID HOME, a server running the IoT service with user admin / admin123, and a smart door, smart lamp (light), motion detector and webcam all registered to the IoT server, plus a smartphone on the same wireless that logs in and controls them. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20IoT%20smart%20home%3A%20a%20home%20gateway%20%28DLC100%29%20with%20SSID%20HOME%2C%20a%20server%20running%20the%20IoT%20service%20with%20user%20admin%20%2F%20admin123%2C%20and%20a%20smart%20door%2C%20smart%20lamp%20%28light%29%2C%20motion%20detector%20and%20webcam%20all%20registered%20to%20the%20IoT%20server%2C%20plus%20a%20smartphone%20on%20the%20same%20wireless%20that%20logs%20in%20and%20controls%20them.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=iot-smart-home-packet-tracer-bottom), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

[Todos os laboratórios do Packet Tracer](../README.md)
