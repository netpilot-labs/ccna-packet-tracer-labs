# 49. Projeto: a matriz de um banco e as suas agências: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/49-project-bank-head-office-branches/) · [Español](../../es/49-proyecto-banco-oficina-central-sucursales/) · Português

![Área de trabalho do Packet Tracer do laboratório: HQ, BR1, BR2, ISP, SW-HQ, SW-BR1, SW-BR2, SRV-BANK, SRV-NET, PC-LOAN, PC-TELLER, PC-BR1, PC-BR2](../../4-network-services-and-security/49-project-bank-head-office-branches/images/topology.png)

A matriz de um banco e duas agências a partir de um só /24: VLSM, router-on-a-stick, OSPF em links seriais, PAT para a internet, duas ACLs estendidas e port security.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐⭐ · **Tempo:** uns 120 minutos

**CCNA 200-301 v2.0:** 3.3 (OSPFv2 e OSPFv3 de área única), 4.3 (NAT e PAT), 4.6 (Listas de controle de acesso IPv4).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.6 (Endereçamento IPv4 e sub-redes), 2.1 (VLANs), 3.4 (OSPFv2 de área única), 4.1 (NAT), 5.6 (Listas de controle de acesso).

## O que você aprende

- Dividir um /24 em cinco sub-redes do tamanho certo
- Juntar VLANs, OSPF, uma rota padrão e PAT em uma só rede
- Proteger uma VLAN de servidores com uma ACL e as portas dos caixas com port security

## Download

