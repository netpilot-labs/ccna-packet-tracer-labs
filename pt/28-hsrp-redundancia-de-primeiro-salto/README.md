# 28. Redundância de primeiro salto com HSRP: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/28-hsrp-first-hop-redundancy/) · [Español](../../es/28-hsrp-redundancia-de-primer-salto/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, R3, SW1, SW2, SRV1, PC1, PC2](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/topology.png)

Dois roteadores 2911 compartilham o endereço do gateway da LAN com HSRP, então os PCs continuam chegando ao servidor quando o enlace LAN do roteador ativo cai.

**Seção:** 3. Roteamento IP · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 3.4 (Estado da redundância de primeiro salto (HSRP e VRRP)).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 3.5 (Redundância de primeiro salto).

## O que você aprende

- Configurar um grupo HSRP com IP virtual, prioridade e preempt
- Ler os papéis ativo e standby em `show standby brief`
- Derrubar o gateway e ver o roteador standby assumir

## Download

| Arquivo | O que é |
|---|---|
| [`hsrp-first-hop-redundancy-start.pkt`](../../3-ip-routing/28-hsrp-first-hop-redundancy/hsrp-first-hop-redundancy-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`hsrp-first-hop-redundancy-solution.pkt`](../../3-ip-routing/28-hsrp-first-hop-redundancy/hsrp-first-hop-redundancy-solution.pkt) | O laboratório pronto |
| [`hsrp-first-hop-redundancy-broken.pkt`](../../3-ip-routing/28-hsrp-first-hop-redundancy/hsrp-first-hop-redundancy-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20first%20hop%20redundancy%20with%20HSRP.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F1%20to%202960%20switch%20SW1%20G0%2F1%20and%20R2%20G0%2F1%20to%20SW1%20G0%2F2%2C%20LAN%20192.168.1.0%2F24%20with%20R1%20at%20.2%20and%20R2%20at%20.3.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20PC2%20on%20SW1%20F0%2F2%20at%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20HSRP%20group%201%20on%20R1%20G0%2F1%20and%20R2%20G0%2F1%20with%20the%20virtual%20address%20192.168.1.1%3A%20R1%20priority%20110%20with%20preempt%20is%20active%2C%20R2%20keeps%20the%20default%20priority%20100%20with%20preempt.%20R1%20G0%2F0%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F0%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20server%20SRV1%20on%20SW2%20F0%2F1%20at%20172.16.0.10%2C%20gateway%20172.16.0.1%20%28R3%29%2C%20running%20a%20web%20page.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20every%20interface%20with%20network%20statements.%20R2%20G0%2F1%20has%20OSPF%20cost%2010%2C%20so%20R3%20sends%20the%20return%20traffic%20through%20R1.%20The%20PCs%20must%20reach%20SRV1%20through%20R1%2C%20and%20through%20R2%20when%20R1%20G0%2F1%20is%20shut%20down.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=28-hsrp-first-hop-redundancy-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN: R1 G0/1 192.168.1.2/24 e R2 G0/1 192.168.1.3/24. Dê ao PC1 192.168.1.10 e ao PC2 192.168.1.11, os dois com o gateway 192.168.1.1.
2. Na G0/1 do R1 e do R2, `standby 1 ip 192.168.1.1` e `standby 1 preempt`. No R1, `standby 1 priority 110`.
3. Enderece os uplinks: R1 G0/0 10.0.13.1/30 para R3 G0/0 .2, R2 G0/0 10.0.23.1/30 para R3 G0/1 .2. R3 G0/2 172.16.0.1/24 e SRV1 172.16.0.10 com gateway 172.16.0.1 e o serviço HTTP ligado.
4. Rode o OSPF processo 1 área 0 em todas as interfaces do R1, R2 e R3. No R2 G0/1, `ip ospf cost 10`, para que o R3 mande o tráfego de volta pelo R1 enquanto ele está ativo.
5. Desligue a G0/1 do R1 e pingue de novo o SRV1 a partir do PC1.

## Confira seu trabalho

1. No R1: `show standby brief`. Gig0/1 grupo 1, prioridade 110, P (preempt), estado Active, standby 192.168.1.3, IP virtual 192.168.1.1.

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-1.png)

2. No PC1, Desktop > Command Prompt: `tracert 172.16.0.10`. O primeiro salto é 192.168.1.2 (R1).

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-2.png)

3. No R1: `interface g0/1` e depois `shutdown`. No PC1: `ping 172.16.0.10`. No R2: `show standby brief`. Depois `no shutdown` na G0/1 do R1. Os primeiros pings se perdem (seis no nosso teste, então rode o `ping` duas vezes), depois as respostas voltam, e o R2 está Active. Com preempt, o R1 retoma o papel ativo cerca de 40 segundos depois do `no shutdown`.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-3b.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/check-3c.png)

## Pegadinhas comuns da prova

- A prioridade padrão do HSRP é 100. Num empate ganha o maior IP de interface, aqui o R2.
- Um número de grupo diferente dá dois roteadores ativos, um por grupo.

<details>
<summary>Dicas</summary>

- Os dois roteadores precisam do mesmo número de grupo e do mesmo IP virtual.
- Os PCs usam o IP virtual como gateway, nunca o endereço próprio de um roteador.
- Sem preempt, um roteador com prioridade maior não retoma o papel ativo.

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
 ip address 10.0.13.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.2 255.255.255.0
 standby version 1
 standby 1 ip 192.168.1.1
 standby 1 priority 110
 standby 1 preempt
 no shutdown
