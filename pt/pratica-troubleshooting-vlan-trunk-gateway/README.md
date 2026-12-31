# Prática de troubleshooting de VLAN com três falhas plantadas: laboratório do Cisco Packet Tracer (.pkt)

[English](../../vlan-trunk-gateway-troubleshooting-practice/) · [Español](../../es/practica-troubleshooting-vlan-trunk-gateway/) · Português

Um roteador 2911, dois switches, duas VLANs e seis PCs, com três falhas plantadas de propósito. Nada no arquivo diz onde elas estão. O prompt mais abaixo cita os tipos de falha, então pule essa parte se quiser começar às cegas. O PC6 fica na borda direita: role para a direita ou diminua o zoom para vê-lo.

**Download:** [`vlan-trunk-gateway-troubleshooting-practice.pkt`](../../vlan-trunk-gateway-troubleshooting-practice/vlan-trunk-gateway-troubleshooting-practice.pkt) (9 dispositivos, 8 links). Packet Tracer 9.0 ou mais recente.

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Make%20me%20a%20Packet%20Tracer%20troubleshooting%20practice%20lab%3A%20one%20router%2C%20two%20switches%2C%20two%20VLANs%20and%20six%20PCs%2C%20with%20exactly%20three%20faults%20planted%20on%20purpose%3A%20a%20PC%20port%20in%20the%20wrong%20VLAN%2C%20a%20VLAN%20missing%20from%20the%20trunk%20between%20the%20switches%2C%20and%20a%20PC%20with%20the%20wrong%20default%20gateway.%20Do%20not%20show%20the%20faults%20in%20the%20file.%20Give%20me%20the%20answer%20key%20here%20in%20the%20chat%2C%20with%20the%20commands%20that%20fix%20each%20one%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=vlan-trunk-gateway-troubleshooting-practice-top).

**Verificado:** Aberto e testado no Cisco Packet Tracer 9.0.1 em 2026-12-27: todos os testes abaixo passaram lá.

**CCNA 200-301 v2.0:** 1.6 (Conectividade de clientes com e sem fio), 2.4 (Conectividade de camada 2 e 3 com show, ping e traceroute).

**CCNA 200-301 v1.1:** 1.10 (Configuração IP do cliente), 2.1 (VLANs), 2.2 (Trunks e 802.1Q).

## O que tem no arquivo

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Roteador |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| PC5 | PC-PT | PC |
| PC6 | PC-PT | PC |

Todos os dispositivos estão configurados, com 3 falhas plantadas. As respostas estão recolhidas no fim desta página.

## Tarefas

Abra o arquivo e:

1. Leia o plano. A VLAN 10 Sales é 192.168.10.0/24: PC1 .11, PC3 .13 e PC5 .15. A VLAN 20 Engineering é 192.168.20.0/24: PC2 .12, PC4 .14 e PC6 .16. O gateway é .1 em cada uma, no R1. PC1 a PC3 estão no SW1 e PC4 a PC6 no SW2.
2. De cada PC, pingue um PC da outra VLAN e um da própria VLAN. Anote quais pings falham antes de mudar qualquer coisa.
3. No SW1 e no SW2, execute `show vlan brief` e compare a porta de cada PC com o plano.
4. Nos dois switches, execute `show interfaces trunk` e leia as VLANs permitidas.
5. Em cada PC, execute `ipconfig` e compare o endereço e o gateway com o plano.
6. Corrija uma falha por vez e pingue de novo depois de cada correção.

## Confira seu trabalho

1. Antes de corrigir: o PC1 pinga o PC2 (192.168.20.12), embora a primeira tentativa possa falhar. PC3, PC4, PC5 e PC6 não chegam à outra VLAN. O PC5 ainda pinga o PC1 (192.168.10.11).
2. Depois das suas três correções: o PC3 pinga o PC2 (192.168.20.12), o PC4 pinga o PC5 (192.168.10.15), o PC5 pinga o PC2 e o PC6 pinga o PC1 (192.168.10.11). O PC1 continua pingando o PC2.

## O prompt que montou o arquivo

O [NetPilot](https://netpilot.io) montou este arquivo a partir deste prompt em inglês, palavra por palavra. Você pode escrever o seu em português:

> Make me a Packet Tracer troubleshooting practice lab: one router, two switches, two VLANs and six PCs, with exactly three faults planted on purpose: a PC port in the wrong VLAN, a VLAN missing from the trunk between the switches, and a PC with the wrong default gateway. Do not show the faults in the file. Give me the answer key here in the chat, with the commands that fix each one.

## Monte a sua versão

Mude o prompt (outros endereços, mais dispositivos, outro modelo, um arquivo para o Packet Tracer 8.2) e receba um `.pkt` novo:

- **App do NetPilot:** [abra este prompt no NetPilot](https://app.netpilot.io/?prompt=Make%20me%20a%20Packet%20Tracer%20troubleshooting%20practice%20lab%3A%20one%20router%2C%20two%20switches%2C%20two%20VLANs%20and%20six%20PCs%2C%20with%20exactly%20three%20faults%20planted%20on%20purpose%3A%20a%20PC%20port%20in%20the%20wrong%20VLAN%2C%20a%20VLAN%20missing%20from%20the%20trunk%20between%20the%20switches%2C%20and%20a%20PC%20with%20the%20wrong%20default%20gateway.%20Do%20not%20show%20the%20faults%20in%20the%20file.%20Give%20me%20the%20answer%20key%20here%20in%20the%20chat%2C%20with%20the%20commands%20that%20fix%20each%20one%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=vlan-trunk-gateway-troubleshooting-practice-bottom), edite e baixe o arquivo no cartão de exportação.
- **ChatGPT:** adicione [o plugin do NetPilot](https://chatgpt.com/plugins/plugin_asdk_app_6acaccdeab748191a29804ffe6127f32) e cole o prompt.
- **Claude:** adicione [o conector do NetPilot](https://claude.ai/directory/netpilot) e cole o prompt.

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC3 não chega ao PC2. A porta Fa0/3 do SW1 está na VLAN 20, mas o PC3 tem um endereço da VLAN 10. **Correção:** No SW1 Fa0/3, `switchport access vlan 10`.

2. **Sintoma:** PC4 e PC6 não chegam à VLAN 10. O trunk entre SW1 e SW2 permite só a VLAN 10. **Correção:** `switchport trunk allowed vlan add 20` no SW1 G0/2 e no SW2 G0/1.

3. **Sintoma:** O PC5 pinga o PC1 na própria VLAN, mas nada na VLAN 20. O gateway padrão dele é 192.168.10.254. **Correção:** No PC5, Desktop > IP Configuration, defina o gateway padrão 192.168.10.1.

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

[Todos os laboratórios do Packet Tracer](../README.md)
