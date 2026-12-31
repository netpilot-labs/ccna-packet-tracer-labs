# 53. Root guard e storm control: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/53-root-guard-storm-control/) · [Español](../../es/53-root-guard-y-storm-control/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, SW2, SW3, PC1, PC2, PC3](../../2-switching-and-network-access/53-root-guard-storm-control/images/topology.png)

Três switches em linha: o root guard impede que o último vire a raiz do spanning tree, e o storm control limita os broadcasts nas portas dos PCs.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 2.5.d (Root guard e BPDU guard), 4.7.c (Storm control).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.5 (Rapid PVST+).

## O que você aprende

- Colocar o root guard na porta certa, a que nunca deve levar à raiz
- Ver uma porta ficar root-inconsistent e voltar sozinha
- Limitar o tráfego de broadcast em uma porta de acesso com `storm-control broadcast level`

## Download

| Arquivo | O que é |
|---|---|
| [`root-guard-storm-control-start.pkt`](../../2-switching-and-network-access/53-root-guard-storm-control/root-guard-storm-control-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`root-guard-storm-control-solution.pkt`](../../2-switching-and-network-access/53-root-guard-storm-control/root-guard-storm-control-solution.pkt) | O laboratório pronto |
| [`root-guard-storm-control-broken.pkt`](../../2-switching-and-network-access/53-root-guard-storm-control/root-guard-storm-control-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20switch%20protection%20lab%20with%20root%20guard%20and%20storm%20control.%20Three%202960%20switches%20in%20a%20line%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%20and%20SW2%20G0%2F2%20to%20SW3%20G0%2F1%2C%20both%20links%20802.1Q%20trunks.%20VLAN%2010%20USERS%20%28192.168.10.0%2F24%29%20on%20all%20three%20switches.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20the%20root%20for%20VLAN%2010%20with%20priority%204096.%20SW2%20G0%2F2%20has%20spanning-tree%20guard%20root.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20at%20192.168.10.12%20and%20PC3%20on%20SW3%20F0%2F1%20at%20192.168.10.13.%20Every%20PC%20port%20is%20an%20access%20port%20in%20VLAN%2010%20with%20spanning-tree%20portfast%2C%20spanning-tree%20bpduguard%20enable%20and%20storm-control%20broadcast%20level%2010.%20Every%20PC%20pings%20the%20other%20two.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=53-root-guard-storm-control-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Nos três switches, crie a VLAN 10 USERS e configure `spanning-tree mode rapid-pvst`.
2. Configure SW1 G0/1, SW2 G0/1, SW2 G0/2 e SW3 G0/1 como trunks 802.1Q.
3. Faça do SW1 a raiz da VLAN 10 com prioridade 4096.
4. No SW2 G0/2, a porta para o SW3, adicione `spanning-tree guard root`.
5. Configure a F0/1 de cada switch como porta de acesso na VLAN 10 com PortFast, BPDU guard e `storm-control broadcast level 10`.
6. Dê ao PC1 192.168.10.11, ao PC2 192.168.10.12 e ao PC3 192.168.10.13, todos /24, e faça ping entre eles.
7. Tente tomar o controle: no SW3, `spanning-tree vlan 10 priority 0`. Observe o SW2 G0/2 e desfaça com `no spanning-tree vlan 10 priority`.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ping 192.168.10.12` e depois `ping 192.168.10.13`. Resposta do PC2 e do PC3.

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/53-root-guard-storm-control/images/check-1.png)

2. No SW2: `show spanning-tree vlan 10`. A raiz tem prioridade 4106 (4096 mais a VLAN 10) e é alcançada pela G0/1. A G0/2 é uma porta designada em forwarding.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/53-root-guard-storm-control/images/check-2.png)

3. No SW3, em modo de configuração: `spanning-tree vlan 10 priority 0`. Depois no SW2: `show spanning-tree vlan 10`. O SW2 registra `%SPANTREE-2-ROOTGUARDBLOCK` para a porta 0/2, a G0/2 passa para BLK e o SW1 continua sendo a raiz. O Packet Tracer 9.0.1 deixa vazia aqui a lista do `show spanning-tree inconsistentports`, onde um switch real mostra a G0/2. Desfaça no SW3 com `no spanning-tree vlan 10 priority`.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/53-root-guard-storm-control/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/53-root-guard-storm-control/images/check-3b.png)

## Pegadinhas comuns da prova

- O BPDU guard desliga uma porta com qualquer BPDU. O root guard deixa as BPDUs passarem e só bloqueia quando uma anuncia uma raiz melhor.
- `storm-control broadcast level 100` não define limite nenhum.

<details>
<summary>Dicas</summary>

- O root guard vai nas portas que se afastam da raiz, nunca na porta que leva a ela.
- Uma porta root-inconsistent não precisa de `shutdown` e `no shutdown`: ela volta quando as BPDUs melhores param de chegar.
- A prioridade do bridge ID aparece com o número da VLAN somado: 4096 vira 4106 na VLAN 10.

</details>

<details>
<summary>Configurações completas da solução</summary>

**SW1**

```
hostname SW1
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 4096
vlan 10
 name USERS
interface GigabitEthernet0/1
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 storm-control broadcast level 10
```

**SW2**

```
hostname SW2
spanning-tree mode rapid-pvst
vlan 10
 name USERS
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
 spanning-tree guard root
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 storm-control broadcast level 10
```

**SW3**

```
hostname SW3
spanning-tree mode rapid-pvst
vlan 10
 name USERS
interface GigabitEthernet0/1
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 storm-control broadcast level 10
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O SW2 diz que é a raiz da VLAN 10, e `show spanning-tree inconsistentports` nele mostra a G0/1. No Packet Tracer 9.0.1 o PC1 ainda pinga o PC2 e o PC3 pela porta bloqueada. Em switches reais esses pings falham. **Correção:** No SW2, `no spanning-tree guard root` na G0/1 e `spanning-tree guard root` na G0/2.

   ![Sintoma 1](../../2-switching-and-network-access/53-root-guard-storm-control/images/fault-1.png)

   ![Sintoma 1](../../2-switching-and-network-access/53-root-guard-storm-control/images/fault-1b.png)

2. **Sintoma:** No SW2, `show running-config` não tem nenhuma linha de storm-control na F0/1. O Packet Tracer não mostra `storm-control broadcast level 100`, que é não ter limite, então uma tempestade de broadcast do PC2 nunca é descartada. **Correção:** No SW2 F0/1, `storm-control broadcast level 10`.

   ![Sintoma 2](../../2-switching-and-network-access/53-root-guard-storm-control/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../15-rapid-pvst-root-bridge-portfast-bpdu-guard/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../16-etherchannel-lacp-camada-2-e-camada-3/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20switch%20protection%20lab%20with%20root%20guard%20and%20storm%20control.%20Three%202960%20switches%20in%20a%20line%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%20and%20SW2%20G0%2F2%20to%20SW3%20G0%2F1%2C%20both%20links%20802.1Q%20trunks.%20VLAN%2010%20USERS%20%28192.168.10.0%2F24%29%20on%20all%20three%20switches.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20the%20root%20for%20VLAN%2010%20with%20priority%204096.%20SW2%20G0%2F2%20has%20spanning-tree%20guard%20root.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20at%20192.168.10.12%20and%20PC3%20on%20SW3%20F0%2F1%20at%20192.168.10.13.%20Every%20PC%20port%20is%20an%20access%20port%20in%20VLAN%2010%20with%20spanning-tree%20portfast%2C%20spanning-tree%20bpduguard%20enable%20and%20storm-control%20broadcast%20level%2010.%20Every%20PC%20pings%20the%20other%20two.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=53-root-guard-storm-control-bottom).
