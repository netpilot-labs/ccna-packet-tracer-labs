# 52. OSPFv3 em uma área com IPv6: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/52-ospfv3-single-area-ipv6/) · [Español](../../es/52-ospfv3-area-unica-ipv6/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, R3, SW1, SW2, PC1, PC2](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/topology.png)

Três roteadores usam OSPFv2 para IPv4 e OSPFv3 para IPv6 ao mesmo tempo na área 0, para você comparar os dois linha por linha.

**Seção:** 3. Roteamento IP · **Nível:** ⭐⭐ · **Tempo:** uns 40 minutos

**CCNA 200-301 v2.0:** 1.4 (Endereçamento e prefixos IPv6), 3.3 (OSPFv2 e OSPFv3 de área única).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.8 (Endereçamento e prefixo IPv6), 3.4 (OSPFv2 de área única).

## O que você aprende

- Ativar o OSPFv3 em cada interface com `ipv6 ospf 1 area 0`
- Definir um router ID em um processo que não tem endereço IPv4 próprio
- Ler `show ipv6 ospf neighbor` e `show ipv6 route` ao lado das versões de IPv4

## Download

| Arquivo | O que é |
|---|---|
| [`ospfv3-single-area-ipv6-start.pkt`](../../3-ip-routing/52-ospfv3-single-area-ipv6/ospfv3-single-area-ipv6-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ospfv3-single-area-ipv6-solution.pkt`](../../3-ip-routing/52-ospfv3-single-area-ipv6/ospfv3-single-area-ipv6-solution.pkt) | O laboratório pronto |
| [`ospfv3-single-area-ipv6-broken.pkt`](../../3-ip-routing/52-ospfv3-single-area-ipv6/ospfv3-single-area-ipv6-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPFv3%20on%20an%20IPv6%20network%2C%20with%20OSPFv2%20beside%20it.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3%20in%20a%20line%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F2%20to%20R3%20G0%2F1.%20Two%202960%20switches%3A%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R3%20G0%2F0%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1.%20ipv6%20unicast-routing%20on%20every%20router.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%202001%3Adb8%3A1%3A%3A1%2F64%2C%20R3%20G0%2F0%20is%20192.168.3.1%2F24%20and%202001%3Adb8%3A3%3A%3A1%2F64.%20The%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20and%202001%3Adb8%3A12%3A%3A%2F64%20with%20R1%20on%20.1%20and%20%3A%3A1%20and%20R2%20on%20.2%20and%20%3A%3A2.%20The%20R2%20to%20R3%20link%20is%2010.0.23.0%2F30%20and%202001%3Adb8%3A23%3A%3A%2F64%20with%20R2%20on%20.1%20and%20%3A%3A2%20and%20R3%20on%20.2%20and%20%3A%3A3.%20OSPFv2%20process%201%20runs%20in%20area%200%20with%20network%20statements%20under%20router%20ospf%201.%20OSPFv3%20process%201%20runs%20in%20area%200%20with%20ipv6%20ospf%201%20area%200%20on%20every%20router%20interface.%20The%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%20are%20set%20in%20both%20processes.%20PC1%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1%20and%202001%3Adb8%3A1%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A1%3A%3A1.%20PC2%20is%20192.168.3.10%20with%20the%20gateway%20192.168.3.1%20and%202001%3Adb8%3A3%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A3%3A%3A1.%20PC1%20pings%20PC2%20over%20IPv4%20and%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=52-ospfv3-single-area-ipv6-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-16: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Em cada roteador, ative `ipv6 unicast-routing`.
2. Configure os endereços dos links: R1 G0/1 10.0.12.1/30 e 2001:db8:12::1/64, R2 G0/1 10.0.12.2/30 e 2001:db8:12::2/64, R2 G0/2 10.0.23.1/30 e 2001:db8:23::2/64, R3 G0/1 10.0.23.2/30 e 2001:db8:23::3/64. Ative cada interface.
3. Configure os endereços das LANs: R1 G0/0 192.168.1.1/24 e 2001:db8:1::1/64, R3 G0/0 192.168.3.1/24 e 2001:db8:3::1/64. Ative as duas.
4. Configure o processo 1 do OSPFv2 com comandos `network` na área 0 para cada rede, com os router IDs 1.1.1.1, 2.2.2.2 e 3.3.3.3.
5. Crie `ipv6 router ospf 1` com os mesmos router IDs e adicione `ipv6 ospf 1 area 0` a cada interface dos roteadores.
6. Dê ao PC1 192.168.1.10/24 e 2001:db8:1::10/64 com os gateways 192.168.1.1 e 2001:db8:1::1. Dê ao PC2 192.168.3.10/24 e 2001:db8:3::10/64 com os gateways 192.168.3.1 e 2001:db8:3::1.
7. Faça ping do PC1 para o PC2 por IPv4 e depois por IPv6.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ping 2001:db8:3::10`. Resposta do PC2. O primeiro ping pode falhar.

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/check-1.png)

