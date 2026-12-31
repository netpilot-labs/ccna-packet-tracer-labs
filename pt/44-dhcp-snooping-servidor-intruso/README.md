# 44. DHCP snooping contra um servidor DHCP intruso: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/44-dhcp-snooping/) · [Español](../../es/44-dhcp-snooping-servidor-intruso/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SW2, SRV-ROGUE, PC1, PC2, PC3, PC4](../../4-network-services-and-security/44-dhcp-snooping/images/topology.png)

Um servidor intruso na LAN se oferece como gateway. O DHCP snooping em dois switches 2960 deixa passar só as ofertas do roteador verdadeiro.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 4.7.a (DHCP snooping).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 5.7 (Segurança de camada 2).

## O que você aprende

- Ativar o DHCP snooping em uma VLAN e escolher as portas confiáveis
- Ler a tabela de bindings que o switch monta com as concessões reais
- Reconhecer um host que pegou o endereço de um servidor intruso

## Download

| Arquivo | O que é |
|---|---|
| [`dhcp-snooping-start.pkt`](../../4-network-services-and-security/44-dhcp-snooping/dhcp-snooping-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`dhcp-snooping-solution.pkt`](../../4-network-services-and-security/44-dhcp-snooping/dhcp-snooping-solution.pkt) | O laboratório pronto |
| [`dhcp-snooping-broken.pkt`](../../4-network-services-and-security/44-dhcp-snooping/dhcp-snooping-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DHCP%20snooping%20against%20a%20rogue%20DHCP%20server.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20four%20PCs%20PC1%20to%20PC4%20and%20one%20server%20SRV-ROGUE.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%2C%20PC4%20on%20SW2%20F0%2F2%20and%20SRV-ROGUE%20on%20SW2%20F0%2F10.%20Everything%20is%20in%20VLAN%2010%20LAN%2C%20192.168.10.0%2F24%3A%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%20is%20an%20802.1Q%20trunk%20that%20allows%20VLAN%2010%2C%20every%20other%20used%20switch%20port%20is%20an%20access%20port%20in%20VLAN%2010.%20R1%20G0%2F0%20is%20192.168.10.1%20and%20R1%20is%20the%20real%20DHCP%20server%3A%20pool%20LAN10%2C%20network%20192.168.10.0%2F24%2C%20gateway%20192.168.10.1%2C%20DNS%208.8.8.8%2C%20and%20192.168.10.1%20to%20192.168.10.99%20excluded.%20SRV-ROGUE%20at%20192.168.10.66%20runs%20a%20DHCP%20pool%20for%20192.168.10.0%2F24%20that%20starts%20at%20192.168.10.200%20and%20hands%20out%20itself%2C%20192.168.10.66%2C%20as%20the%20gateway%20and%20DNS%20server.%20The%20four%20PCs%20use%20DHCP.%20On%20SW1%20and%20SW2%3A%20ip%20dhcp%20snooping%2C%20ip%20dhcp%20snooping%20vlan%2010%20and%20no%20ip%20dhcp%20snooping%20information%20option.%20Trusted%20ports%3A%20SW1%20G0%2F1%20and%20SW2%20G0%2F1%20only.%20The%20PC%20ports%20and%20SW2%20F0%2F10%20stay%20untrusted%20with%20ip%20dhcp%20snooping%20limit%20rate%2010.%20Every%20PC%20gets%20its%20address%20from%20R1%2C%20never%20from%20SRV-ROGUE.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=44-dhcp-snooping-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV-ROGUE | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No SW1 e no SW2, crie a VLAN 10 LAN e coloque nela todas as portas usadas como portas de acesso, menos SW1 G0/2 a SW2 G0/1, um trunk 802.1Q que permite a VLAN 10.
2. Dê ao R1 G0/0 192.168.10.1/24. No R1: `ip dhcp excluded-address 192.168.10.1 192.168.10.99` e o pool LAN10 com a rede 192.168.10.0/24, gateway 192.168.10.1 e DNS 8.8.8.8.
3. Dê ao SRV-ROGUE 192.168.10.66/24 e um pool DHCP que começa em 192.168.10.200 com ele mesmo, 192.168.10.66, como gateway e servidor DNS.
4. No SW1 e no SW2: `ip dhcp snooping`, `ip dhcp snooping vlan 10` e `no ip dhcp snooping information option`.
5. `ip dhcp snooping trust` só na SW1 G0/1 e na SW2 G0/1. `ip dhcp snooping limit rate 10` nas portas dos PCs e na SW2 F0/10.
6. Coloque do PC1 ao PC4 em DHCP, ou em Static e de volta em DHCP se já tiverem um endereço.

## Confira seu trabalho

1. No PC1 e no PC3, Desktop > Command Prompt: `ipconfig /all`. Cada um tem um endereço 192.168.10.x a partir de .100, gateway 192.168.10.1 e servidor DHCP 192.168.10.1.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/44-dhcp-snooping/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/44-dhcp-snooping/images/check-1b.png)