!
router ospf 1
 network 10.0.13.0 0.0.0.3 area 0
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
 ip address 10.0.23.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.3 255.255.255.0
 ip ospf cost 10
 standby version 1
 standby 1 ip 192.168.1.1
 standby 1 priority 100
 standby 1 preempt
 no shutdown
!
router ospf 1
 network 10.0.23.0 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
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
 ip address 172.16.0.1 255.255.255.0
 no shutdown
!
router ospf 1
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 172.16.0.0 0.0.0.255 area 0
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
interface FastEthernet0/2
 switchport mode access
interface FastEthernet0/3
 switchport mode access
interface FastEthernet0/4
 switchport mode access
interface FastEthernet0/5
 switchport mode access
interface FastEthernet0/6
 switchport mode access
interface FastEthernet0/7
 switchport mode access
interface FastEthernet0/8
 switchport mode access
interface FastEthernet0/9
 switchport mode access
interface FastEthernet0/10
 switchport mode access
interface FastEthernet0/11
 switchport mode access
interface FastEthernet0/12
 switchport mode access
interface FastEthernet0/13
 switchport mode access
interface FastEthernet0/14
 switchport mode access
interface FastEthernet0/15
 switchport mode access
interface FastEthernet0/16
 switchport mode access
interface FastEthernet0/17
 switchport mode access
interface FastEthernet0/18
 switchport mode access
interface FastEthernet0/19
 switchport mode access
interface FastEthernet0/20
 switchport mode access
interface FastEthernet0/21
 switchport mode access
interface FastEthernet0/22
 switchport mode access
interface FastEthernet0/23
 switchport mode access
interface FastEthernet0/24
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
interface FastEthernet0/2
 switchport mode access
interface FastEthernet0/3
 switchport mode access
interface FastEthernet0/4
 switchport mode access
interface FastEthernet0/5
 switchport mode access
interface FastEthernet0/6
 switchport mode access
interface FastEthernet0/7
 switchport mode access
interface FastEthernet0/8
 switchport mode access
interface FastEthernet0/9
 switchport mode access
interface FastEthernet0/10
 switchport mode access
interface FastEthernet0/11
 switchport mode access
interface FastEthernet0/12
 switchport mode access
interface FastEthernet0/13
 switchport mode access
interface FastEthernet0/14
 switchport mode access
interface FastEthernet0/15
 switchport mode access
interface FastEthernet0/16
 switchport mode access
interface FastEthernet0/17
 switchport mode access
interface FastEthernet0/18
 switchport mode access
interface FastEthernet0/19
 switchport mode access
interface FastEthernet0/20
 switchport mode access
interface FastEthernet0/21
 switchport mode access
interface FastEthernet0/22
 switchport mode access
interface FastEthernet0/23
 switchport mode access
interface FastEthernet0/24
 switchport mode access
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** `show standby brief` no R2 mostra o grupo 2 no estado Active, enquanto o R1 mostra o grupo 1 Active sem roteador standby. **Correção:** No R2 G0/1, `no standby 2` e `standby 1 ip 192.168.1.1` com `standby 1 preempt`.

   ![Sintoma 1](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/fault-1.png)

   ![Sintoma 1](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/fault-1b.png)

2. **Sintoma:** No PC2, `ipconfig` mostra o gateway 192.168.1.2. Desligue a G0/1 do R1 e o PC2 perde o SRV1, e o PC1 não (depois de corrigir a falha 1). **Correção:** No PC2, coloque o gateway 192.168.1.1.

   ![Sintoma 2](../../3-ip-routing/28-hsrp-first-hop-redundancy/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../52-ospfv3-area-unica-ipv6/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../29-projeto-tres-sites-ospf-nat-acl-ssh/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20first%20hop%20redundancy%20with%20HSRP.%20Three%202911%20routers%20R1%2C%20R2%20and%20R3.%20R1%20G0%2F1%20to%202960%20switch%20SW1%20G0%2F1%20and%20R2%20G0%2F1%20to%20SW1%20G0%2F2%2C%20LAN%20192.168.1.0%2F24%20with%20R1%20at%20.2%20and%20R2%20at%20.3.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20PC2%20on%20SW1%20F0%2F2%20at%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20HSRP%20group%201%20on%20R1%20G0%2F1%20and%20R2%20G0%2F1%20with%20the%20virtual%20address%20192.168.1.1%3A%20R1%20priority%20110%20with%20preempt%20is%20active%2C%20R2%20keeps%20the%20default%20priority%20100%20with%20preempt.%20R1%20G0%2F0%20to%20R3%20G0%2F0%20on%2010.0.13.0%2F30%20%28R1%20.1%2C%20R3%20.2%29%20and%20R2%20G0%2F0%20to%20R3%20G0%2F1%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20R3%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20server%20SRV1%20on%20SW2%20F0%2F1%20at%20172.16.0.10%2C%20gateway%20172.16.0.1%20%28R3%29%2C%20running%20a%20web%20page.%20R1%2C%20R2%20and%20R3%20run%20OSPF%20process%201%20area%200%20on%20every%20interface%20with%20network%20statements.%20R2%20G0%2F1%20has%20OSPF%20cost%2010%2C%20so%20R3%20sends%20the%20return%20traffic%20through%20R1.%20The%20PCs%20must%20reach%20SRV1%20through%20R1%2C%20and%20through%20R2%20when%20R1%20G0%2F1%20is%20shut%20down.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=28-hsrp-first-hop-redundancy-bottom).
