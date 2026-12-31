# 47. Uma VPN IPsec site a site entre dois roteadores: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/) · [Español](../../es/47-vpn-ipsec-sitio-a-sitio/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, ISP, R2, SW1, SW2, PC1, PC2](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/topology.png)

Dois roteadores 2911 montam um túnel IPsec por um ISP que não conhece nenhuma das LANs: o PC1 só chega ao PC2 pela VPN.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐⭐ · **Tempo:** uns 45 minutos

**CCNA 200-301 v2.0:** 4.5 (VPNs IPsec).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 5.5 (VPN IPsec).

## O que você aprende

- Igualar uma política ISAKMP e uma chave compartilhada nas duas pontas
- Escolher o tráfego protegido com uma lista de acesso espelhada
- Conferir as duas fases com `show crypto isakmp sa` e `show crypto ipsec sa`

## Download

| Arquivo | O que é |
|---|---|
| [`site-to-site-ipsec-vpn-start.pkt`](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/site-to-site-ipsec-vpn-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`site-to-site-ipsec-vpn-solution.pkt`](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/site-to-site-ipsec-vpn-solution.pkt) | O laboratório pronto |
| [`site-to-site-ipsec-vpn-broken.pkt`](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/site-to-site-ipsec-vpn-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20site-to-site%20IPsec%20VPN%20between%20two%20routers.%20Three%202911%20routers%20R1%2C%20ISP%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%2C%20R1%20G0%2F1%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW2%20G0%2F1%2C%20and%20PC2%20on%20SW2%20F0%2F1.%20Site%20A%20LAN%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Site%20B%20LAN%20192.168.2.0%2F24%20with%20R2%20G0%2F0%20at%20.1%20and%20PC2%20at%20.11.%20Each%20PC%20uses%20its%20router%20as%20the%20gateway.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20R2%20G0%2F1%20is%20198.51.100.1%2F30%20and%20ISP%20G0%2F1%20is%20198.51.100.2%2F30.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20R2%20a%20default%20route%20to%20198.51.100.2.%20ISP%20has%20no%20static%20routes%2C%20so%20it%20knows%20neither%20LAN.%20No%20NAT.%20On%20R1%20and%20R2%20the%20securityk9%20license%20is%20on.%20ISAKMP%20policy%2010%3A%20encryption%20aes%20256%2C%20hash%20sha%2C%20authentication%20pre-share%2C%20group%205%2C%20lifetime%2086400.%20Pre-shared%20key%20Vpnkey123%20for%20the%20other%20router%27s%20public%20address.%20Transform%20set%20VPN-SET%20esp-aes%20256%20esp-sha-hmac.%20Access%20list%20110%20permits%20ip%20from%20the%20own%20LAN%20to%20the%20other%20LAN.%20Crypto%20map%20VPN-MAP%2010%20ipsec-isakmp%20with%20the%20other%20router%20as%20peer%2C%20transform%20set%20VPN-SET%20and%20match%20address%20110%2C%20applied%20on%20G0%2F1.%20PC1%20pings%20PC2%20through%20the%20tunnel.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=47-site-to-site-ipsec-vpn-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-16: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| ISP | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece o site A 192.168.1.0/24 (R1 G0/0 .1, PC1 .11) e o site B 192.168.2.0/24 (R2 G0/0 .1, PC2 .11), cada PC com o seu roteador como gateway.
2. Enderece os links do ISP: R1 G0/1 203.0.113.1/30 a ISP G0/0 .2, e R2 G0/1 198.51.100.1/30 a ISP G0/1 .2. Rotas padrão: R1 para 203.0.113.2, R2 para 198.51.100.2. O ISP não recebe rota estática.
3. Se o R1 ou o R2 recusar `crypto isakmp`: `license boot module c2900 technology-package securityk9`, aceite, salve e faça `reload`.
4. No R1 e no R2, `crypto isakmp policy 10` com `encryption aes 256`, `hash sha`, `authentication pre-share`, `group 5` e `lifetime 86400`. Depois `crypto isakmp key Vpnkey123 address` com o endereço público do outro roteador.
5. Nos dois: `crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac`, e a lista de acesso 110 que permite ip da própria LAN para a outra LAN.
6. Nos dois: `crypto map VPN-MAP 10 ipsec-isakmp` com `set peer`, `set transform-set VPN-SET` e `match address 110`. Na G0/1, `crypto map VPN-MAP`.

## Confira seu trabalho

1. No PC1, Command Prompt: `ping 192.168.2.11`, duas ou três vezes. Os primeiros pings se perdem enquanto o túnel sobe, depois o PC2 responde.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/check-1.png)

