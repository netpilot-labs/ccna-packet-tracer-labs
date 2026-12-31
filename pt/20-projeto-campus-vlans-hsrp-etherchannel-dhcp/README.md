# 20. Projeto: um campus com VLANs, EtherChannel, HSRP e DHCP: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/) · [Español](../../es/20-proyecto-campus-vlans-hsrp-etherchannel-dhcp/) · Português

![Área de trabalho do Packet Tracer do laboratório: CORE1, CORE2, ACC1, ACC2, SRV1, PC1, PC2, PC3, PC4](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/topology.png)

Um campus com dois cores: trunks EtherChannel LACP para cada switch de acesso, gateways HSRP para quatro VLANs, DHCP no core ativo e um servidor DNS e web.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐⭐⭐ · **Tempo:** uns 90 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor e relay), 2.1.c (EtherChannel com LACP), 2.1.d (Interfaces virtuais de switch (SVI)), 3.4 (Estado da redundância de primeiro salto (HSRP e VRRP)).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.1 (VLANs), 2.2 (Trunks e 802.1Q), 2.4 (EtherChannel (LACP)), 3.5 (Redundância de primeiro salto), 4.3 (DHCP e DNS).

## O que você aprende

- Juntar numa só rede o que a seção cobre: VLANs, trunks, EtherChannel, spanning tree e roteamento entre VLANs
- Dividir o gateway de cada VLAN entre dois switches com HSRP
- Entregar endereços por DHCP a partir de um switch core e resolver nomes com um servidor DNS

## Download

| Arquivo | O que é |
|---|---|
| [`project-campus-vlans-hsrp-etherchannel-dhcp-start.pkt`](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/project-campus-vlans-hsrp-etherchannel-dhcp-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`project-campus-vlans-hsrp-etherchannel-dhcp-solution.pkt`](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/project-campus-vlans-hsrp-etherchannel-dhcp-solution.pkt) | O laboratório pronto |
| [`project-campus-vlans-hsrp-etherchannel-dhcp-broken.pkt`](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/project-campus-vlans-hsrp-etherchannel-dhcp-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20campus%20network%20project.%20Two%203650-24PS%20core%20switches%20CORE1%20and%20CORE2%20%28each%20with%20its%20power%20supply%29%2C%20two%202960%20access%20switches%20ACC1%20and%20ACC2%2C%20one%20server%20SRV1%20and%20four%20PCs.%20Every%20switch-to-switch%20link%20is%20an%20802.1Q%20trunk%20in%20a%20two-link%20LACP%20EtherChannel%20%28mode%20active%29%3A%20ACC1%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20ACC1%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20CORE1%20G1%2F0%2F23%20and%20G1%2F0%2F24%20to%20CORE2%20G1%2F0%2F23%20and%20G1%2F0%2F24.%20VLANs%2010%20ADMIN%2C%2020%20STAFF%2C%2030%20STUDENTS%20and%2050%20SERVERS%20on%20every%20switch%2C%20subnets%2010.10.%3Cvlan%3E.0%2F24.%20CORE1%20is%20spanning-tree%20root%20for%20every%20VLAN.%20Both%20cores%20route%20with%20SVIs%2C%20CORE1%20at%20.2%20and%20CORE2%20at%20.3%2C%20and%20HSRP%20group%20%3Cvlan%3E%20with%20virtual%20gateway%20.1%20in%20every%20VLAN%2C%20CORE1%20priority%20110%20with%20preempt%20and%20active.%20CORE1%20is%20the%20DHCP%20server%20for%20VLANs%2010%2C%2020%20and%2030%20%28.1%20to%20.10%20excluded%2C%20gateway%20.1%2C%20DNS%2010.10.50.10%29.%20SRV1%20on%20CORE1%20G1%2F0%2F5%20in%20VLAN%2050%20at%2010.10.50.10%20with%20gateway%2010.10.50.1%20runs%20DNS%20with%20an%20A%20record%20for%20www.campus.lab%20and%20a%20web%20page.%20PC1%20on%20ACC1%20F0%2F1%20in%20VLAN%2010%2C%20PC2%20on%20ACC1%20F0%2F2%20in%20VLAN%2020%2C%20PC3%20on%20ACC2%20F0%2F1%20in%20VLAN%2030%2C%20PC4%20on%20ACC2%20F0%2F2%20in%20VLAN%2020%2C%20all%20by%20DHCP.%20Every%20PC%20gets%20an%20address%20and%20opens%20www.campus.lab.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=20-project-campus-vlans-hsrp-etherchannel-dhcp-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| CORE1 | 3650-24PS | Layer 3 switch |
| CORE2 | 3650-24PS | Layer 3 switch |
| ACC1 | 2960-24TT | Switch |
| ACC2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Crie as VLANs 10 ADMIN, 20 STAFF, 30 STUDENTS e 50 SERVERS em cada switch e coloque cada PC e o SRV1 na sua VLAN.
2. Monte os cinco EtherChannels LACP de dois enlaces como trunks: cada switch de acesso com cada core, e o CORE1 com o CORE2.
3. Faça do CORE1 o root do spanning tree em cada VLAN.
4. Nos dois cores, `ip routing` e uma SVI por VLAN (CORE1 .2, CORE2 .3) com o grupo HSRP <vlan>, endereço virtual .1 e CORE1 com prioridade 110 e preempt.
5. No CORE1, pools DHCP para as VLANs 10, 20 e 30 (.1 a .10 excluídos, gateway .1, DNS 10.10.50.10).
6. Dê ao SRV1 10.10.50.10/24 com gateway 10.10.50.1 e ligue o DNS com um registro A para www.campus.lab e a página web. Coloque cada PC em DHCP e abra www.campus.lab.

## Confira seu trabalho

1. No PC4, Desktop > Command Prompt: `ipconfig`, depois Desktop > Web Browser: `www.campus.lab`. Um endereço 10.10.20.x com gateway 10.10.20.1 e DNS 10.10.50.10, e a página do campus abre. Se a página ficar em branco, clique em Go de novo.

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/check-1b.png)

