# 12. Roteamento entre VLANs com router-on-a-stick: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/) · [Español](../../es/12-enrutamiento-inter-vlan-router-on-a-stick/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, PC-S1, PC-S2, PC-H1, PC-H2, PC-I1, PC-I2](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/topology.png)

Um roteador 2911 roteia entre três VLANs de um switch 2960 por um único trunk 802.1Q, com dois PCs em cada VLAN.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 1.3 (Endereçamento IPv4 e sub-redes), 2.1.b (Trunks 802.1Q).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.6 (Endereçamento IPv4 e sub-redes), 2.1 (VLANs), 2.2 (Trunks e 802.1Q).

## O que você aprende

- Colocar portas do switch em VLANs e levá-las por um trunk 802.1Q
- Rotear entre VLANs com subinterfaces do roteador
- Ler `show vlan brief`, `show interfaces trunk` e `show ip interface brief` para achar uma falha

## Download

| Arquivo | O que é |
|---|---|
| [`router-on-a-stick-inter-vlan-routing-start.pkt`](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/router-on-a-stick-inter-vlan-routing-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`router-on-a-stick-inter-vlan-routing-solution.pkt`](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/router-on-a-stick-inter-vlan-routing-solution.pkt) | O laboratório pronto |
| [`router-on-a-stick-inter-vlan-routing-broken.pkt`](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/router-on-a-stick-inter-vlan-routing-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20router-on-a-stick%20inter-VLAN%20routing.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20and%20six%20PCs%3A%20PC-S1%20and%20PC-S2%20in%20VLAN%2010%20%28Sales%2C%20192.168.10.0%2F24%29%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC-H1%20and%20PC-H2%20in%20VLAN%2020%20%28HR%2C%20192.168.20.0%2F24%29%20on%20F0%2F3%20and%20F0%2F4%2C%20PC-I1%20and%20PC-I2%20in%20VLAN%2030%20%28IT%2C%20192.168.30.0%2F24%29%20on%20F0%2F5%20and%20F0%2F6.%20R1%20G0%2F0%20is%20an%20802.1Q%20trunk%20to%20SW1%20G0%2F1%20with%20sub-interfaces%20G0%2F0.10%2C%20G0%2F0.20%2C%20G0%2F0.30%20using%20.1%20as%20each%20gateway.%20PCs%20use%20static%20addresses%20.10%20and%20.11.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=12-router-on-a-stick-inter-vlan-routing-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC-S1 | PC-PT | PC |
| PC-S2 | PC-PT | PC |
| PC-H1 | PC-PT | PC |
| PC-H2 | PC-PT | PC |
| PC-I1 | PC-PT | PC |
| PC-I2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No SW1, crie a VLAN 10 Sales, a VLAN 20 HR e a VLAN 30 IT. Coloque F0/1 e F0/2 na VLAN 10, F0/3 e F0/4 na VLAN 20, F0/5 e F0/6 na VLAN 30.
2. Configure o SW1 G0/1 como trunk 802.1Q.
3. No R1, ative a G0/0 e crie as subinterfaces G0/0.10, G0/0.20 e G0/0.30, cada uma com `encapsulation dot1Q <vlan>` e o endereço .1 da sua VLAN.
4. Dê ao PC-S1, PC-H1 e PC-I1 o endereço .10 da sua VLAN e aos outros o .11, cada um com o .1 da sua VLAN como gateway.
5. Faça ping de cada VLAN para as outras duas.

## Confira seu trabalho

1. No PC-S1, Desktop > Command Prompt: `ping 192.168.20.10` e `ping 192.168.30.11`. Resposta dos dois. O primeiro ping pode falhar enquanto o ARP resolve.

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/check-1.png)

2. No SW1: `show interfaces trunk`. G0/1 em trunk, VLANs 10, 20 e 30 permitidas e ativas.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/check-2.png)

3. No R1: `show ip interface brief`. G0/0.10, G0/0.20 e G0/0.30 up/up com 192.168.10.1, 192.168.20.1 e 192.168.30.1.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/check-3.png)

## Pegadinhas comuns da prova

- O número da subinterface (G0/0.20) é só um nome: a linha `encapsulation dot1Q 20` decide a VLAN.
- A lista de VLANs permitidas de um trunk pode deixar uma VLAN de fora mesmo com o trunk ativo.

<details>
<summary>Dicas</summary>

- Uma subinterface precisa de `encapsulation dot1Q` antes de aceitar um endereço IP.
- A G0/0 física precisa de `no shutdown`. As subinterfaces seguem ela.
- Se uma VLAN não sai da própria sub-rede, compare a tag da subinterface com o número da VLAN.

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
 no ip address
 no shutdown
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
!
end
```

**SW1**

```
hostname SW1
!
vlan 10
 name Sales
vlan 20
 name HR
vlan 30
 name IT
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
!
interface FastEthernet0/5
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/6
 switchport mode access
 switchport access vlan 30
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** Os PCs de HR não pingam o gateway 192.168.20.1. **Correção:** No R1 G0/0.20, `encapsulation dot1Q 20` (estava com a tag 21).

   ![Sintoma 1](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/fault-1.png)

2. **Sintoma:** O PC-H2 continua sem chegar às outras VLANs depois dessa correção, e o PC-H1 chega. **Correção:** No PC-H2, coloque o gateway 192.168.20.1 (estava 192.168.20.254).

   ![Sintoma 2](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/fault-2.png)

3. **Sintoma:** Os PCs de IT não chegam a nada fora da VLAN 30. **Correção:** No SW1 G0/1, `switchport trunk allowed vlan 10,20,30` (faltava a VLAN 30).

   ![Sintoma 3](../../2-switching-and-network-access/12-router-on-a-stick-inter-vlan-routing/images/fault-3.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../11-trunks-802-1q-vlan-nativa/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../13-roteamento-entre-vlans-switch-camada-3-svi/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20router-on-a-stick%20inter-VLAN%20routing.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20and%20six%20PCs%3A%20PC-S1%20and%20PC-S2%20in%20VLAN%2010%20%28Sales%2C%20192.168.10.0%2F24%29%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC-H1%20and%20PC-H2%20in%20VLAN%2020%20%28HR%2C%20192.168.20.0%2F24%29%20on%20F0%2F3%20and%20F0%2F4%2C%20PC-I1%20and%20PC-I2%20in%20VLAN%2030%20%28IT%2C%20192.168.30.0%2F24%29%20on%20F0%2F5%20and%20F0%2F6.%20R1%20G0%2F0%20is%20an%20802.1Q%20trunk%20to%20SW1%20G0%2F1%20with%20sub-interfaces%20G0%2F0.10%2C%20G0%2F0.20%2C%20G0%2F0.30%20using%20.1%20as%20each%20gateway.%20PCs%20use%20static%20addresses%20.10%20and%20.11.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=12-router-on-a-stick-inter-vlan-routing-bottom).
