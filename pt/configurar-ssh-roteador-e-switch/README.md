# SSH no roteador e no switch: laboratório do Cisco Packet Tracer (.pkt)

[English](../../ssh-router-switch-configuration/) · [Español](../../es/configurar-ssh-en-router-y-switch/) · Português

Um roteador 1941 e um switch 2960 com só SSH versão 2, um usuário local admin, um enable secret e uma VLAN de gerência, acessados de um PC de administração.

**Download:** [`ssh-router-switch-configuration.pkt`](../../ssh-router-switch-configuration/ssh-router-switch-configuration.pkt) (3 dispositivos, 2 links). Packet Tracer 9.0 ou mais recente.

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-14: todos os testes abaixo passaram lá.

**CCNA 200-301:** cobre os tópicos 2.8 (Acesso de gerência aos dispositivos), 4.8 (Acesso remoto por SSH), 5.3 (Senhas locais).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Roteador |
| S1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |

Todos os dispositivos estão configurados: abra a aba CLI, ou Config nos PCs e servidores, para ver os comandos.

## Tarefas

Pratique num arquivo novo do Packet Tracer com dispositivos sem configuração, ou encontre cada passo neste arquivo:

1. Coloque o R1 (.1), o S1 (.2) e o PC de administração (.10) na VLAN de gerência 99, 192.168.99.0/24.
2. Nos dois equipamentos, configure o hostname e o domínio netlab.local e gere chaves RSA de 1024 bits.
3. Ative `ip ssh version 2` e crie o usuário local admin e o enable secret.
4. Libere só SSH nas linhas VTY com `login local` e um timeout de 5 minutos.
5. Entre nos dois equipamentos a partir do PC por SSH.

## Confira seu trabalho

1. No PC, em Command Prompt: `ssh -l admin 192.168.99.1` e `ssh -l admin 192.168.99.2` entram nos dois.
2. No R1: `show ip ssh` mostra a versão 2.0.

Passo a passo (em inglês): [SSH on a router and a switch no blog do NetPilot](https://netpilot.io/blog/configure-ssh-packet-tracer).

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Build a Cisco Packet Tracer SSH lab: a 1941 router R1 and a 2960 switch S1 with a management VLAN 99 (192.168.99.0/24, R1 .1, S1 .2) and an admin PC .10. On both devices: hostname, domain netlab.local, RSA keys 1024 bits generated, ip ssh version 2, local user admin secret Admin123, enable secret Enable123, VTY lines SSH only with login local, and a timeout of 5 minutes. The PC logs in to both by SSH. Do not ask me questions.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Build%20a%20Cisco%20Packet%20Tracer%20SSH%20lab%3A%20a%201941%20router%20R1%20and%20a%202960%20switch%20S1%20with%20a%20management%20VLAN%2099%20%28192.168.99.0%2F24%2C%20R1%20.1%2C%20S1%20.2%29%20and%20an%20admin%20PC%20.10.%20On%20both%20devices%3A%20hostname%2C%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%20generated%2C%20ip%20ssh%20version%202%2C%20local%20user%20admin%20secret%20Admin123%2C%20enable%20secret%20Enable123%2C%20VTY%20lines%20SSH%20only%20with%20login%20local%2C%20and%20a%20timeout%20of%205%20minutes.%20The%20PC%20logs%20in%20to%20both%20by%20SSH.%20Do%20not%20ask%20me%20questions.), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

[Todos os laboratórios do Packet Tracer](../README.md)
