# 29. Projeto: três sites com OSPF, NAT, ACLs e SSH: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/) · [Español](../../es/29-proyecto-tres-sedes-ospf-nat-acl-ssh/) · Português

![Área de trabalho do Packet Tracer do laboratório: ISP, HQ, BR1, BR2, SW-HQ, SW-BR1, SW-BR2, SRV-HQ, PC-HQ1, PC-HQ2, PC-BR1A, PC-BR1B, PC-BR2A, PC-BR2B](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/topology.png)

Três sites com ISR 4331 num triângulo OSPF com um plano VLSM, PAT para um ISP por um enlace serial, uma ACL padrão e uma estendida, e gerência só por SSH com syslog e NTP.

**Seção:** 3. Roteamento IP · **Nível:** ⭐⭐⭐ · **Tempo:** uns 90 minutos

**CCNA 200-301 v2.0:** 3.3 (OSPFv2 e OSPFv3 de área única), 4.1 (Usuários locais e AAA (TACACS+ e RADIUS)), 4.3 (NAT e PAT), 4.6 (Listas de controle de acesso IPv4).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.6 (Endereçamento IPv4 e sub-redes), 3.4 (OSPFv2 de área única), 4.1 (NAT), 4.2 (NTP), 4.8 (Acesso remoto SSH), 5.6 (Listas de controle de acesso).

## O que você aprende

- Juntar numa só rede o que a seção cobre de roteamento: VLSM, OSPF e uma rota padrão
- Traduzir três LANs para um único endereço público com PAT
- Fechar a gerência com SSH, uma lista de acesso nas VTY, syslog e NTP

## Download