| Arquivo | O que é |
|---|---|
| [`project-bank-head-office-branches-start.pkt`](../../4-network-services-and-security/49-project-bank-head-office-branches/project-bank-head-office-branches-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`project-bank-head-office-branches-solution.pkt`](../../4-network-services-and-security/49-project-bank-head-office-branches/project-bank-head-office-branches-solution.pkt) | O laboratório pronto |
| [`project-bank-head-office-branches-broken.pkt`](../../4-network-services-and-security/49-project-bank-head-office-branches/project-bank-head-office-branches-broken.pkt) | O laboratório pronto com 4 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20bank%20network%20project%20with%20a%20head%20office%20and%20two%20branches.%20Three%20ISR%204331%20routers%20HQ%2C%20BR1%20and%20BR2%2C%20one%202911%20router%20ISP%2C%20three%202960%20switches%20SW-HQ%2C%20SW-BR1%20and%20SW-BR2%2C%20two%20servers%20SRV-BANK%20and%20SRV-NET%2C%20and%20four%20PCs%20PC-TELLER%2C%20PC-LOAN%2C%20PC-BR1%20and%20PC-BR2.%20HQ%20Serial0%2F1%2F0%20to%20BR1%20Serial0%2F1%2F0%20and%20HQ%20Serial0%2F1%2F1%20to%20BR2%20Serial0%2F1%2F0%2C%20each%20router%20with%20a%20NIM-2T.%20HQ%20G0%2F0%2F0%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20SRV-NET%2C%20HQ%20G0%2F0%2F1%20to%20SW-HQ%20G0%2F1%2C%20BR1%20G0%2F0%2F0%20to%20SW-BR1%20G0%2F1%20and%20BR2%20G0%2F0%2F0%20to%20SW-BR2%20G0%2F1.%20PC-TELLER%20on%20SW-HQ%20F0%2F1%2C%20PC-LOAN%20on%20SW-HQ%20F0%2F2%2C%20SRV-BANK%20on%20SW-HQ%20F0%2F3%2C%20PC-BR1%20on%20SW-BR1%20F0%2F1%20and%20PC-BR2%20on%20SW-BR2%20F0%2F1.%20The%20bank%27s%20block%2010.20.0.0%2F24%20is%20split%20with%20VLSM%3A%20VLAN%2010%20TELLERS%2010.20.0.0%2F26%20%28HQ%20.1%2C%20PC-TELLER%20.11%29%2C%20VLAN%2020%20LOANS%2010.20.0.64%2F27%20%28HQ%20.65%2C%20PC-LOAN%20.75%29%2C%20VLAN%2050%20SERVERS%2010.20.0.96%2F28%20%28HQ%20.97%2C%20SRV-BANK%20.100%29%2C%20branch%201%20LAN%2010.20.0.128%2F26%20%28BR1%20.129%2C%20PC-BR1%20.139%29%20and%20branch%202%20LAN%2010.20.0.192%2F26%20%28BR2%20.193%2C%20PC-BR2%20.203%29.%20HQ%20routes%20the%20three%20VLANs%20with%20router-on-a-stick%20on%20G0%2F0%2F1.10%2C%20G0%2F0%2F1.20%20and%20G0%2F0%2F1.50%2C%20and%20SW-HQ%20G0%2F1%20is%20the%20trunk%20for%20VLANs%2010%2C%2020%20and%2050.%20WAN%20links%3A%20HQ%20to%20BR1%2010.20.255.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%20and%20HQ%20to%20BR2%2010.20.255.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29.%20HQ%20G0%2F0%2F0%20is%20203.0.113.2%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.1%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-NET%20is%20198.51.100.10%20with%20a%20web%20page.%20Every%20host%20uses%20its%20router%27s%20address%20as%20the%20gateway%20and%20SRV-BANK%2010.20.0.100%20as%20DNS%20server.%20SRV-BANK%20runs%20DNS%20with%20an%20A%20record%20www.bank.lab%20to%2010.20.0.100%20and%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20bank.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20with%20all%20their%20inside%20networks%20in%20area%200.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20ISP%20has%20no%20route%20to%2010.20.0.0%2F24.%20PAT%20on%20HQ%20G0%2F0%2F0%20for%20access%20list%201%2C%20which%20permits%2010.20.0.0%200.0.0.255%2C%20with%20the%20three%20subinterfaces%20and%20both%20serial%20interfaces%20as%20NAT%20inside.%20Named%20extended%20access%20list%20TELLERS-IN%2C%20inbound%20on%20HQ%20G0%2F0%2F1.10%3A%20deny%20ip%2010.20.0.0%200.0.0.63%2010.20.0.64%200.0.0.31%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20SERVERS-OUT%2C%20outbound%20on%20HQ%20G0%2F0%2F1.50%3A%20permit%20tcp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20www%2C%20then%20permit%20udp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20domain%2C%20then%20deny%20ip%20any%20any.%20SW-HQ%20F0%2F1%20and%20F0%2F2%20have%20port%20security%20with%20maximum%201%2C%20sticky%20learning%20and%20violation%20restrict.%20Leave%20the%20sticky%20addresses%20to%20be%20learned.%20Every%20PC%20opens%20www.bank.lab%20and%20http%3A%2F%2F198.51.100.10.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=49-project-bank-head-office-branches-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| HQ | ISR4331 | Router |
| BR1 | ISR4331 | Router |
| BR2 | ISR4331 | Router |
| ISP | 2911 | Router |
| SW-HQ | 2960-24TT | Switch |
| SW-BR1 | 2960-24TT | Switch |
| SW-BR2 | 2960-24TT | Switch |
| SRV-BANK | Server-PT | Server |
| SRV-NET | Server-PT | Server |
| PC-LOAN | PC-PT | PC |
| PC-TELLER | PC-PT | PC |
| PC-BR1 | PC-PT | PC |
| PC-BR2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a matriz: TELLERS VLAN 10 10.20.0.0/26 (HQ .1, PC-TELLER .11), LOANS VLAN 20 10.20.0.64/27 (HQ .65, PC-LOAN .75) e SERVERS VLAN 50 10.20.0.96/28 (HQ .97, SRV-BANK .100). No HQ use G0/0/1.10, .20 e .50. SW-HQ G0/1 é o trunk e F0/1 a F0/3 as portas de acesso.
2. Enderece as agências: BR1 10.20.0.128/26 (BR1 .129, PC-BR1 .139) e BR2 10.20.0.192/26 (BR2 .193, PC-BR2 .203). Cada host usa o seu roteador como gateway e 10.20.0.100 como servidor DNS.
3. Enderece os links: HQ S0/1/0 10.20.255.1/30 a BR1 .2, HQ S0/1/1 10.20.255.5/30 a BR2 .6 (o HQ é a ponta DCE: `clock rate 64000` nos dois), HQ G0/0/0 203.0.113.2/30 a ISP G0/0 .1, e ISP G0/1 198.51.100.1/24 a SRV-NET .10, gateway 198.51.100.1.
4. Configure OSPF, processo 1 área 0, no HQ, no BR1 e no BR2 para as redes internas. No HQ, `ip route 0.0.0.0 0.0.0.0 203.0.113.1` e `default-information originate`. No SRV-BANK, um registro A www.bank.lab para 10.20.0.100 e uma página web. No SRV-NET, uma página web.
5. No HQ, PAT: `access-list 1 permit 10.20.0.0 0.0.0.255`, `ip nat inside` nas três subinterfaces e nas duas interfaces seriais, `ip nat outside` na G0/0/0, e `ip nat inside source list 1 interface g0/0/0 overload`.
6. No HQ, TELLERS-IN na entrada da G0/0/1.10 nega ip de 10.20.0.0 0.0.0.63 para 10.20.0.64 0.0.0.31 e permite o resto. SERVERS-OUT na saída da G0/0/1.50 permite tcp www e udp domain de 10.20.0.0 0.0.0.255 para o host 10.20.0.100 e nega o resto.
7. No SW-HQ F0/1 e F0/2: `switchport port-security`, máximo 1, sticky e violação restrict.

