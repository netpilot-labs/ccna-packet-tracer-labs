# 21. Ler a tabela de roteamento: códigos, AD, métrica e correspondência do prefixo mais longo: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/21-routing-table-longest-prefix-match/) · [Español](../../es/21-tabla-de-enrutamiento-prefijo-mas-largo/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, R3, SW1, SW2, SW3, PC1, PC2, PC3](../../3-ip-routing/21-routing-table-longest-prefix-match/images/topology.png)

Três roteadores 2911 em que um destino casa com duas rotas: uma /24 do OSPF pelo R2 e uma /16 estática pelo R3. Ganha o prefixo mais longo, seja qual for a distância administrativa.

**Seção:** 3. Roteamento IP · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 3.1 (Tabela de roteamento).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 3.1 (Tabela de roteamento), 3.2 (Decisões de encaminhamento).

## O que você aprende

- Ler os códigos, a distância administrativa e a métrica em `show ip route`
- Prever qual rota um pacote segue quando duas rotas casam: ganha o prefixo mais longo
- Seguir um caminho salto a salto com `tracert`

## Download

| Arquivo | O que é |
|---|---|
| [`routing-table-longest-prefix-match-start.pkt`](../../3-ip-routing/21-routing-table-longest-prefix-match/routing-table-longest-prefix-match-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`routing-table-longest-prefix-match-solution.pkt`](../../3-ip-routing/21-routing-table-longest-prefix-match/routing-table-longest-prefix-match-solution.pkt) | O laboratório pronto |
| [`routing-table-longest-prefix-match-broken.pkt`](../../3-ip-routing/21-routing-table-longest-prefix-match/routing-table-longest-prefix-match-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20reading%20the%20routing%20table%20and%20longest%20prefix%20match.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R1%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%20with%20one%20PC%20on%20the%20switch%20F0%2F1%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%2C%20R2%20LAN%2010.1.1.0%2F24%20with%20PC2%20at%2010.1.1.10%2C%20R3%20LAN%2010.1.2.0%2F24%20with%20PC3%20at%2010.1.2.10.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20R1%20and%20R2%20run%20OSPF%20process%201%20area%200%20on%20the%2010.0.12.0%2F30%20link%20and%20their%20LANs.%20R1%20has%20the%20static%20route%2010.1.0.0%2F16%20via%2010.0.13.2%20and%20R3%20the%20static%20route%20192.168.1.0%2F24%20via%2010.0.13.1.%20PC1%20must%20reach%20PC2%20through%20R2%20and%20PC3%20through%20R3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=21-routing-table-longest-prefix-match-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece os enlaces: R1 G0/0 10.0.12.1/30 e R2 G0/0 10.0.12.2/30, R1 G0/1 10.0.13.1/30 e R3 G0/0 10.0.13.2/30.
2. Enderece as LANs na G0/2: R1 192.168.1.1/24, R2 10.1.1.1/24, R3 10.1.2.1/24. Dê ao PC1 192.168.1.10, ao PC2 10.1.1.10 e ao PC3 10.1.2.10, cada um com o .1 do seu roteador como gateway.
3. Rode o OSPF processo 1 área 0 no R1 e no R2 para 10.0.12.0/30 e as suas LANs.
4. No R1, `ip route 10.1.0.0 255.255.0.0 10.0.13.2`. No R3, `ip route 192.168.1.0 255.255.255.0 10.0.13.1`.
5. Antes de testar, anote qual caminho você espera que o PC1 siga até 10.1.1.10 e até 10.1.2.10.

## Confira seu trabalho

1. No R1: `show ip route`. Rotas C e L para cada rede conectada, O 10.1.1.0/24 [110/2] via 10.0.12.2 e S 10.1.0.0/16 [1/0] via 10.0.13.2.

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/21-routing-table-longest-prefix-match/images/check-1.png)