| Arquivo | O que é |
|---|---|
| [`project-three-site-ospf-nat-acl-ssh-start.pkt`](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/project-three-site-ospf-nat-acl-ssh-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`project-three-site-ospf-nat-acl-ssh-solution.pkt`](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/project-three-site-ospf-nat-acl-ssh-solution.pkt) | O laboratório pronto |
| [`project-three-site-ospf-nat-acl-ssh-broken.pkt`](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/project-three-site-ospf-nat-acl-ssh-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20three-site%20enterprise%20network%20project.%20Four%20ISR%204331%20routers%20HQ%2C%20BR1%2C%20BR2%20and%20ISP.%20HQ%20G0%2F0%2F0%20to%20BR1%20G0%2F0%2F0%20on%20172.16.2.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%2C%20HQ%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F0%20on%20172.16.2.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29%20and%20BR1%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F1%20on%20172.16.2.8%2F30%20%28BR1%20.9%2C%20BR2%20.10%29.%20HQ%20Serial0%2F1%2F0%20to%20ISP%20Serial0%2F1%2F0%2C%20each%20on%20a%20NIM-2T%2C%20on%20203.0.113.0%2F30%20%28HQ%20.2%2C%20ISP%20.1%29.%20Each%20site%20router%27s%20G0%2F0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW-HQ%2C%20SW-BR1%2C%20SW-BR2%29.%20HQ%20LAN%20172.16.0.0%2F24%20with%20HQ%20at%20.1%2C%20PC-HQ1%20at%20.11%20on%20SW-HQ%20F0%2F1%2C%20PC-HQ2%20at%20.12%20on%20F0%2F2%20and%20server%20SRV-HQ%20at%20.10%20on%20F0%2F3.%20BR1%20LAN%20172.16.1.0%2F25%20with%20BR1%20at%20.1%2C%20PC-BR1A%20at%20.11%20and%20PC-BR1B%20at%20.12%20on%20SW-BR1%20F0%2F1%20and%20F0%2F2.%20BR2%20LAN%20172.16.1.128%2F26%20with%20BR2%20at%20.129%2C%20PC-BR2A%20at%20.139%20and%20PC-BR2B%20at%20.140%20on%20SW-BR2%20F0%2F1%20and%20F0%2F2.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20area%200%20on%20their%20links%20and%20LANs%20with%20network%20statements%2C%20the%20LAN%20interface%20G0%2F0%2F2%20passive%20on%20each.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20PAT%20on%20HQ%27s%20serial%20interface%20for%20all%20three%20LANs%20with%20standard%20access%20list%201.%20Standard%20access%20list%2099%20on%20the%20VTY%20lines%20of%20HQ%2C%20BR1%20and%20BR2%20lets%20only%20the%20HQ%20LAN%20in.%20Extended%20access%20list%20100%20on%20BR2%20blocks%20telnet%20from%20BR1%27s%20LAN%20to%20BR2%27s%20LAN%20and%20permits%20everything%20else.%20On%20HQ%2C%20BR1%20and%20BR2%3A%20SSH%20version%202%20only%20with%20the%20local%20user%20admin%20and%20secret%20NetPilot123%2C%20enable%20secret%20Cisco123%2C%20domain%20lab.local%2C%20RSA%20keys%20generated%2C%20the%20login%20banner%20Authorized%20access%20only%2C%20and%20syslog%20and%20NTP%20to%20SRV-HQ%2C%20which%20runs%20the%20syslog%20and%20NTP%20services.%20Every%20PC%20must%20ping%20every%20other%20PC%20and%20203.0.113.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=29-project-three-site-ospf-nat-acl-ssh-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| ISP | ISR4331 | Router |
| HQ | ISR4331 | Router |
| BR1 | ISR4331 | Router |
| BR2 | ISR4331 | Router |
| SW-HQ | 2960-24TT | Switch |
| SW-BR1 | 2960-24TT | Switch |
| SW-BR2 | 2960-24TT | Switch |
| SRV-HQ | Server-PT | Server |
| PC-HQ1 | PC-PT | PC |
| PC-HQ2 | PC-PT | PC |
| PC-BR1A | PC-PT | PC |
| PC-BR1B | PC-PT | PC |
| PC-BR2A | PC-PT | PC |
| PC-BR2B | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece o plano: LAN do HQ 172.16.0.0/24 (HQ .1, SRV-HQ .10, PC-HQ1 .11, PC-HQ2 .12), LAN do BR1 172.16.1.0/25 (BR1 .1, PC-BR1A .11, PC-BR1B .12), LAN do BR2 172.16.1.128/26 (BR2 .129, PC-BR2A .139, PC-BR2B .140), com o endereço LAN do seu roteador como gateway de cada host.
2. Enderece os enlaces: HQ-BR1 172.16.2.0/30 (.1, .2), HQ-BR2 172.16.2.4/30 (.5, .6), BR1-BR2 172.16.2.8/30 (.9, .10), e HQ S0/1/0 203.0.113.2/30 para ISP S0/1/0 .1.
3. Rode o OSPF processo 1 área 0 no HQ, BR1 e BR2. Deixe a G0/0/2 passiva nos três. No HQ, `ip route 0.0.0.0 0.0.0.0 203.0.113.1` e `default-information originate`.
4. No HQ, PAT: a lista de acesso 1 para 172.16.0.0/24, 172.16.1.0/25 e 172.16.1.128/26, `ip nat inside` na G0/0/0, G0/0/1 e G0/0/2, `ip nat outside` na S0/1/0, e `ip nat inside source list 1 interface s0/1/0 overload`.
5. No HQ, BR1 e BR2: SSH versão 2 com o usuário admin, secret NetPilot123, enable secret Cisco123, domínio lab.local, chaves RSA, um banner de login, a lista de acesso 99 nas linhas VTY, que permite só 172.16.0.0/24, e `logging host` e `ntp server` 172.16.0.10. No BR2, a lista de acesso estendida 100, que nega telnet de 172.16.1.0/25 para 172.16.1.128/26 e permite todo o resto. Ligue os serviços syslog e NTP do SRV-HQ.

## Confira seu trabalho

1. No PC-BR1A, Desktop > Command Prompt: `ping 172.16.1.139`, `ping 172.16.0.11` e `ping 203.0.113.1`. Respostas do PC-BR2A, do PC-HQ1 e do ISP.

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/check-1.png)

2. No HQ: `show ip nat translations` logo depois desse ping. Uma entrada ICMP de 172.16.1.11 traduzida para 203.0.113.2.

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/check-2.png)

3. No PC-HQ1: `ssh -l admin 172.16.1.1`. No PC-BR1A: `ssh -l admin 172.16.0.1`. O BR1 responde ao PC-HQ1 e pede a senha (NetPilot123). O HQ recusa o PC-BR1A com `% Connection refused by remote host`: é a lista de acesso das VTY.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/check-3b.png)

## Pegadinhas comuns da prova

- A wildcard do OSPF é o inverso da máscara: uma /26 é 0.0.0.63, uma /25 é 0.0.0.127.
- Uma ACL estendida precisa de um `permit ip any any` no final, ou o deny implícito descarta todo o resto.