## Confira seu trabalho

1. No PC-BR1, Desktop > Web Browser: `http://www.bank.lab`. Depois Command Prompt: `ping 10.20.0.100`. A página Welcome to the bank abre. O ping recebe Destination host unreachable de 10.20.255.1: SERVERS-OUT permite só web e DNS.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-1b.png)

2. No PC-TELLER, Command Prompt: `ping 10.20.0.75`, depois `ping 10.20.0.139`. O ping para o PC-LOAN recebe Destination host unreachable de 10.20.0.1 (TELLERS-IN). O PC-BR1 responde. O primeiro ping pode se perder.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-2.png)

3. No PC-BR2, Web Browser: `http://198.51.100.10`. Logo depois, no HQ: `show ip nat translations`. A página do SRV-NET abre, e uma entrada TCP traduz 10.20.0.203 para 203.0.113.2.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/49-project-bank-head-office-branches/images/check-3b.png)

## Pegadinhas comuns da prova

- No router-on-a-stick a ACL vai na subinterface, não na G0/0/1.
- A rota padrão só chega às agências com `default-information originate` no HQ.

<details>
<summary>Dicas</summary>

- Divida primeiro as redes maiores: três /26, depois o /27 e depois o /28.
- Cada caminho interno precisa de `ip nat inside`, inclusive os links seriais para as agências.
- Um nome que não abre enquanto o endereço abre aponta para o DNS, ou para uma ACL que o bloqueia.

</details>

<details>
<summary>Configurações completas da solução</summary>

**HQ**

```
hostname HQ
ip access-list extended TELLERS-IN
 deny ip 10.20.0.0 0.0.0.63 10.20.0.64 0.0.0.31
 permit ip any any
ip access-list extended SERVERS-OUT
 permit tcp 10.20.0.0 0.0.0.255 host 10.20.0.100 eq www
 permit udp 10.20.0.0 0.0.0.255 host 10.20.0.100 eq domain
 deny ip any any
access-list 1 permit 10.20.0.0 0.0.0.255
interface GigabitEthernet0/0/0
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
interface GigabitEthernet0/0/1
 no shutdown
interface GigabitEthernet0/0/1.10
 encapsulation dot1Q 10
 ip address 10.20.0.1 255.255.255.192
 ip access-group TELLERS-IN in
 ip nat inside
interface GigabitEthernet0/0/1.20
 encapsulation dot1Q 20
 ip address 10.20.0.65 255.255.255.224
 ip nat inside
interface GigabitEthernet0/0/1.50
 encapsulation dot1Q 50
 ip address 10.20.0.97 255.255.255.240
 ip access-group SERVERS-OUT out
 ip nat inside
interface Serial0/1/0
 ip address 10.20.255.1 255.255.255.252
 clock rate 64000
 ip nat inside
 no shutdown
interface Serial0/1/1
 ip address 10.20.255.5 255.255.255.252
 clock rate 64000
 ip nat inside
 no shutdown
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
router ospf 1
 network 10.20.0.0 0.0.0.63 area 0
 network 10.20.0.64 0.0.0.31 area 0
 network 10.20.0.96 0.0.0.15 area 0
 network 10.20.255.0 0.0.0.3 area 0
 network 10.20.255.4 0.0.0.3 area 0
 default-information originate
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

**BR1**

```
hostname BR1
interface GigabitEthernet0/0/0
 ip address 10.20.0.129 255.255.255.192
 no shutdown