2. No R1: `show crypto isakmp sa`. Uma linha com 198.51.100.1 no estado QM_IDLE, ACTIVE.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/check-2.png)

3. No R1: `show crypto ipsec sa`. Pacotes encapsulados e desencapsulados, os dois acima de zero, entre 192.168.1.0 e 192.168.2.0.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/check-3.png)

## Pegadinhas comuns da prova

- A fase 1 (ISAKMP) precisa combinar em criptografia, hash, autenticação e grupo. O transform set é da fase 2.
- Com PAT na mesma interface, o tráfego da VPN precisa ficar fora da lista de acesso do NAT.

<details>
<summary>Dicas</summary>

- O túnel só começa quando há tráfego que combina com a lista 110: envie antes um ping.
- As duas listas de acesso são o espelho uma da outra.
- A busca de rota vem antes do crypto map, então cada roteador precisa da sua rota padrão.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
hostname R1
license boot module c2900 technology-package securityk9
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key Vpnkey123 address 198.51.100.1
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 198.51.100.1
 set transform-set VPN-SET
 match address 110
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 crypto map VPN-MAP
 no shutdown
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.2 255.255.255.252
 no shutdown
```

**R2**

```
hostname R2
license boot module c2900 technology-package securityk9
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
crypto isakmp key Vpnkey123 address 203.0.113.1
crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 203.0.113.1
 set transform-set VPN-SET
 match address 110
interface GigabitEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.252
 crypto map VPN-MAP
 no shutdown
ip route 0.0.0.0 0.0.0.0 198.51.100.2
```

**SW1**

```
hostname SW1
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 switchport mode access
 no shutdown
```

**SW2**

```
hostname SW2
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 switchport mode access
 no shutdown
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC1 não faz ping no PC2 e `show crypto isakmp sa` no R1 não tem linha QM_IDLE. `show crypto isakmp policy` mostra o grupo Diffie-Hellman 2 no R2 e o 5 no R1. **Correção:** No R2, `crypto isakmp policy 10`, `group 5`.

   ![Sintoma 1](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/fault-1.png)

   ![Sintoma 1](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/fault-1b.png)

2. **Sintoma:** Depois dessa correção o ping ainda falha. `show access-lists` no R2 tem 192.168.10.0 como destino na lista 110. **Correção:** No R2, `no access-list 110` e `access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255`.

   ![Sintoma 2](../../4-network-services-and-security/47-site-to-site-ipsec-vpn/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../44-dhcp-snooping-servidor-intruso/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../39-projeto-farm-de-servidores-dhcp-dns-web-ftp-email/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20site-to-site%20IPsec%20VPN%20between%20two%20routers.%20Three%202911%20routers%20R1%2C%20ISP%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%2C%20R1%20G0%2F1%20to%20ISP%20G0%2F0%2C%20ISP%20G0%2F1%20to%20R2%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW2%20G0%2F1%2C%20and%20PC2%20on%20SW2%20F0%2F1.%20Site%20A%20LAN%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Site%20B%20LAN%20192.168.2.0%2F24%20with%20R2%20G0%2F0%20at%20.1%20and%20PC2%20at%20.11.%20Each%20PC%20uses%20its%20router%20as%20the%20gateway.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20R2%20G0%2F1%20is%20198.51.100.1%2F30%20and%20ISP%20G0%2F1%20is%20198.51.100.2%2F30.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20R2%20a%20default%20route%20to%20198.51.100.2.%20ISP%20has%20no%20static%20routes%2C%20so%20it%20knows%20neither%20LAN.%20No%20NAT.%20On%20R1%20and%20R2%20the%20securityk9%20license%20is%20on.%20ISAKMP%20policy%2010%3A%20encryption%20aes%20256%2C%20hash%20sha%2C%20authentication%20pre-share%2C%20group%205%2C%20lifetime%2086400.%20Pre-shared%20key%20Vpnkey123%20for%20the%20other%20router%27s%20public%20address.%20Transform%20set%20VPN-SET%20esp-aes%20256%20esp-sha-hmac.%20Access%20list%20110%20permits%20ip%20from%20the%20own%20LAN%20to%20the%20other%20LAN.%20Crypto%20map%20VPN-MAP%2010%20ipsec-isakmp%20with%20the%20other%20router%20as%20peer%2C%20transform%20set%20VPN-SET%20and%20match%20address%20110%2C%20applied%20on%20G0%2F1.%20PC1%20pings%20PC2%20through%20the%20tunnel.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=47-site-to-site-ipsec-vpn-bottom).
