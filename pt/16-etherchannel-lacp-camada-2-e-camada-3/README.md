# 16. EtherChannel com LACP, camada 2 e camada 3: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/) · [Español](../../es/16-etherchannel-lacp-capa-2-y-capa-3/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, MLS1, MLS2, PC1, PC2](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/topology.png)

Um EtherChannel LACP de camada 2 em trunk liga um 2960 a um 3560, e um EtherChannel LACP de camada 3 com endereço próprio liga dois 3560.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 2.1.c (EtherChannel com LACP).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.4 (EtherChannel (LACP)).

## O que você aprende

- Agrupar dois enlaces num EtherChannel de camada 2 com LACP
- Montar um port-channel roteado (camada 3) com endereço IP
- Ler `show etherchannel summary` e casar os modos LACP das duas pontas

## Download

| Arquivo | O que é |
|---|---|
| [`etherchannel-lacp-layer-2-layer-3-start.pkt`](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/etherchannel-lacp-layer-2-layer-3-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`etherchannel-lacp-layer-2-layer-3-solution.pkt`](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/etherchannel-lacp-layer-2-layer-3-solution.pkt) | O laboratório pronto |
| [`etherchannel-lacp-layer-2-layer-3-broken.pkt`](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/etherchannel-lacp-layer-2-layer-3-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20LACP%20EtherChannel%20lab%2C%20layer%202%20and%20layer%203.%20One%202960%20switch%20SW1%20and%20two%203560-24PS%20multilayer%20switches%20MLS1%20and%20MLS2.%20Layer%202%3A%20SW1%20G0%2F1%20and%20G0%2F2%20to%20MLS1%20G0%2F1%20and%20G0%2F2%20bundled%20as%20Port-channel%201%20with%20channel-group%201%20mode%20active%20on%20both%20sides%2C%20an%20802.1Q%20trunk.%20Layer%203%3A%20MLS1%20F0%2F23%20and%20F0%2F24%20to%20MLS2%20F0%2F23%20and%20F0%2F24%20bundled%20as%20Port-channel%202%20with%20no%20switchport%2C%2010.0.0.1%2F30%20on%20MLS1%20and%2010.0.0.2%2F30%20on%20MLS2%2C%20channel-group%202%20mode%20active%20on%20MLS1%20and%20mode%20passive%20on%20MLS2.%20VLAN%2010%20on%20SW1%20and%20MLS1%2C%20MLS1%20SVI%20Vlan10%20192.168.10.1%2F24%2C%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11.%20VLAN%2020%20on%20MLS2%2C%20MLS2%20SVI%20Vlan20%20192.168.20.1%2F24%2C%20PC2%20on%20MLS2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11.%20Both%20multilayer%20switches%20have%20ip%20routing%20and%20a%20static%20route%20to%20the%20other%27s%20LAN%20over%2010.0.0.0%2F30.%20PC1%20pings%20PC2.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=16-etherchannel-lacp-layer-2-layer-3-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-16: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| MLS1 | 3560-24PS | Layer 3 switch |
| MLS2 | 3560-24PS | Layer 3 switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No SW1 G0/1 e G0/2 e no MLS1 G0/1 e G0/2: `channel-group 1 mode active`, depois configure o Port-channel 1 como trunk.
2. Crie a VLAN 10 no SW1 e no MLS1, coloque o SW1 F0/1 nela e dê à interface Vlan10 do MLS1 192.168.10.1/24.
3. No MLS1 e no MLS2 F0/23 e F0/24: `no switchport`, depois `channel-group 2 mode active` no MLS1 e `mode passive` no MLS2.
4. Dê ao Port-channel 2 `no switchport` e 10.0.0.1/30 no MLS1, 10.0.0.2/30 no MLS2.
5. No MLS2, crie a VLAN 20, coloque F0/1 nela e dê à interface Vlan20 192.168.20.1/24.
6. Ligue `ip routing` nos dois e adicione uma rota estática para a outra LAN. Dê ao PC1 192.168.10.11/24 com gateway 192.168.10.1 e ao PC2 192.168.20.11/24 com gateway 192.168.20.1, e faça ping do PC1 ao PC2.

## Confira seu trabalho

1. No SW1: `show etherchannel summary`. Po1(SU) com o protocolo LACP e Gig0/1(P), Gig0/2(P).

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/check-1.png)

2. No MLS1: `show etherchannel summary`. Po1(SU) com Gig0/1(P) e Gig0/2(P), Po2(RU) com Fa0/23(P) e Fa0/24(P).

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/check-2.png)

3. No PC1, Desktop > Command Prompt: `ping 192.168.20.11`. Resposta do PC2. O primeiro ping ou os dois primeiros podem se perder.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/check-3.png)