interface Serial0/1/0
 ip address 10.20.255.2 255.255.255.252
 no shutdown
router ospf 1
 network 10.20.0.128 0.0.0.63 area 0
 network 10.20.255.0 0.0.0.3 area 0
```

**BR2**

```
hostname BR2
interface GigabitEthernet0/0/0
 ip address 10.20.0.193 255.255.255.192
 no shutdown
interface Serial0/1/0
 ip address 10.20.255.6 255.255.255.252
 no shutdown
router ospf 1
 network 10.20.0.192 0.0.0.63 area 0
 network 10.20.255.4 0.0.0.3 area 0
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
```

**SW-HQ**

```
hostname SW-HQ
vlan 10
 name TELLERS
vlan 20
 name LOANS
vlan 50
 name SERVERS
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 50
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,50
```

**SW-BR1**

```
hostname SW-BR1
interface FastEthernet0/1
 switchport mode access
interface GigabitEthernet0/1
 switchport mode access
```

**SW-BR2**

```
hostname SW-BR2
interface FastEthernet0/1
 switchport mode access
interface GigabitEthernet0/1
 switchport mode access
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC-BR2 não alcança nada além do BR2. `show ip ospf neighbor` no HQ mostra só o BR1. **Correção:** No BR2, em `router ospf 1`, `no network 10.20.255.4 0.0.0.3 area 1` e `network 10.20.255.4 0.0.0.3 area 0`.

   ![Sintoma 1](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-1.png)

   ![Sintoma 1](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-1b.png)

2. **Sintoma:** O PC-BR1 não abre http://198.51.100.10, e o PC-TELLER abre. `show access-lists` no HQ tem a wildcard 0.0.0.127 na lista 1. **Correção:** No HQ, `no access-list 1` e `access-list 1 permit 10.20.0.0 0.0.0.255`.

   ![Sintoma 2](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-2.png)

   ![Sintoma 2](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-2b.png)

3. **Sintoma:** No PC-TELLER www.bank.lab deixa o navegador em branco, mas `http://10.20.0.100` abre. `show access-lists` no HQ tem bootps na SERVERS-OUT. **Correção:** No HQ, em `ip access-list extended SERVERS-OUT`, `no 20` e `20 permit udp 10.20.0.0 0.0.0.255 host 10.20.0.100 eq domain`.

   ![Sintoma 3](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-3.png)

   ![Sintoma 3](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-3b.png)

