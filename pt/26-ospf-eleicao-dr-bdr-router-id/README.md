# 26. OSPF numa LAN compartilhada: eleição de DR e BDR e o router ID: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/) · [Español](../../es/26-ospf-eleccion-dr-bdr-router-id/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, R3, R4, SW1, SW2, SW3, PC1, PC4](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/topology.png)

Quatro roteadores 2911 compartilham uma LAN Ethernet, e o OSPF elege um DR e um BDR pela prioridade da interface e pelo router ID.

**Seção:** 3. Roteamento IP · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 3.3 (OSPFv2 e OSPFv3 de área única).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 3.4 (OSPFv2 de área única).

## O que você aprende

- Definir router IDs do OSPF e prioridades de interface
- Prever os papéis DR, BDR e DROTHER numa LAN compartilhada
- Ler os estados FULL e 2WAY em `show ip ospf neighbor`

## Download

| Arquivo | O que é |
|---|---|
| [`ospf-dr-bdr-election-router-id-start.pkt`](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/ospf-dr-bdr-election-router-id-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ospf-dr-bdr-election-router-id-solution.pkt`](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/ospf-dr-bdr-election-router-id-solution.pkt) | O laboratório pronto |
| [`ospf-dr-bdr-election-router-id-broken.pkt`](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/ospf-dr-bdr-election-router-id-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20DR%20and%20BDR%20election%20on%20a%20shared%20LAN.%20Four%202911%20routers%20R1%2C%20R2%2C%20R3%20and%20R4%20on%20one%202960%20switch%20SW1%3A%20R1%20G0%2F0%20to%20SW1%20F0%2F1%2C%20R2%20G0%2F0%20to%20F0%2F2%2C%20R3%20G0%2F0%20to%20F0%2F3%20and%20R4%20G0%2F0%20to%20F0%2F4%2C%20LAN%2010.0.0.0%2F24%20with%20R1%20.1%2C%20R2%20.2%2C%20R3%20.3%20and%20R4%20.4.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC1%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.1.0%2F24%20%28R1%20.1%2C%20PC1%20.10%29.%20R4%20G0%2F1%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC4%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.4.0%2F24%20%28R4%20.1%2C%20PC4%20.10%29.%20Each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%2C%203.3.3.3%20and%204.4.4.4%20set%20with%20router-id.%20OSPF%20priority%20on%20G0%2F0%3A%20R1%20100%2C%20R2%2050%2C%20R3%20the%20default%201%20and%20R4%200%2C%20so%20R1%20is%20the%20DR%20and%20R2%20the%20BDR.%20PC1%20must%20ping%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=26-ospf-dr-bdr-election-router-id-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| R4 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN compartilhada na G0/0: R1 10.0.0.1/24, R2 .2, R3 .3, R4 .4.
2. Enderece as LANs na G0/1: R1 192.168.1.1/24 e R4 192.168.4.1/24. Dê ao PC1 192.168.1.10 e ao PC4 192.168.4.10 com gateway .1.
3. Em cada roteador, `router ospf 1` com `router-id` de 1.1.1.1 a 4.4.4.4 e todas as interfaces na área 0.
4. Na G0/0, `ip ospf priority`: R1 100, R2 50, R3 fica em 1, R4 0.
5. Pingue o PC4 a partir do PC1 e depois leia a tabela de vizinhos em cada roteador.

## Confira seu trabalho

1. No R3: `show ip ospf neighbor`. 1.1.1.1 FULL/DR, 2.2.2.2 FULL/BDR e 4.4.4.4 2WAY/DROTHER. Os quatro roteadores ligam juntos quando o arquivo abre, então às vezes o R3 vira BDR primeiro e mantém o papel, porque o OSPF não tem preempt (segunda captura). Feche o arquivo sem salvar e abra de novo para repetir a eleição.

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/check-1b.png)

2. No R1: `show ip ospf interface g0/0`. Router ID 1.1.1.1, State DR e Priority 100. O Backup Designated Router é 2.2.2.2, ou 3.3.3.3 quando o R3 chegou primeiro, como nesta captura.

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/check-2.png)

3. No PC1, Desktop > Command Prompt: `ping 192.168.4.10`. Respostas do PC4.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/check-3.png)

## Pegadinhas comuns da prova

- Um router ID maior não toma o lugar de um DR já eleito.
- Os vizinhos numa LAN compartilhada precisam da mesma máscara de sub-rede, ou nunca viram vizinhos.

<details>
<summary>Dicas</summary>

- Ganha a maior prioridade. Num empate, ganha o maior router ID. Com prioridade 0 um roteador nunca vira DR nem BDR.
- A eleição não tem preempt: um DR mantém o papel até cair. Use `clear ip ospf process` em todos os roteadores para refazer a eleição.
- Dois DROTHERs param em 2WAY entre si. Isso é normal.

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
 ip address 10.0.0.1 255.255.255.0
 ip ospf priority 100
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.255 area 0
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
 ip address 10.0.0.2 255.255.255.0
 ip ospf priority 50
 no shutdown
!
router ospf 1
 router-id 2.2.2.2
 network 10.0.0.0 0.0.0.255 area 0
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
 ip address 10.0.0.3 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 3.3.3.3
 network 10.0.0.0 0.0.0.255 area 0
!
end
```

**R4**

```
license boot module c2900 technology-package securityk9
!
hostname R4
!
interface GigabitEthernet0/0
 ip address 10.0.0.4 255.255.255.0
 ip ospf priority 0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.4.1 255.255.255.0
 no shutdown
!
router ospf 1
 router-id 4.4.4.4
 network 10.0.0.0 0.0.0.255 area 0
 network 192.168.4.0 0.0.0.255 area 0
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

**SW3**

```
hostname SW3
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** No R3, `show ip ospf neighbor` mostra 4.4.4.4 como DR ou BDR. `show ip ospf interface g0/0` no R4 mostra Priority 255. **Correção:** No R4 G0/0, `ip ospf priority 0`, depois `clear ip ospf process` em cada roteador.

   ![Sintoma 1](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/fault-1.png)

   ![Sintoma 1](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/fault-1b.png)

2. **Sintoma:** Nenhum roteador mostra 2.2.2.2 como vizinho, e o `show ip ospf neighbor` do R2 está vazio. `show ip interface g0/0` no R2 mostra 10.0.0.2/25. **Correção:** No R2 G0/0, `ip address 10.0.0.2 255.255.255.0`.

   ![Sintoma 2](../../3-ip-routing/26-ospf-dr-bdr-election-router-id/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../25-ospf-area-unica-ponto-a-ponto/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../27-ospf-rota-padrao-interfaces-passivas/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20OSPF%20DR%20and%20BDR%20election%20on%20a%20shared%20LAN.%20Four%202911%20routers%20R1%2C%20R2%2C%20R3%20and%20R4%20on%20one%202960%20switch%20SW1%3A%20R1%20G0%2F0%20to%20SW1%20F0%2F1%2C%20R2%20G0%2F0%20to%20F0%2F2%2C%20R3%20G0%2F0%20to%20F0%2F3%20and%20R4%20G0%2F0%20to%20F0%2F4%2C%20LAN%2010.0.0.0%2F24%20with%20R1%20.1%2C%20R2%20.2%2C%20R3%20.3%20and%20R4%20.4.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC1%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.1.0%2F24%20%28R1%20.1%2C%20PC1%20.10%29.%20R4%20G0%2F1%20goes%20to%202960%20switch%20SW3%20G0%2F1%20with%20PC4%20on%20SW3%20F0%2F1%2C%20LAN%20192.168.4.0%2F24%20%28R4%20.1%2C%20PC4%20.10%29.%20Each%20PC%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20OSPF%20process%201%20area%200%20on%20every%20router%20interface%2C%20router%20IDs%201.1.1.1%2C%202.2.2.2%2C%203.3.3.3%20and%204.4.4.4%20set%20with%20router-id.%20OSPF%20priority%20on%20G0%2F0%3A%20R1%20100%2C%20R2%2050%2C%20R3%20the%20default%201%20and%20R4%200%2C%20so%20R1%20is%20the%20DR%20and%20R2%20the%20BDR.%20PC1%20must%20ping%20PC4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=26-ospf-dr-bdr-election-router-id-bottom).
