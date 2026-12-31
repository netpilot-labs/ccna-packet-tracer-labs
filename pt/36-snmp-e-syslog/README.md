# 36. SNMP e syslog: o que a rede conta para você: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../5-ai-and-network-operations/36-snmp-and-syslog/) · [Español](../../es/36-snmp-y-syslog/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SRV-LOG, PC-ADMIN](../../5-ai-and-network-operations/36-snmp-and-syslog/images/topology.png)

O R1 e o SW1 informam cada evento a um servidor syslog, e um PC lê os dados deles por SNMP.

**Seção:** 5. IA, operações e gerência de rede · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 5.4 (SNMP), 5.6 (Mensagens de syslog).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.4 (SNMP), 4.5 (Syslog).

## O que você aprende

- Enviar mensagens de log com horário para um servidor
- Abrir um equipamento ao SNMP com uma comunidade de leitura e outra de escrita
- Saber para que serve cada um: o syslog avisa eventos, o SNMP responde perguntas

## Download

| Arquivo | O que é |
|---|---|
| [`snmp-and-syslog-start.pkt`](../../5-ai-and-network-operations/36-snmp-and-syslog/snmp-and-syslog-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`snmp-and-syslog-solution.pkt`](../../5-ai-and-network-operations/36-snmp-and-syslog/snmp-and-syslog-solution.pkt) | O laboratório pronto |
| [`snmp-and-syslog-broken.pkt`](../../5-ai-and-network-operations/36-snmp-and-syslog/snmp-and-syslog-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20SNMP%20and%20syslog.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV-LOG%20and%20a%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV-LOG%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20Loopback0%20is%2010.1.1.1%2F32.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1.%20SRV-LOG%20is%20192.168.1.10%20and%20PC-ADMIN%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV-LOG%20runs%20the%20syslog%20service.%20R1%20and%20SW1%20send%20their%20log%20messages%20to%20192.168.1.10%20with%20logging%20trap%20debugging%2C%20and%20stamp%20them%20with%20service%20timestamps%20log%20datetime%20msec.%20R1%20and%20SW1%20have%20the%20SNMP%20read-only%20community%20NetRead%20and%20the%20read-write%20community%20NetWrite.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=36-snmp-and-syslog-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV-LOG | Server-PT | Server |
| PC-ADMIN | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN 192.168.1.0/24: R1 G0/0 .1, a interface Vlan1 do SW1 .2 com `ip default-gateway 192.168.1.1`, SRV-LOG .10 e PC-ADMIN .11, os dois hosts com o gateway 192.168.1.1. Dê ao R1 a Loopback0 10.1.1.1/32.
2. No SRV-LOG, Services > SYSLOG, confira se o serviço está em On.
3. No R1 e no SW1, `service timestamps log datetime msec`, `logging host 192.168.1.10` e `logging trap debugging`.
4. No R1 e no SW1, `snmp-server community NetRead ro` e `snmp-server community NetWrite rw`.
5. No R1, desligue a Loopback0 e ligue de novo, e olhe o SRV-LOG.
6. No PC-ADMIN, Desktop > MIB Browser, peça ao R1 o nome dele: endereço 192.168.1.1, Advanced com a comunidade de leitura NetRead, OID `.1.3.6.1.2.1.1.5.0`, operação Get, GO.

## Confira seu trabalho

1. No R1: `interface loopback0`, `shutdown` e depois `no shutdown`. No SRV-LOG, Services > SYSLOG. Mensagens de 192.168.1.1 dizendo que a Loopback0 mudou de estado, cada uma com o seu horário.

   ![No Packet Tracer: Confira seu trabalho 1](../../5-ai-and-network-operations/36-snmp-and-syslog/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../5-ai-and-network-operations/36-snmp-and-syslog/images/check-1b.png)

2. No R1: `show logging`. Trap logging no nível debugging, enviado para 192.168.1.10.

   ![No Packet Tracer: Confira seu trabalho 2](../../5-ai-and-network-operations/36-snmp-and-syslog/images/check-2.png)

## Pegadinhas comuns da prova

- A severidade do syslog vai de 0 (emergency) a 7 (debugging). O `logging trap` envia aquele nível e todos os números menores.
- Uma comunidade só de leitura permite Get, mas não Set. O SNMPv2c a envia em texto claro.

<details>
<summary>Dicas</summary>

- No MIB Browser, as comunidades ficam atrás do botão Advanced.
- O OID que termina em 1.5.0 é o sysName, o hostname.
- Qualquer mudança de interface gera uma mensagem syslog, então a Loopback0 serve para testar sem risco.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
service timestamps log datetime msec
!
interface Loopback0
 ip address 10.1.1.1 255.255.255.255
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
logging host 192.168.1.10
logging trap debugging
!
snmp-server community NetRead RO
snmp-server community NetWrite RW
!
end
```

**SW1**

```
hostname SW1
service timestamps log datetime msec
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
logging host 192.168.1.10
logging trap debugging
!
snmp-server community NetRead RO
snmp-server community NetWrite RW
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** Desligue e ligue a Loopback0 do R1: nada de 192.168.1.1 chega ao SRV-LOG. O console do R1 diz Logging to host 192.168.1.100. **Correção:** No R1, `no logging host 192.168.1.100` e `logging host 192.168.1.10`.

   ![Sintoma 1](../../5-ai-and-network-operations/36-snmp-and-syslog/images/fault-1.png)

   ![Sintoma 1](../../5-ai-and-network-operations/36-snmp-and-syslog/images/fault-1b.png)

2. **Sintoma:** O SW1 não tem a comunidade de leitura NetRead. `show running-config | include snmp` no SW1 mostra NetRaed. **Correção:** No SW1, `no snmp-server community NetRaed` e `snmp-server community NetRead ro`.

   ![Sintoma 2](../../5-ai-and-network-operations/36-snmp-and-syslog/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../49-projeto-banco-matriz-e-agencias/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../50-redes-baseadas-em-controladora-network-controller/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20SNMP%20and%20syslog.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV-LOG%20and%20a%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV-LOG%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20Loopback0%20is%2010.1.1.1%2F32.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1.%20SRV-LOG%20is%20192.168.1.10%20and%20PC-ADMIN%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV-LOG%20runs%20the%20syslog%20service.%20R1%20and%20SW1%20send%20their%20log%20messages%20to%20192.168.1.10%20with%20logging%20trap%20debugging%2C%20and%20stamp%20them%20with%20service%20timestamps%20log%20datetime%20msec.%20R1%20and%20SW1%20have%20the%20SNMP%20read-only%20community%20NetRead%20and%20the%20read-write%20community%20NetWrite.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=36-snmp-and-syslog-bottom).