4. **Sintoma:** O PC-TELLER pinga o PC-LOAN em 10.20.0.75. `show ip interface g0/0/1.10` no HQ mostra TELLERS-IN como lista de saída (outgoing). **Correção:** No HQ G0/0/1.10, `no ip access-group TELLERS-IN out` e `ip access-group TELLERS-IN in`.

   ![Sintoma 4](../../4-network-services-and-security/49-project-bank-head-office-branches/images/fault-4.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../39-projeto-farm-de-servidores-dhcp-dns-web-ftp-email/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../36-snmp-e-syslog/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20bank%20network%20project%20with%20a%20head%20office%20and%20two%20branches.%20Three%20ISR%204331%20routers%20HQ%2C%20BR1%20and%20BR2%2C%20one%202911%20router%20ISP%2C%20three%202960%20switches%20SW-HQ%2C%20SW-BR1%20and%20SW-BR2%2C%20two%20servers%20SRV-BANK%20and%20SRV-NET%2C%20and%20four%20PCs%20PC-TELLER%2C%20PC-LOAN%2C%20PC-BR1%20and%20PC-BR2.%20HQ%20Serial0%2F1%2F0%20to%20BR1%20Serial0%2F1%2F0%20and%20HQ%20Serial0%2F1%2F1%20to%20BR2%20Serial0%2F1%2F0%2C%20each%20router%20with%20a%20NIM-2T.%20HQ%20G0%2F0%2F0%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20SRV-NET%2C%20HQ%20G0%2F0%2F1%20to%20SW-HQ%20G0%2F1%2C%20BR1%20G0%2F0%2F0%20to%20SW-BR1%20G0%2F1%20and%20BR2%20G0%2F0%2F0%20to%20SW-BR2%20G0%2F1.%20PC-TELLER%20on%20SW-HQ%20F0%2F1%2C%20PC-LOAN%20on%20SW-HQ%20F0%2F2%2C%20SRV-BANK%20on%20SW-HQ%20F0%2F3%2C%20PC-BR1%20on%20SW-BR1%20F0%2F1%20and%20PC-BR2%20on%20SW-BR2%20F0%2F1.%20The%20bank%27s%20block%2010.20.0.0%2F24%20is%20split%20with%20VLSM%3A%20VLAN%2010%20TELLERS%2010.20.0.0%2F26%20%28HQ%20.1%2C%20PC-TELLER%20.11%29%2C%20VLAN%2020%20LOANS%2010.20.0.64%2F27%20%28HQ%20.65%2C%20PC-LOAN%20.75%29%2C%20VLAN%2050%20SERVERS%2010.20.0.96%2F28%20%28HQ%20.97%2C%20SRV-BANK%20.100%29%2C%20branch%201%20LAN%2010.20.0.128%2F26%20%28BR1%20.129%2C%20PC-BR1%20.139%29%20and%20branch%202%20LAN%2010.20.0.192%2F26%20%28BR2%20.193%2C%20PC-BR2%20.203%29.%20HQ%20routes%20the%20three%20VLANs%20with%20router-on-a-stick%20on%20G0%2F0%2F1.10%2C%20G0%2F0%2F1.20%20and%20G0%2F0%2F1.50%2C%20and%20SW-HQ%20G0%2F1%20is%20the%20trunk%20for%20VLANs%2010%2C%2020%20and%2050.%20WAN%20links%3A%20HQ%20to%20BR1%2010.20.255.0%2F30%20%28HQ%20.1%2C%20BR1%20.2%29%20and%20HQ%20to%20BR2%2010.20.255.4%2F30%20%28HQ%20.5%2C%20BR2%20.6%29.%20HQ%20G0%2F0%2F0%20is%20203.0.113.2%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.1%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-NET%20is%20198.51.100.10%20with%20a%20web%20page.%20Every%20host%20uses%20its%20router%27s%20address%20as%20the%20gateway%20and%20SRV-BANK%2010.20.0.100%20as%20DNS%20server.%20SRV-BANK%20runs%20DNS%20with%20an%20A%20record%20www.bank.lab%20to%2010.20.0.100%20and%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20bank.%20HQ%2C%20BR1%20and%20BR2%20run%20OSPF%20process%201%20with%20all%20their%20inside%20networks%20in%20area%200.%20HQ%20has%20a%20default%20route%20to%20203.0.113.1%20and%20advertises%20it%20with%20default-information%20originate.%20ISP%20has%20no%20route%20to%2010.20.0.0%2F24.%20PAT%20on%20HQ%20G0%2F0%2F0%20for%20access%20list%201%2C%20which%20permits%2010.20.0.0%200.0.0.255%2C%20with%20the%20three%20subinterfaces%20and%20both%20serial%20interfaces%20as%20NAT%20inside.%20Named%20extended%20access%20list%20TELLERS-IN%2C%20inbound%20on%20HQ%20G0%2F0%2F1.10%3A%20deny%20ip%2010.20.0.0%200.0.0.63%2010.20.0.64%200.0.0.31%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20SERVERS-OUT%2C%20outbound%20on%20HQ%20G0%2F0%2F1.50%3A%20permit%20tcp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20www%2C%20then%20permit%20udp%2010.20.0.0%200.0.0.255%20host%2010.20.0.100%20eq%20domain%2C%20then%20deny%20ip%20any%20any.%20SW-HQ%20F0%2F1%20and%20F0%2F2%20have%20port%20security%20with%20maximum%201%2C%20sticky%20learning%20and%20violation%20restrict.%20Leave%20the%20sticky%20addresses%20to%20be%20learned.%20Every%20PC%20opens%20www.bank.lab%20and%20http%3A%2F%2F198.51.100.10.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=49-project-bank-head-office-branches-bottom).