2. No CORE1: `show standby brief`. Vlan10, Vlan20, Vlan30 e Vlan50 com prioridade 110, estado Active e o IP virtual .1 em cada uma.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/check-2.png)

3. No CORE1: `show etherchannel summary`. Três port-channels, cada um (SU) com LACP e duas portas (P).

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/check-3.png)

## Pegadinhas comuns da prova

- Sem preempt, o core com a maior prioridade não retoma o papel ativo depois de um reload.
- O gateway dos PCs é o endereço virtual do HSRP, não o endereço próprio de um core.

<details>
<summary>Dicas</summary>

- Monte e confira um EtherChannel por vez com `show etherchannel summary` antes de passar ao próximo.
- O HSRP precisa do mesmo número de grupo e do mesmo endereço virtual nos dois cores. A maior prioridade com preempt fica ativa.
- Um PC em DHCP recebe o gateway e o DNS do pool, então uma linha errada no pool quebra todos os PCs daquela VLAN.

</details>

<details>
<summary>Configurações completas da solução</summary>

**CORE1**

```
hostname CORE1
ip routing
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,50 priority 4096
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
ip dhcp excluded-address 10.10.10.1 10.10.10.10
ip dhcp excluded-address 10.10.20.1 10.10.20.10
ip dhcp excluded-address 10.10.30.1 10.10.30.10
ip dhcp pool VLAN10
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
 dns-server 10.10.50.10
ip dhcp pool VLAN20
 network 10.10.20.0 255.255.255.0
 default-router 10.10.20.1
 dns-server 10.10.50.10
ip dhcp pool VLAN30
 network 10.10.30.0 255.255.255.0
 default-router 10.10.30.1
 dns-server 10.10.50.10
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface Port-channel3
 switchport mode trunk
interface GigabitEthernet1/0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/2
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/3
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/4
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/23
 channel-group 3 mode active
 switchport mode trunk
interface GigabitEthernet1/0/24
 channel-group 3 mode active
 switchport mode trunk
interface GigabitEthernet1/0/5
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
interface Vlan10
 ip address 10.10.10.2 255.255.255.0
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
interface Vlan20
 ip address 10.10.20.2 255.255.255.0
 standby 20 ip 10.10.20.1
 standby 20 priority 110
 standby 20 preempt
interface Vlan30
 ip address 10.10.30.2 255.255.255.0
 standby 30 ip 10.10.30.1
 standby 30 priority 110
 standby 30 preempt
interface Vlan50
 ip address 10.10.50.2 255.255.255.0
 standby 50 ip 10.10.50.1
 standby 50 priority 110
 standby 50 preempt
```

**CORE2**

```
hostname CORE2
ip routing
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,50 priority 8192
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface Port-channel3
 switchport mode trunk
interface GigabitEthernet1/0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/2
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet1/0/3
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/4
 channel-group 2 mode active
 switchport mode trunk
interface GigabitEthernet1/0/23
 channel-group 3 mode active
 switchport mode trunk
interface GigabitEthernet1/0/24
 channel-group 3 mode active
 switchport mode trunk
interface Vlan10
 ip address 10.10.10.3 255.255.255.0
 standby 10 ip 10.10.10.1
 standby 10 preempt
interface Vlan20
 ip address 10.10.20.3 255.255.255.0
 standby 20 ip 10.10.20.1
 standby 20 preempt
interface Vlan30
 ip address 10.10.30.3 255.255.255.0
 standby 30 ip 10.10.30.1
 standby 30 preempt
interface Vlan50
 ip address 10.10.50.3 255.255.255.0
 standby 50 ip 10.10.50.1
 standby 50 preempt
```