2. No R2: `show ipv6 ospf neighbor`. Dois vizinhos, 1.1.1.1 pela G0/1 e 3.3.3.3 pela G0/2, os dois em FULL.

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/check-2.png)

3. No R1: `show ipv6 route`. Uma rota O para 2001:DB8:3::/64, com um próximo salto que começa com FE80.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/check-3.png)

## Pegadinhas comuns da prova

- O router ID do OSPFv3 continua sendo um número de 32 bits escrito como um endereço IPv4, mesmo em um roteador só com IPv6.
- OSPFv2 e OSPFv3 são dois processos: um vizinho em um não diz nada sobre o outro.

<details>
<summary>Dicas</summary>

- O OSPFv3 não tem comando `network`: cada interface entra com a própria linha `ipv6 ospf`.
- Os vizinhos do OSPFv3 falam pelos endereços link-local, por isso o próximo salto é um endereço FE80.
- Se o IPv4 funciona e o IPv6 não, compare primeiro `show ip ospf neighbor` com `show ipv6 ospf neighbor`.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 ipv6 address 2001:db8:1::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 ipv6 address 2001:db8:12::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 1.1.1.1
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
ipv6 unicast-routing
!
interface GigabitEthernet0/1
 ip address 10.0.12.2 255.255.255.252
 ipv6 address 2001:db8:12::2/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.23.1 255.255.255.252
 ipv6 address 2001:db8:23::2/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 2.2.2.2
!
end
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 ip address 192.168.3.1 255.255.255.0
 ipv6 address 2001:db8:3::1/64
 ipv6 ospf 1 area 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.23.2 255.255.255.252
 ipv6 address 2001:db8:23::3/64
 ipv6 ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 network 192.168.3.0 0.0.0.255 area 0
 network 10.0.23.0 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 3.3.3.3
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW2**

```
hostname SW2
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC1 pinga o PC2 por IPv4, mas não por IPv6. No R2, `show ip ospf neighbor` mostra R1 e R3, e `show ipv6 ospf neighbor` mostra só o R1. **Correção:** No R2 G0/2, `no ipv6 ospf hello-interval 5`, para os dois lados usarem 10 segundos.

   ![Sintoma 1](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/fault-1.png)

   ![Sintoma 1](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/fault-1b.png)

2. **Sintoma:** Depois dessa correção o IPv6 ainda falha. No R3, `show ipv6 route` não tem 2001:DB8:1::/64. **Correção:** No R1 G0/0, `ipv6 ospf 1 area 0`.

   ![Sintoma 2](../../3-ip-routing/52-ospfv3-single-area-ipv6/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../27-ospf-rota-padrao-interfaces-passivas/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../28-hsrp-redundancia-de-primeiro-salto/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPFv3%20on%20an%20IPv6%20network%2C%20with%20OSPFv2%20beside%20it.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3%20in%20a%20line%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F2%20to%20R3%20G0%2F1.%20Two%202960%20switches%3A%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R3%20G0%2F0%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1.%20ipv6%20unicast-routing%20on%20every%20router.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%202001%3Adb8%3A1%3A%3A1%2F64%2C%20R3%20G0%2F0%20is%20192.168.3.1%2F24%20and%202001%3Adb8%3A3%3A%3A1%2F64.%20The%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20and%202001%3Adb8%3A12%3A%3A%2F64%20with%20R1%20on%20.1%20and%20%3A%3A1%20and%20R2%20on%20.2%20and%20%3A%3A2.%20The%20R2%20to%20R3%20link%20is%2010.0.23.0%2F30%20and%202001%3Adb8%3A23%3A%3A%2F64%20with%20R2%20on%20.1%20and%20%3A%3A2%20and%20R3%20on%20.2%20and%20%3A%3A3.%20OSPFv2%20process%201%20runs%20in%20area%200%20with%20network%20statements%20under%20router%20ospf%201.%20OSPFv3%20process%201%20runs%20in%20area%200%20with%20ipv6%20ospf%201%20area%200%20on%20every%20router%20interface.%20The%20router%20IDs%201.1.1.1%2C%202.2.2.2%20and%203.3.3.3%20are%20set%20in%20both%20processes.%20PC1%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1%20and%202001%3Adb8%3A1%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A1%3A%3A1.%20PC2%20is%20192.168.3.10%20with%20the%20gateway%20192.168.3.1%20and%202001%3Adb8%3A3%3A%3A10%2F64%20with%20the%20gateway%202001%3Adb8%3A3%3A%3A1.%20PC1%20pings%20PC2%20over%20IPv4%20and%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=52-ospfv3-single-area-ipv6-bottom).