## Pegadinhas comuns da prova

- `mode on` força o grupo sem LACP, então ele nunca se forma com um lado que usa LACP.
- Uma porta em (s) suspended ou (I) stand-alone em `show etherchannel summary` não leva tráfego do grupo.

<details>
<summary>Dicas</summary>

- O S de (SU) é camada 2, o R de (RU) é camada 3, o U é em uso.
- Coloque `no switchport` nas portas membro antes do channel-group num grupo de camada 3.
- active com active ou active com passive formam o grupo. Em switches reais, passive com passive nunca.

</details>

<details>
<summary>Configurações completas da solução</summary>

**SW1**

```
hostname SW1
!
vlan 10
 name USERS10
interface Port-channel1
 switchport mode trunk
interface GigabitEthernet0/1
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface GigabitEthernet0/2
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
!
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
!
end
```

**MLS1**

```
hostname MLS1
!
ip routing
!
vlan 10
 name USERS10
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Port-channel2
 no switchport
 ip address 10.0.0.1 255.255.255.252
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface GigabitEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface FastEthernet0/23
 no switchport
 no ip address
 channel-group 2 mode active
 no shutdown
interface FastEthernet0/24
 no switchport
 no ip address
 channel-group 2 mode active
 no shutdown
!
!
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
ip route 192.168.20.0 255.255.255.0 10.0.0.2
!
end
```

**MLS2**

```
hostname MLS2
!
ip routing
!
vlan 20
 name USERS20
interface Port-channel2
 no switchport
 ip address 10.0.0.2 255.255.255.252
interface FastEthernet0/23
 no switchport
 no ip address
 channel-group 2 mode passive
 no shutdown
interface FastEthernet0/24
 no switchport
 no ip address
 channel-group 2 mode passive
 no shutdown
!
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 20
 no shutdown
!
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
ip route 192.168.10.0 255.255.255.0 10.0.0.1
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** `show etherchannel summary` no SW1 mostra a Gig0/1(P), mas não a Gig0/2. No MLS1, a Gig0/2 está em (I), stand-alone. **Correção:** No SW1 G0/2, `channel-group 1 mode active` (estava em mode on).

   ![Sintoma 1](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/fault-1.png)

2. **Sintoma:** O PC1 não pinga o PC2. `show etherchannel summary` no MLS1 ainda mostra Po2(RU), mas o MLS1 não alcança 10.0.0.2. **Correção:** No MLS2 interface Port-channel 2, `ip address 10.0.0.2 255.255.255.252` (era 10.0.0.6, em outra sub-rede).

   ![Sintoma 2](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/fault-2.png)

   ![Sintoma 2](../../2-switching-and-network-access/16-etherchannel-lacp-layer-2-layer-3/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../53-root-guard-e-storm-control/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../18-telefones-ip-vlan-de-voz/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20LACP%20EtherChannel%20lab%2C%20layer%202%20and%20layer%203.%20One%202960%20switch%20SW1%20and%20two%203560-24PS%20multilayer%20switches%20MLS1%20and%20MLS2.%20Layer%202%3A%20SW1%20G0%2F1%20and%20G0%2F2%20to%20MLS1%20G0%2F1%20and%20G0%2F2%20bundled%20as%20Port-channel%201%20with%20channel-group%201%20mode%20active%20on%20both%20sides%2C%20an%20802.1Q%20trunk.%20Layer%203%3A%20MLS1%20F0%2F23%20and%20F0%2F24%20to%20MLS2%20F0%2F23%20and%20F0%2F24%20bundled%20as%20Port-channel%202%20with%20no%20switchport%2C%2010.0.0.1%2F30%20on%20MLS1%20and%2010.0.0.2%2F30%20on%20MLS2%2C%20channel-group%202%20mode%20active%20on%20MLS1%20and%20mode%20passive%20on%20MLS2.%20VLAN%2010%20on%20SW1%20and%20MLS1%2C%20MLS1%20SVI%20Vlan10%20192.168.10.1%2F24%2C%20PC1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11.%20VLAN%2020%20on%20MLS2%2C%20MLS2%20SVI%20Vlan20%20192.168.20.1%2F24%2C%20PC2%20on%20MLS2%20F0%2F1%20in%20VLAN%2020%20at%20192.168.20.11.%20Both%20multilayer%20switches%20have%20ip%20routing%20and%20a%20static%20route%20to%20the%20other%27s%20LAN%20over%2010.0.0.0%2F30.%20PC1%20pings%20PC2.%20Leave%20every%20trunk%20on%20its%20default%20allowed%20VLAN%20list%2C%20with%20no%20switchport%20trunk%20allowed%20vlan%20line%20on%20any%20interface.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=16-etherchannel-lacp-layer-2-layer-3-bottom).