**ACC1**

```
hostname ACC1
spanning-tree mode rapid-pvst
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface GigabitEthernet0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet0/2
 channel-group 1 mode active
 switchport mode trunk
interface FastEthernet0/23
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/24
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
```

**ACC2**

```
hostname ACC2
spanning-tree mode rapid-pvst
vlan 10
 name ADMIN
vlan 20
 name STAFF
vlan 30
 name STUDENTS
vlan 50
 name SERVERS
interface Port-channel1
 switchport mode trunk
interface Port-channel2
 switchport mode trunk
interface GigabitEthernet0/1
 channel-group 1 mode active
 switchport mode trunk
interface GigabitEthernet0/2
 channel-group 1 mode active
 switchport mode trunk
interface FastEthernet0/23
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/24
 channel-group 2 mode active
 switchport mode trunk
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC2 e o PC4 recebem um endereço 10.10.20.x mas não abrem www.campus.lab. `ipconfig` mostra o gateway 10.10.20.254. **Correção:** No pool DHCP da VLAN 20 no CORE1, `default-router 10.10.20.1`.

   ![Sintoma 1](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-1.png)

   ![Sintoma 1](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-1b.png)

2. **Sintoma:** `show etherchannel summary` no ACC2 mostra só a Gig0/1(P) no port-channel para o CORE1. Falta a Gig0/2. **Correção:** No ACC2 G0/2, `channel-group 1 mode active` (estava em mode on).

   ![Sintoma 2](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-2.png)

3. **Sintoma:** `show standby brief` no CORE1 mostra a Vlan10 em Standby, e o CORE2 está ativo só na VLAN 10. **Correção:** No CORE2 interface Vlan10, `standby 10 priority 100` (estava 150 com preempt).

   ![Sintoma 3](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-3.png)

   ![Sintoma 3](../../2-switching-and-network-access/20-project-campus-vlans-hsrp-etherchannel-dhcp/images/fault-3b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../48-wlan-wpa2-psk-na-gui/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../21-tabela-de-roteamento-prefixo-mais-longo/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20campus%20network%20project.%20Two%203650-24PS%20core%20switches%20CORE1%20and%20CORE2%20%28each%20with%20its%20power%20supply%29%2C%20two%202960%20access%20switches%20ACC1%20and%20ACC2%2C%20one%20server%20SRV1%20and%20four%20PCs.%20Every%20switch-to-switch%20link%20is%20an%20802.1Q%20trunk%20in%20a%20two-link%20LACP%20EtherChannel%20%28mode%20active%29%3A%20ACC1%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20G0%2F1%20and%20G0%2F2%20to%20CORE1%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20ACC1%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F1%20and%20G1%2F0%2F2%2C%20ACC2%20F0%2F23%20and%20F0%2F24%20to%20CORE2%20G1%2F0%2F3%20and%20G1%2F0%2F4%2C%20CORE1%20G1%2F0%2F23%20and%20G1%2F0%2F24%20to%20CORE2%20G1%2F0%2F23%20and%20G1%2F0%2F24.%20VLANs%2010%20ADMIN%2C%2020%20STAFF%2C%2030%20STUDENTS%20and%2050%20SERVERS%20on%20every%20switch%2C%20subnets%2010.10.%3Cvlan%3E.0%2F24.%20CORE1%20is%20spanning-tree%20root%20for%20every%20VLAN.%20Both%20cores%20route%20with%20SVIs%2C%20CORE1%20at%20.2%20and%20CORE2%20at%20.3%2C%20and%20HSRP%20group%20%3Cvlan%3E%20with%20virtual%20gateway%20.1%20in%20every%20VLAN%2C%20CORE1%20priority%20110%20with%20preempt%20and%20active.%20CORE1%20is%20the%20DHCP%20server%20for%20VLANs%2010%2C%2020%20and%2030%20%28.1%20to%20.10%20excluded%2C%20gateway%20.1%2C%20DNS%2010.10.50.10%29.%20SRV1%20on%20CORE1%20G1%2F0%2F5%20in%20VLAN%2050%20at%2010.10.50.10%20with%20gateway%2010.10.50.1%20runs%20DNS%20with%20an%20A%20record%20for%20www.campus.lab%20and%20a%20web%20page.%20PC1%20on%20ACC1%20F0%2F1%20in%20VLAN%2010%2C%20PC2%20on%20ACC1%20F0%2F2%20in%20VLAN%2020%2C%20PC3%20on%20ACC2%20F0%2F1%20in%20VLAN%2030%2C%20PC4%20on%20ACC2%20F0%2F2%20in%20VLAN%2020%2C%20all%20by%20DHCP.%20Every%20PC%20gets%20an%20address%20and%20opens%20www.campus.lab.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=20-project-campus-vlans-hsrp-etherchannel-dhcp-bottom).