<details>
<summary>Dicas</summary>

- Planeje primeiro a maior LAN quando dividir 172.16.0.0 com VLSM.
- Cada interface interna precisa de `ip nat inside`, inclusive os enlaces para as filiais.
- Uma ACL padrão nas linhas VTY entra com `access-class`, não com `ip access-group`.

</details>

<details>
<summary>Configurações completas da solução</summary>

**ISP**

```
hostname ISP
interface Serial0/1/0
 ip address 203.0.113.1 255.255.255.252
 clock rate 64000
 no shutdown
```

**HQ**

```
hostname HQ
enable secret Cisco123
ip domain-name lab.local
username admin secret NetPilot123
ip ssh version 2
banner login ^Authorized access only^
logging host 172.16.0.10
ntp server 172.16.0.10
access-list 1 permit 172.16.0.0 0.0.0.255
access-list 1 permit 172.16.1.0 0.0.0.127
access-list 1 permit 172.16.1.128 0.0.0.63
access-list 99 permit 172.16.0.0 0.0.0.255
interface GigabitEthernet0/0/0
 ip address 172.16.2.1 255.255.255.252
 ip nat inside
 no shutdown
interface GigabitEthernet0/0/1
 ip address 172.16.2.5 255.255.255.252
 ip nat inside
 no shutdown
interface GigabitEthernet0/0/2
 ip address 172.16.0.1 255.255.255.0
 ip nat inside
 no shutdown
interface Serial0/1/0
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
ip nat inside source list 1 interface Serial0/1/0 overload
router ospf 1
 passive-interface GigabitEthernet0/0/2
 network 172.16.2.0 0.0.0.3 area 0
 network 172.16.2.4 0.0.0.3 area 0
 network 172.16.0.0 0.0.0.255 area 0
 default-information originate
ip route 0.0.0.0 0.0.0.0 203.0.113.1
line vty 0 4
 access-class 99 in
 login local
 transport input ssh
```

**BR1**

```
hostname BR1
enable secret Cisco123
ip domain-name lab.local
username admin secret NetPilot123
ip ssh version 2
banner login ^Authorized access only^
logging host 172.16.0.10
ntp server 172.16.0.10
access-list 99 permit 172.16.0.0 0.0.0.255
interface GigabitEthernet0/0/0
 ip address 172.16.2.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 172.16.2.9 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/2
 ip address 172.16.1.1 255.255.255.128
 no shutdown
router ospf 1
 passive-interface GigabitEthernet0/0/2
 network 172.16.2.0 0.0.0.3 area 0
 network 172.16.2.8 0.0.0.3 area 0
 network 172.16.1.0 0.0.0.127 area 0
line vty 0 4
 access-class 99 in
 login local
 transport input ssh
```

**BR2**

```
hostname BR2
enable secret Cisco123
ip domain-name lab.local
username admin secret NetPilot123
ip ssh version 2
banner login ^Authorized access only^
logging host 172.16.0.10
ntp server 172.16.0.10
access-list 99 permit 172.16.0.0 0.0.0.255
access-list 100 deny tcp 172.16.1.0 0.0.0.127 172.16.1.128 0.0.0.63 eq 23
access-list 100 permit ip any any
interface GigabitEthernet0/0/0
 ip address 172.16.2.6 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 172.16.2.10 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/2
 ip address 172.16.1.129 255.255.255.192
 ip access-group 100 out
 no shutdown
router ospf 1
 passive-interface GigabitEthernet0/0/2
 network 172.16.2.4 0.0.0.3 area 0
 network 172.16.2.8 0.0.0.3 area 0
 network 172.16.1.128 0.0.0.63 area 0
line vty 0 4
 access-class 99 in
 login local
 transport input ssh
```

**SW-HQ**

```
hostname SW-HQ
```

**SW-BR1**

```
hostname SW-BR1
```

**SW-BR2**

