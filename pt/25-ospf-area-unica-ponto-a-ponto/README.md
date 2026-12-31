# 25. OSPF de área única: vizinhos em enlaces ponto a ponto: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/25-ospf-single-area-point-to-point/) · [Español](../../es/25-ospf-area-unica-punto-a-punto/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, R3, SW1, SW3, PC1, PC3](../../3-ip-routing/25-ospf-single-area-point-to-point/images/topology.png)

Três roteadores 2911 em linha com OSPF de área única, enlaces ponto a ponto entre eles, router IDs fixos e interfaces LAN passivas.

**Seção:** 3. Roteamento IP · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 3.3 (OSPFv2 e OSPFv3 de área única).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 3.4 (OSPFv2 de área única).

## O que você aprende

- Ligar o OSPFv2 na área 0 e definir o router ID
- Colocar os enlaces Ethernet entre roteadores em ponto a ponto para que nenhum DR seja eleito
- Ler `show ip ospf neighbor` e as rotas O em `show ip route`

## Download

| Arquivo | O que é |
|---|---|
| [`ospf-single-area-point-to-point-start.pkt`](../../3-ip-routing/25-ospf-single-area-point-to-point/ospf-single-area-point-to-point-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ospf-single-area-point-to-point-solution.pkt`](../../3-ip-routing/25-ospf-single-area-point-to-point/ospf-single-area-point-to-point-solution.pkt) | O laboratório pronto |
| [`ospf-single-area-point-to-point-broken.pkt`](../../3-ip-routing/25-ospf-single-area-point-to-point/ospf-single-area-point-to-point-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20single-area%20OSPF%20on%20point-to-point%20links.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%2C%20ip%20ospf%20network%20point-to-point%20on%20all%20four%20router-to-router%20interfaces%2C%20and%20the%20two%20LAN%20interfaces%20passive.%20PC1%20must%20ping%20PC3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=25-ospf-single-area-point-to-point-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece os enlaces: R1 G0/0 10.0.12.1/30 e R2 G0/0 10.0.12.2/30, R2 G0/1 10.0.23.1/30 e R3 G0/0 10.0.23.2/30.
2. Enderece as LANs na G0/2: R1 192.168.1.1/24, R3 192.168.3.1/24. Dê ao PC1 192.168.1.10 e ao PC3 192.168.3.10 com gateway .1.
3. Em cada roteador, `router ospf 1` com o router ID 1.1.1.1, 2.2.2.2 ou 3.3.3.3, e cada interface na área 0: `ip ospf 1 area 0` na interface (o arquivo da solução) ou uma linha `network` em `router ospf 1` (o arquivo com falhas). As duas formas fazem o mesmo.
4. Nas quatro interfaces entre roteadores, `ip ospf network point-to-point`. Deixe passivas a G0/2 do R1 e a G0/2 do R3.
5. Pingue o PC3 a partir do PC1.

## Confira seu trabalho

1. No R2: `show ip ospf neighbor`. 1.1.1.1 e 3.3.3.3 no estado FULL/ - (sem DR nem BDR num enlace ponto a ponto).

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/25-ospf-single-area-point-to-point/images/check-1.png)

2. No R1: `show ip route ospf`. O 10.0.23.0/30 e O 192.168.3.0/24 via 10.0.12.2.

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/25-ospf-single-area-point-to-point/images/check-2.png)

3. No PC1, Desktop > Command Prompt: `ping 192.168.3.10`. Respostas do PC3. Os primeiros pings podem falhar enquanto os roteadores aprendem os endereços MAC (ARP): repita o ping.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/25-ospf-single-area-point-to-point/images/check-3.png)

## Pegadinhas comuns da prova

- As duas pontas de um enlace precisam usar o mesmo tipo de rede, ou as rotas podem falhar mesmo com o vizinho em FULL.
- Uma interface passiva continua anunciando a sua rede. Ela só para de enviar hellos.

<details>
<summary>Dicas</summary>

- Os vizinhos precisam combinar área, sub-rede, timers hello e dead, e tipo de rede.
- `show ip ospf interface g0/0` mostra o tipo de rede, os timers e a área.
- Reinicie o processo com `clear ip ospf process` depois de mudar um router ID.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 10.0.12.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.1.1 255.255.255.0
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/2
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
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
!
end
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
!
interface GigabitEthernet0/0
 ip address 10.0.23.2 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.0
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 passive-interface GigabitEthernet0/2
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW3**

```
hostname SW3
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O `show ip ospf neighbor` do R1 está vazio e o PC1 não pinga o PC3. `show ip ospf interface g0/0` no R2 mostra Hello 5. **Correção:** No R2 G0/0, `no ip ospf hello-interval 5` (volta para 10, como no R1).

   ![Sintoma 1](../../3-ip-routing/25-ospf-single-area-point-to-point/images/fault-1.png)

   ![Sintoma 1](../../3-ip-routing/25-ospf-single-area-point-to-point/images/fault-1b.png)

   ![Sintoma 1](../../3-ip-routing/25-ospf-single-area-point-to-point/images/fault-1c.png)

2. **Sintoma:** O `show ip ospf neighbor` do R3 está vazio, e o R2 não mostra vizinho na G0/1. No R3, `show ip ospf interface g0/0` diz Area 1. **Correção:** No R3, em `router ospf 1`, coloque 10.0.23.0 0.0.0.3 na área 0 em vez da área 1.

   ![Sintoma 2](../../3-ip-routing/25-ospf-single-area-point-to-point/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../24-roteamento-estatico-ipv6-slaac/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../26-ospf-eleicao-dr-bdr-router-id/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20single-area%20OSPF%20on%20point-to-point%20links.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%2C%20ip%20ospf%20network%20point-to-point%20on%20all%20four%20router-to-router%20interfaces%2C%20and%20the%20two%20LAN%20interfaces%20passive.%20PC1%20must%20ping%20PC3.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=25-ospf-single-area-point-to-point-bottom).
