# 15. Rapid PVST+: root bridge, papéis de porta, PortFast e BPDU guard: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/) · [Español](../../es/15-rapid-pvst-puente-raiz-portfast-bpdu-guard/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, SW2, SW3, PC1, PC2, PC3, PC4](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/topology.png)

Três switches 2960 em laço rodam Rapid PVST+ com um root bridge diferente por VLAN, e cada porta de PC tem PortFast e BPDU guard.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐⭐ · **Tempo:** uns 40 minutos

**CCNA 200-301 v2.0:** 2.5 (Rapid PVST+).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.5 (Rapid PVST+).

## O que você aprende

- Escolher o root bridge de cada VLAN pela prioridade
- Ler os papéis root, designated e alternate em `show spanning-tree`
- Proteger as portas de acesso com PortFast e BPDU guard

## Download

| Arquivo | O que é |
|---|---|
| [`rapid-pvst-root-bridge-portfast-bpdu-guard-start.pkt`](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/rapid-pvst-root-bridge-portfast-bpdu-guard-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`rapid-pvst-root-bridge-portfast-bpdu-guard-solution.pkt`](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/rapid-pvst-root-bridge-portfast-bpdu-guard-solution.pkt) | O laboratório pronto |
| [`rapid-pvst-root-bridge-portfast-bpdu-guard-broken.pkt`](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/rapid-pvst-root-bridge-portfast-bpdu-guard-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20Rapid%20PVST%2B%20lab.%20Three%202960%20switches%20in%20a%20triangle%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW3%20G0%2F1%2C%20SW2%20G0%2F2%20to%20SW3%20G0%2F2%2C%20every%20link%20an%20802.1Q%20trunk.%20VLAN%2010%20%28192.168.10.0%2F24%29%20and%20VLAN%2020%20%28192.168.20.0%2F24%29%20on%20all%20three.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20root%20for%20VLAN%2010%20with%20priority%204096%20and%20SW2%20is%20root%20for%20VLAN%2020%20with%20priority%204096.%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC3%20on%20SW3%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC4%20on%20SW3%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20Every%20PC%20port%20is%20an%20access%20port%20with%20spanning-tree%20portfast%20and%20spanning-tree%20bpduguard%20enable.%20PC1%20pings%20PC3%20and%20PC2%20pings%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=15-rapid-pvst-root-bridge-portfast-bpdu-guard-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Cabeie o triângulo e configure cada enlace entre switches como trunk.
2. Crie a VLAN 10 e a VLAN 20 em todos os três switches e coloque a porta de cada PC na sua VLAN.
3. Configure `spanning-tree mode rapid-pvst` em cada switch.
4. Faça do SW1 o root da VLAN 10 e do SW2 o root da VLAN 20 com prioridade 4096.
5. Em cada porta de PC, `spanning-tree portfast` e `spanning-tree bpduguard enable`.
6. Dê ao PC1 192.168.10.11, ao PC3 192.168.10.12, ao PC2 192.168.20.11 e ao PC4 192.168.20.12, todos /24, e faça ping do PC1 ao PC3 e do PC2 ao PC4.

## Confira seu trabalho

1. No SW3: `show spanning-tree vlan 10`. Spanning tree enabled protocol rstp, root ID com prioridade 4106 e o MAC do SW1, uma porta root e uma alternate (Altn BLK).

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/check-1.png)

2. No SW2: `show spanning-tree vlan 20`. This bridge is the root, prioridade 4116, as duas portas trunk designated em forwarding.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/check-2.png)

3. No PC1, Desktop > Command Prompt: `ping 192.168.10.12`. No PC2: `ping 192.168.20.12`. Resposta do PC3 e do PC4.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/check-3b.png)

## Pegadinhas comuns da prova

- `spanning-tree vlan 10 root primary` define a prioridade uma vez só. Um switch que recebe depois uma prioridade menor ainda toma o root.
- O BPDU guard põe a porta em err-disabled quando chega uma BPDU. Só o PortFast não faz isso.

<details>
<summary>Dicas</summary>

- Vence o menor bridge ID: primeiro a prioridade, depois o menor MAC.
- A prioridade que você define soma o número da VLAN, então 4096 aparece como 4106 na VLAN 10.
- A porta bloqueada fica no switch mais longe do root, no caminho com maior custo ou bridge ID.

</details>

<details>
<summary>Configurações completas da solução</summary>

**SW1**

```
hostname SW1
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
vlan 10
 name VLAN10
vlan 20
 name VLAN20
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

**SW2**

```
hostname SW2
spanning-tree mode rapid-pvst
spanning-tree vlan 20 priority 4096
spanning-tree vlan 10 priority 8192
vlan 10
 name VLAN10
vlan 20
 name VLAN20
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
```

**SW3**

```
hostname SW3
spanning-tree mode rapid-pvst
vlan 10
 name VLAN10
vlan 20
 name VLAN20
interface GigabitEthernet0/1
 switchport mode trunk
interface GigabitEthernet0/2
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** `show spanning-tree vlan 10` em todos os switches mostra o SW3 como root, e a porta bloqueada mudou de lugar. **Correção:** No SW3, `no spanning-tree vlan 10 priority 0` (o SW3 tomou o root com prioridade 0).

   ![Sintoma 1](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/fault-1.png)

   ![Sintoma 1](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/fault-1b.png)

2. **Sintoma:** `show spanning-tree` no SW1 diz protocol ieee, enquanto o SW2 e o SW3 dizem rstp. **Correção:** No SW1, `spanning-tree mode rapid-pvst`.

   ![Sintoma 2](../../2-switching-and-network-access/15-rapid-pvst-root-bridge-portfast-bpdu-guard/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../14-cdp-lldp-descoberta-de-vizinhos/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../53-root-guard-e-storm-control/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20Rapid%20PVST%2B%20lab.%20Three%202960%20switches%20in%20a%20triangle%3A%20SW1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW3%20G0%2F1%2C%20SW2%20G0%2F2%20to%20SW3%20G0%2F2%2C%20every%20link%20an%20802.1Q%20trunk.%20VLAN%2010%20%28192.168.10.0%2F24%29%20and%20VLAN%2020%20%28192.168.20.0%2F24%29%20on%20all%20three.%20spanning-tree%20mode%20rapid-pvst%20on%20every%20switch.%20SW1%20is%20root%20for%20VLAN%2010%20with%20priority%204096%20and%20SW2%20is%20root%20for%20VLAN%2020%20with%20priority%204096.%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC2%20on%20SW2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC3%20on%20SW3%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC4%20on%20SW3%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20Every%20PC%20port%20is%20an%20access%20port%20with%20spanning-tree%20portfast%20and%20spanning-tree%20bpduguard%20enable.%20PC1%20pings%20PC3%20and%20PC2%20pings%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=15-rapid-pvst-root-bridge-portfast-bpdu-guard-bottom).