2. No PC1, Desktop > Command Prompt: `tracert 10.1.1.10`. O segundo salto é 10.0.12.2 (R2): a /24 vence a /16, embora a distância 110 do OSPF seja maior que o 1 da rota estática.

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/21-routing-table-longest-prefix-match/images/check-2.png)

3. No PC1: `tracert 10.1.2.10`. O segundo salto é 10.0.13.2 (R3): só a /16 casa com 10.1.2.10.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/21-routing-table-longest-prefix-match/images/check-3.png)

## Pegadinhas comuns da prova

- Uma distância administrativa menor não vence um prefixo mais longo.
- As rotas L são os endereços do próprio roteador como /32, não redes para onde se possa rotear.

<details>
<summary>Dicas</summary>

- A distância administrativa só desempata rotas para o mesmo prefixo com o mesmo tamanho. Um prefixo mais longo é outra rota.
- Em `[110/2]` o primeiro número é a distância administrativa e o segundo a métrica.
- `show ip route ospf` e `show ip route static` mostram uma origem por vez.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
interface GigabitEthernet0/0
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 10.0.13.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 192.168.1.1 255.255.255.0
 no shutdown
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
ip route 10.1.0.0 255.255.0.0 10.0.13.2
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 10.1.1.1 255.255.255.0
 no shutdown
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.1.1.0 0.0.0.255 area 0
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
interface GigabitEthernet0/0
 ip address 10.0.13.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/2
 ip address 10.1.2.1 255.255.255.0
 no shutdown
ip route 192.168.1.0 255.255.255.0 10.0.13.1
```

**SW1**

```
hostname SW1
```

**SW2**

```
hostname SW2
```

**SW3**

```
hostname SW3
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** No R1, `show ip route` não tem rota O para 10.1.1.0/24, e `tracert 10.1.1.10` a partir do PC1 mostra 192.168.1.1 e depois só `Request timed out.`: os pacotes agora seguem a /16 até o R3, que não tem rota de volta para o PC1 até você corrigir a falha 2. **Correção:** No R2, adicione `network 10.1.1.0 0.0.0.255 area 0` em `router ospf 1`.

   ![Sintoma 1](../../3-ip-routing/21-routing-table-longest-prefix-match/images/fault-1.png)

   ![Sintoma 1](../../3-ip-routing/21-routing-table-longest-prefix-match/images/fault-1b.png)

2. **Sintoma:** O PC1 não pinga o PC3, e o R1 pinga. No R3, `show ip route static` mostra 192.168.10.0/24 e nenhuma rota para 192.168.1.0/24. **Correção:** No R3, `no ip route 192.168.10.0 255.255.255.0 10.0.13.1` e `ip route 192.168.1.0 255.255.255.0 10.0.13.1`.

   ![Sintoma 2](../../3-ip-routing/21-routing-table-longest-prefix-match/images/fault-2.png)

   ![Sintoma 2](../../3-ip-routing/21-routing-table-longest-prefix-match/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../20-projeto-campus-vlans-hsrp-etherchannel-dhcp/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../22-rotas-estaticas-ipv4-rede-host-padrao/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20reading%20the%20routing%20table%20and%20longest%20prefix%20match.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R1%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%20with%20one%20PC%20on%20the%20switch%20F0%2F1%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%2C%20R2%20LAN%2010.1.1.0%2F24%20with%20PC2%20at%2010.1.1.10%2C%20R3%20LAN%2010.1.2.0%2F24%20with%20PC3%20at%2010.1.2.10.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20R1%20and%20R2%20run%20OSPF%20process%201%20area%200%20on%20the%2010.0.12.0%2F30%20link%20and%20their%20LANs.%20R1%20has%20the%20static%20route%2010.1.0.0%2F16%20via%2010.0.13.2%20and%20R3%20the%20static%20route%20192.168.1.0%2F24%20via%2010.0.13.1.%20PC1%20must%20reach%20PC2%20through%20R2%20and%20PC3%20through%20R3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=21-routing-table-longest-prefix-match-bottom).