```
hostname SW-BR2
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** Nenhum PC chega à LAN do BR2 a partir de outro site. No HQ, `show ip route` não tem rota para 172.16.1.128/26. **Correção:** No BR2, em `router ospf 1`, troque `network 172.16.1.0 0.0.0.63 area 0` por `network 172.16.1.128 0.0.0.63 area 0`.

   ![Sintoma 1](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-1.png)

   ![Sintoma 1](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-1b.png)

2. **Sintoma:** O PC-BR1A e o PC-BR1B não pingam 203.0.113.1, e o PC-HQ1 pinga. Logo depois dos dois pings, `show ip nat translations` no HQ tem uma entrada para o PC-HQ1 e nenhuma para 172.16.1.11. **Correção:** No HQ, adicione `access-list 1 permit 172.16.1.0 0.0.0.127`.

   ![Sintoma 2](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-2.png)

   ![Sintoma 2](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-2b.png)

3. **Sintoma:** `ssh -l admin 172.16.1.1` a partir do PC-HQ1 é recusado, e o SSH do PC-HQ1 para o HQ pede a senha. **Correção:** No BR1, `show access-lists` mostra a lista 99 permitindo 172.16.1.0. Troque por `access-list 99 permit 172.16.0.0 0.0.0.255`.

   ![Sintoma 3](../../3-ip-routing/29-project-three-site-ospf-nat-acl-ssh/images/fault-3.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../28-hsrp-redundancia-de-primeiro-salto/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../17-gerencia-de-equipamentos-console-telnet-ssh/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20three-site%20enterprise%20network%20project.%20Four%20ISR%204331%20routers%20HQ%2C%20BR1%2C%20BR2%20and%20ISP.%20HQ%20G0%2F0%2F0%20to%20BR1%20G0%2F0%2F0%20on%20172.16.2.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%2C%20HQ%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F0%20on%20172.16.2.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29%20and%20BR1%20G0%2F0%2F1%20to%20BR2%20G0%2F0%2F1%20on%20172.16.2.8%2F30%20%28BR1%20.9%2C%20BR2%20.10%29.%20HQ%20Serial0%2F1%2F0%20to%20ISP%20Serial0%2F1%2F0%2C%20each%20on%20a%20NIM-2T%2C%20on%20203.0.113.0%2F30%20%28HQ%20.2%2C%20ISP%20.1%29.%20Each%20site%20router%27s%20G0%2F0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW-HQ%2C%20SW-BR1%2C%20SW-BR2%29.%20HQ%20LAN%20172.16.0.0%2F24%20with%20HQ%20at%20.1%2C%20PC-HQ1%20at%20.11%20on%20SW-HQ%20F0%2F1%2C%20PC-HQ2%20at%20.12%20on%20F0%2F2%20and%20server%20SRV-HQ%20at%20.10%20on%20F0%2F3.%20BR1%20LAN%20172.16.1.0%2F25%20with%20BR1%20at%20.1%2C%20PC-BR1A%20at%20.11%20and%20PC-BR1B%20at%20.12%20on%20SW-BR1%20F0%2F1%20and%20F0%2F2.%20BR2%20LAN%20172.16.1.128%2F26%20with%20BR2%20at%20.129%2C%20PC-BR2A%20at%20.139%20and%20PC-BR2B%20at%20.140%20on%20SW-BR2%20F0%2F1%20and%20F0%2F2.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20area%200%20on%20their%20links%20and%20LANs%20with%20network%20statements%2C%20the%20LAN%20interface%20G0%2F0%2F2%20passive%20on%20each.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20PAT%20on%20HQ%27s%20serial%20interface%20for%20all%20three%20LANs%20with%20standard%20access%20list%201.%20Standard%20access%20list%2099%20on%20the%20VTY%20lines%20of%20HQ%2C%20BR1%20and%20BR2%20lets%20only%20the%20HQ%20LAN%20in.%20Extended%20access%20list%20100%20on%20BR2%20blocks%20telnet%20from%20BR1%27s%20LAN%20to%20BR2%27s%20LAN%20and%20permits%20everything%20else.%20On%20HQ%2C%20BR1%20and%20BR2%3A%20SSH%20version%202%20only%20with%20the%20local%20user%20admin%20and%20secret%20NetPilot123%2C%20enable%20secret%20Cisco123%2C%20domain%20lab.local%2C%20RSA%20keys%20generated%2C%20the%20login%20banner%20Authorized%20access%20only%2C%20and%20syslog%20and%20NTP%20to%20SRV-HQ%2C%20which%20runs%20the%20syslog%20and%20NTP%20services.%20Every%20PC%20must%20ping%20every%20other%20PC%20and%20203.0.113.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=29-project-three-site-ospf-nat-acl-ssh-bottom).
