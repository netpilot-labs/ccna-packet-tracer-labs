# 27. OSPF: uma rota padrão, interfaces passivas e custo: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/27-ospf-default-route-passive-interfaces/) · [Español](../../es/27-ospf-ruta-por-defecto-interfaces-pasivas/) · Português

![Área de trabalho do Packet Tracer do laboratório: ISP, R1, R2, R3, SW2, SW3, PC2, PC3](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/topology.png)

Um roteador de borda passa para o OSPF a sua rota padrão para o ISP, as interfaces LAN são passivas e um custo de interface manda o tráfego de um roteador pelo caminho mais longo.

**Seção:** 3. Roteamento IP · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 3.1 (Tabela de roteamento), 3.3 (OSPFv2 e OSPFv3 de área única).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 3.1 (Tabela de roteamento), 3.4 (OSPFv2 de área única).

## O que você aprende

- Anunciar uma rota padrão no OSPF com `default-information originate`
- Parar os hellos do OSPF nas interfaces LAN com `passive-interface`
- Mudar o caminho que o OSPF escolhe com `ip ospf cost`

## Download

| Arquivo | O que é |
|---|---|
| [`ospf-default-route-passive-interfaces-start.pkt`](../../3-ip-routing/27-ospf-default-route-passive-interfaces/ospf-default-route-passive-interfaces-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ospf-default-route-passive-interfaces-solution.pkt`](../../3-ip-routing/27-ospf-default-route-passive-interfaces/ospf-default-route-passive-interfaces-solution.pkt) | O laboratório pronto |
| [`ospf-default-route-passive-interfaces-broken.pkt`](../../3-ip-routing/27-ospf-default-route-passive-interfaces/ospf-default-route-passive-interfaces-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20with%20a%20default%20route%2C%20passive%20interfaces%20and%20cost.%20Four%202911%20routers%20ISP%2C%20R1%2C%20R2%20and%20R3.%20ISP%20G0%2F0%20to%20R1%20G0%2F0%20on%20203.0.113.0%2F30%20%28ISP%20.1%2C%20R1%20.2%29.%20ISP%20has%20Loopback0%208.8.8.8%2F32%20and%20the%20static%20route%20192.168.0.0%2F16%20via%20203.0.113.2.%20R1%20G0%2F1%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%2C%20R1%20G0%2F2%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20their%2010.0.x.x%20links%20and%20LANs%20but%20not%20toward%20the%20ISP%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3.%20R1%20has%20a%20static%20default%20route%20via%20203.0.113.1%20and%20advertises%20it%20into%20OSPF%20with%20default-information%20originate.%20R2%20G0%2F2%20and%20R3%20G0%2F2%20are%20passive%20interfaces.%20R2%20G0%2F0%20has%20OSPF%20cost%20100%2C%20so%20R2%20reaches%20R1%20through%20R3.%20PC2%20and%20PC3%20must%20ping%208.8.8.8.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=27-ospf-default-route-passive-interfaces-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP | 2911 | Router |
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece ISP G0/0 203.0.113.1/30 e R1 G0/0 203.0.113.2/30. No ISP, Loopback0 8.8.8.8/32 e `ip route 192.168.0.0 255.255.0.0 203.0.113.2`.
2. Enderece o triângulo: R1 G0/1 10.0.12.1/30 para R2 G0/0 .2, R1 G0/2 10.0.13.1/30 para R3 G0/0 .2, R2 G0/1 10.0.23.1/30 para R3 G0/1 .2. R2 G0/2 192.168.2.1/24 e R3 G0/2 192.168.3.1/24. PC2 192.168.2.10 e PC3 192.168.3.10, gateway .1.
3. Rode o OSPF processo 1 área 0 no R1, R2 e R3 (router IDs 1.1.1.1, 2.2.2.2, 3.3.3.3) para os seus enlaces 10.0.x.x e as suas LANs, não para o enlace do ISP.
4. No R1, `ip route 0.0.0.0 0.0.0.0 203.0.113.1` e `default-information originate`. No R2 e no R3, `passive-interface g0/2`.
5. No R2 G0/0, `ip ospf cost 100`. Pingue 8.8.8.8 a partir dos dois PCs.

## Confira seu trabalho

1. No R2: `show ip route`. O*E2 0.0.0.0/0 via 10.0.23.2 (pelo R3, não pelo enlace direto com o R1) e Gateway of last resort 10.0.23.2.

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/check-1.png)

2. No R2: `show ip protocols`. Passive Interface(s): GigabitEthernet0/2, e os vizinhos 1.1.1.1 e 3.3.3.3 em Routing Information Sources.

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/check-2.png)

3. No PC2, Desktop > Command Prompt: `ping 8.8.8.8`. No PC3: `ping 8.8.8.8`. Os dois PCs recebem respostas de 8.8.8.8.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/check-3b.png)

## Pegadinhas comuns da prova

- Uma interface passiva num enlace entre roteadores derruba essa adjacência sem aviso.
- A rota padrão chega como rota externa, O*E2, não como O.

<details>
<summary>Dicas</summary>

- `default-information originate` só anuncia uma rota padrão que o roteador já tem na tabela.
- O custo do OSPF é definido por interface, no lado que envia o tráfego.
- `show ip ospf interface brief` mostra o custo e o número de vizinhos de cada interface.

</details>

<details>
<summary>Configurações completas da solução</summary>

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
!
interface Loopback0
 ip address 8.8.8.8 255.255.255.255
!
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
!
ip route 192.168.0.0 255.255.0.0 203.0.113.2
!
end
```

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.13.1 255.255.255.252
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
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
 ip ospf cost 100
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 passive-interface GigabitEthernet0/2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.2.0 0.0.0.255 area 0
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
 ip address 10.0.13.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 passive-interface GigabitEthernet0/2
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.255 area 0
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW3**

```
hostname SW3
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC2 e o PC3 não pingam 8.8.8.8, e o R2 e o R3 mostram Gateway of last resort is not set, embora todas as LANs se alcancem. **Correção:** No R1, em `router ospf 1`, `default-information originate`.

   ![Sintoma 1](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/fault-1.png)

   ![Sintoma 1](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/fault-1b.png)

2. **Sintoma:** O `show ip ospf neighbor` do R3 mostra só 1.1.1.1, e o R2 manda o tráfego para 192.168.3.0/24 pelo R1. `show ip protocols` no R3 mostra a GigabitEthernet0/1 como passiva. **Correção:** No R3, em `router ospf 1`, `no passive-interface g0/1` e `passive-interface g0/2`.

   ![Sintoma 2](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/fault-2.png)

   ![Sintoma 2](../../3-ip-routing/27-ospf-default-route-passive-interfaces/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../26-ospf-eleicao-dr-bdr-router-id/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../52-ospfv3-area-unica-ipv6/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20with%20a%20default%20route%2C%20passive%20interfaces%20and%20cost.%20Four%202911%20routers%20ISP%2C%20R1%2C%20R2%20and%20R3.%20ISP%20G0%2F0%20to%20R1%20G0%2F0%20on%20203.0.113.0%2F30%20%28ISP%20.1%2C%20R1%20.2%29.%20ISP%20has%20Loopback0%208.8.8.8%2F32%20and%20the%20static%20route%20192.168.0.0%2F16%20via%20203.0.113.2.%20R1%20G0%2F1%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%2C%20R1%20G0%2F2%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC3%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.3.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20their%2010.0.x.x%20links%20and%20LANs%20but%20not%20toward%20the%20ISP%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3.%20R1%20has%20a%20static%20default%20route%20via%20203.0.113.1%20and%20advertises%20it%20into%20OSPF%20with%20default-information%20originate.%20R2%20G0%2F2%20and%20R3%20G0%2F2%20are%20passive%20interfaces.%20R2%20G0%2F0%20has%20OSPF%20cost%20100%2C%20so%20R2%20reaches%20R1%20through%20R3.%20PC2%20and%20PC3%20must%20ping%208.8.8.8.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=27-ospf-default-route-passive-interfaces-bottom).