2. No SW2: `show ip dhcp snooping binding`. PC3 na FastEthernet0/1 e PC4 na FastEthernet0/2, cada um com o seu endereço MAC, o seu endereço IP e a VLAN 10.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/44-dhcp-snooping/images/check-2.png)

3. No SW1: `show ip dhcp snooping`. O snooping está ativo na VLAN 10, a inserção da opção 82 está desativada e a GigabitEthernet0/1 é a porta confiável.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/44-dhcp-snooping/images/check-3.png)

## Pegadinhas comuns da prova

- `ip dhcp snooping` sozinho não faz nada: ele também precisa do `ip dhcp snooping vlan`.
- Com o snooping ligado, toda porta é não confiável até você dizer o contrário, inclusive o uplink.

<details>
<summary>Dicas</summary>

- A confiança segue o caminho até o servidor verdadeiro: em cada switch, a porta para o R1.
- Ofertas e confirmações que entram por uma porta não confiável são descartadas.
- Um binding só aparece para uma concessão feita depois de o snooping estar ligado.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip dhcp excluded-address 192.168.10.1 192.168.10.99
!
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
!
vlan 10
 name LAN
!
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
!
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping trust
 no shutdown
!
interface GigabitEthernet0/2
 switchport mode trunk
 switchport trunk allowed vlan 10
 no shutdown
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
end
```

**SW2**

```
hostname SW2
!
vlan 10
 name LAN
!
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10
 ip dhcp snooping trust
 no shutdown
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
interface FastEthernet0/10
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 no shutdown
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC1 e o PC2 não recebem concessão e ficam em 169.254.x.x. `show ip dhcp snooping` no SW1 não mostra nenhuma porta confiável. **Correção:** Na SW1 G0/1, `ip dhcp snooping trust`. Depois renove o PC1 e o PC2.

   ![Sintoma 1](../../4-network-services-and-security/44-dhcp-snooping/images/fault-1.png)

   ![Sintoma 1](../../4-network-services-and-security/44-dhcp-snooping/images/fault-1b.png)

2. **Sintoma:** O PC3 e o PC4 recebem um endereço a partir de 192.168.10.200 com o gateway 192.168.10.66. **Correção:** Na SW2 F0/10, `no ip dhcp snooping trust`. Depois renove o PC3 e o PC4.

   ![Sintoma 2](../../4-network-services-and-security/44-dhcp-snooping/images/fault-2.png)

   ![Sintoma 2](../../4-network-services-and-security/44-dhcp-snooping/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../43-port-security-seguranca-de-portas/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../47-vpn-ipsec-site-a-site/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DHCP%20snooping%20against%20a%20rogue%20DHCP%20server.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20four%20PCs%20PC1%20to%20PC4%20and%20one%20server%20SRV-ROGUE.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%2C%20PC4%20on%20SW2%20F0%2F2%20and%20SRV-ROGUE%20on%20SW2%20F0%2F10.%20Everything%20is%20in%20VLAN%2010%20LAN%2C%20192.168.10.0%2F24%3A%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%20is%20an%20802.1Q%20trunk%20that%20allows%20VLAN%2010%2C%20every%20other%20used%20switch%20port%20is%20an%20access%20port%20in%20VLAN%2010.%20R1%20G0%2F0%20is%20192.168.10.1%20and%20R1%20is%20the%20real%20DHCP%20server%3A%20pool%20LAN10%2C%20network%20192.168.10.0%2F24%2C%20gateway%20192.168.10.1%2C%20DNS%208.8.8.8%2C%20and%20192.168.10.1%20to%20192.168.10.99%20excluded.%20SRV-ROGUE%20at%20192.168.10.66%20runs%20a%20DHCP%20pool%20for%20192.168.10.0%2F24%20that%20starts%20at%20192.168.10.200%20and%20hands%20out%20itself%2C%20192.168.10.66%2C%20as%20the%20gateway%20and%20DNS%20server.%20The%20four%20PCs%20use%20DHCP.%20On%20SW1%20and%20SW2%3A%20ip%20dhcp%20snooping%2C%20ip%20dhcp%20snooping%20vlan%2010%20and%20no%20ip%20dhcp%20snooping%20information%20option.%20Trusted%20ports%3A%20SW1%20G0%2F1%20and%20SW2%20G0%2F1%20only.%20The%20PC%20ports%20and%20SW2%20F0%2F10%20stay%20untrusted%20with%20ip%20dhcp%20snooping%20limit%20rate%2010.%20Every%20PC%20gets%20its%20address%20from%20R1%2C%20never%20from%20SRV-ROGUE.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=44-dhcp-snooping-bottom).
