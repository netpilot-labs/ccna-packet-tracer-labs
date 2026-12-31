# 37. QoS: classificar e marcar o tráfego de voz: laboratório do Cisco Packet Tracer (.pkt)

[English](../../foundations/37-qos-classification-marking/) · [Español](../../es/37-qos-clasificacion-y-marcado/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, SW1, SW2, SRV1, PC-DATA, PC-VOICE](../../foundations/37-qos-classification-marking/images/topology.png)

O R1 separa o tráfego em voz e web, marca cada um com o seu próprio valor DSCP e dá à voz a fila prioritária no enlace para o R2. O PC-VOICE faz o papel de um telefone IP, para você enviar tráfego da classe de voz com um ping.

**Seção:** Fundamentos · **Nível:** ⭐⭐⭐ · **Tempo:** uns 40 minutos

**CCNA 200-301 v2.0:** Não aparece nos tópicos da v2.0: continua sendo a base.

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.7 (QoS por salto).

## O que você aprende

- Classificar tráfego com uma lista de acesso e com `match protocol`
- Marcá-lo com DSCP em um policy map
- Ler os contadores de `show policy-map interface`

## Download

| Arquivo | O que é |
|---|---|
| [`qos-classification-marking-start.pkt`](../../foundations/37-qos-classification-marking/qos-classification-marking-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`qos-classification-marking-solution.pkt`](../../foundations/37-qos-classification-marking/qos-classification-marking-solution.pkt) | O laboratório pronto |
| [`qos-classification-marking-broken.pkt`](../../foundations/37-qos-classification-marking/qos-classification-marking-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20QoS%20classification%20and%20marking.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20two%20PCs%20PC-DATA%20and%20PC-VOICE%2C%20and%20a%20server%20SRV1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC-DATA%20on%20SW1%20F0%2F1.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC-VOICE%20on%20SW2%20F0%2F1.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SRV1.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20PC-DATA%20is%20192.168.10.11%20with%20the%20gateway%20192.168.10.1.%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20PC-VOICE%20is%20192.168.20.11%20with%20the%20gateway%20192.168.20.1.%20R1%20G0%2F2%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20G0%2F1%20is%20192.168.30.1%2F24%20and%20SRV1%20is%20192.168.30.10%20with%20the%20gateway%20192.168.30.1%20and%20its%20web%20service%20on.%20R1%20has%20a%20default%20route%20to%2010.0.12.2%20and%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20On%20R1%2C%20extended%20access%20list%20101%20permits%20ip%20from%20192.168.20.0%200.0.0.255%20to%20any.%20Class%20map%20VOICE%20%28match-all%29%20matches%20access%20group%20101%2C%20and%20class%20map%20WEB%20%28match-all%29%20matches%20protocol%20http.%20Policy%20map%20MARK-OUT%20sets%20ip%20dscp%20ef%20and%20priority%201000%20in%20class%20VOICE%2C%20and%20sets%20ip%20dscp%20af31%20and%20bandwidth%202000%20in%20class%20WEB.%20The%20service%20policy%20MARK-OUT%20is%20applied%20outbound%20on%20R1%20G0%2F2.%20No%20other%20QoS.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=37-qos-classification-marking-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC-DATA | PC-PT | PC |
| PC-VOICE | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece o R1: G0/0 192.168.10.1/24, G0/1 192.168.20.1/24 e G0/2 10.0.12.1/30. Enderece o R2: G0/0 10.0.12.2/30 e G0/1 192.168.30.1/24. O PC-DATA é 192.168.10.11, o PC-VOICE 192.168.20.11 e o SRV1 192.168.30.10, cada um com o .1 da sua rede como gateway.
2. No R1, `ip route 0.0.0.0 0.0.0.0 10.0.12.2`. No R2, `ip route 0.0.0.0 0.0.0.0 10.0.12.1`.
3. No R1, `access-list 101 permit ip 192.168.20.0 0.0.0.255 any`. Depois `class-map match-all VOICE` com `match access-group 101`, e `class-map match-all WEB` com `match protocol http`.
4. No R1, `policy-map MARK-OUT`: classe VOICE com `set ip dscp ef` e `priority 1000`, classe WEB com `set ip dscp af31` e `bandwidth 2000`.
5. Na G0/2 do R1, `service-policy output MARK-OUT`.

## Confira seu trabalho

1. No PC-VOICE, Desktop > Command Prompt: `ping 192.168.30.10`. Depois no R1: `show policy-map interface g0/2`. A classe VOICE conta pacotes e marca dscp ef. O primeiro ping ou os dois primeiros podem se perder.

   ![No Packet Tracer: Confira seu trabalho 1](../../foundations/37-qos-classification-marking/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../foundations/37-qos-classification-marking/images/check-1b.png)

2. No PC-DATA, Desktop > Web Browser: `http://192.168.30.10`. Depois de novo `show policy-map interface g0/2` no R1. A classe WEB conta pacotes e marca dscp af31.

   ![No Packet Tracer: Confira seu trabalho 2](../../foundations/37-qos-classification-marking/images/check-2.png)

   ![No Packet Tracer: Confira seu trabalho 2](../../foundations/37-qos-classification-marking/images/check-2b.png)

3. No modo Simulation, pingue de novo o SRV1 a partir do PC-VOICE e abra o pacote no R2, Inbound PDU Details. O cabeçalho IP mostra DSCP:0x2e. É 46 em decimal, o valor chamado EF.

   ![No Packet Tracer: Confira seu trabalho 3](../../foundations/37-qos-classification-marking/images/check-3.png)

## Pegadinhas comuns da prova

- EF é DSCP 46 e é para voz. Em AF31, o 3 é a classe e o 1 é a preferência de descarte.
- `priority` dá a uma classe pouco atraso e um limite. `bandwidth` dá a ela uma parte garantida.

<details>
<summary>Dicas</summary>

- A ordem é class map, policy map, service policy: separar, agir, aplicar.
- O tráfego que nenhuma classe reconhece cai na class-default, sem marca.
- Um contador em zero significa que a classe nunca casou: olhe primeiro a lista de acesso.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
access-list 101 permit ip 192.168.20.0 0.0.0.255 any
!
class-map match-all VOICE
 match access-group 101
class-map match-all WEB
 match protocol http
!
policy-map MARK-OUT
 class VOICE
  set ip dscp ef
  priority 1000
 class WEB
  set ip dscp af31
  bandwidth 2000
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.12.1 255.255.255.252
 service-policy output MARK-OUT
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.2
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.30.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.1
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** Os pings do PC-VOICE funcionam, mas a classe VOICE fica em 0 pacotes e a class-default os conta. `show access-lists` no R1 permite 192.168.200.0. **Correção:** No R1, `no access-list 101` e `access-list 101 permit ip 192.168.20.0 0.0.0.255 any`.

   ![Sintoma 1](../../foundations/37-qos-classification-marking/images/fault-1.png)

   ![Sintoma 1](../../foundations/37-qos-classification-marking/images/fault-1b.png)

2. **Sintoma:** Abra a página web do SRV1 a partir do PC-DATA: `show policy-map interface g0/2` no R1 mostra a classe WEB marcando dscp af11. **Correção:** No R1, `policy-map MARK-OUT`, `class WEB`, `no set ip dscp af11` e `set ip dscp af31`.

   ![Sintoma 2](../../foundations/37-qos-classification-marking/images/fault-2.png)

   ![Sintoma 2](../../foundations/37-qos-classification-marking/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../32-ntp-cliente-servidor/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../38-backup-de-configuracao-tftp-ftp/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20QoS%20classification%20and%20marking.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20two%20PCs%20PC-DATA%20and%20PC-VOICE%2C%20and%20a%20server%20SRV1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC-DATA%20on%20SW1%20F0%2F1.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC-VOICE%20on%20SW2%20F0%2F1.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SRV1.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20PC-DATA%20is%20192.168.10.11%20with%20the%20gateway%20192.168.10.1.%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20PC-VOICE%20is%20192.168.20.11%20with%20the%20gateway%20192.168.20.1.%20R1%20G0%2F2%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20G0%2F1%20is%20192.168.30.1%2F24%20and%20SRV1%20is%20192.168.30.10%20with%20the%20gateway%20192.168.30.1%20and%20its%20web%20service%20on.%20R1%20has%20a%20default%20route%20to%2010.0.12.2%20and%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20On%20R1%2C%20extended%20access%20list%20101%20permits%20ip%20from%20192.168.20.0%200.0.0.255%20to%20any.%20Class%20map%20VOICE%20%28match-all%29%20matches%20access%20group%20101%2C%20and%20class%20map%20WEB%20%28match-all%29%20matches%20protocol%20http.%20Policy%20map%20MARK-OUT%20sets%20ip%20dscp%20ef%20and%20priority%201000%20in%20class%20VOICE%2C%20and%20sets%20ip%20dscp%20af31%20and%20bandwidth%202000%20in%20class%20WEB.%20The%20service%20policy%20MARK-OUT%20is%20applied%20outbound%20on%20R1%20G0%2F2.%20No%20other%20QoS.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=37-qos-classification-marking-bottom).
