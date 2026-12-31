# 13. Roteamento entre VLANs num switch de camada 3 com SVIs: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/) · [Español](../../es/13-enrutamiento-inter-vlan-switch-capa-3-svi/) · Português

![Área de trabalho do Packet Tracer do laboratório: MLS1, SW1, PC1, PC2, PC3, PC4, PC5](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/topology.png)

Um switch multicamada 3560 roteia entre três VLANs com SVIs, uma nas suas próprias portas e duas por um trunk até um 2960.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 2.1.a (Interfaces de camada 2 e camada 3), 2.1.d (Interfaces virtuais de switch (SVI)), 2.4 (Conectividade de camada 2 e 3 com show, ping e traceroute).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.1 (VLANs), 3.1 (Tabela de roteamento).

## O que você aprende

- Ligar o roteamento num switch multicamada com `ip routing`
- Criar SVIs como gateway de cada VLAN
- Montar um trunk num 3560, que pede antes o encapsulamento

## Download

| Arquivo | O que é |
|---|---|
| [`layer-3-switch-svi-inter-vlan-routing-start.pkt`](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/layer-3-switch-svi-inter-vlan-routing-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`layer-3-switch-svi-inter-vlan-routing-solution.pkt`](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/layer-3-switch-svi-inter-vlan-routing-solution.pkt) | O laboratório pronto |
| [`layer-3-switch-svi-inter-vlan-routing-broken.pkt`](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/layer-3-switch-svi-inter-vlan-routing-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20inter-VLAN%20routing%20on%20a%20layer%203%20switch.%20One%203560-24PS%20multilayer%20switch%20MLS1%20and%20one%202960%20switch%20SW1%20joined%20MLS1%20G0%2F1%20to%20SW1%20G0%2F1%20as%20an%20802.1Q%20trunk%20%28switchport%20trunk%20encapsulation%20dot1q%20on%20MLS1%29.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2030%20IT%20%28192.168.30.0%2F24%29%20on%20both%20switches.%20MLS1%20has%20ip%20routing%20and%20SVIs%20Vlan10%2C%20Vlan20%20and%20Vlan30%20at%20.1%20in%20each%20VLAN.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20.11%20and%20.12%2C%20PC3%20and%20PC4%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20.11%20and%20.12%2C%20PC5%20on%20MLS1%20F0%2F1%20in%20VLAN%2030%20at%20.11%2C%20each%20with%20its%20VLAN%27s%20.1%20as%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=13-layer-3-switch-svi-inter-vlan-routing-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| MLS1 | 3560-24PS | Layer 3 switch |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| PC5 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No MLS1 e no SW1, crie a VLAN 10 SALES, a VLAN 20 ENG e a VLAN 30 IT.
2. No SW1, coloque F0/1 e F0/2 na VLAN 10 e F0/3 e F0/4 na VLAN 20. No MLS1, coloque F0/1 na VLAN 30.
3. Configure MLS1 G0/1 e SW1 G0/1 como trunk (no MLS1: antes `switchport trunk encapsulation dot1q`).
4. No MLS1, `ip routing` e as interfaces Vlan10, Vlan20 e Vlan30 com o endereço .1 de cada VLAN.
5. Dê a cada PC o endereço .11 ou .12 e o .1 da sua VLAN como gateway, e faça ping entre VLANs.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ping 192.168.20.12` e `ping 192.168.30.11`. Resposta do PC4 e do PC5. O primeiro ping pode falhar enquanto o ARP resolve.

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/check-1.png)

2. No MLS1: `show ip route`. Rotas C para 192.168.10.0/24, 192.168.20.0/24 e 192.168.30.0/24 na Vlan10, Vlan20 e Vlan30.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/check-2.png)

3. No MLS1: `show ip interface brief`. Vlan10, Vlan20 e Vlan30 up/up com 192.168.10.1, 192.168.20.1 e 192.168.30.1.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/check-3.png)

## Pegadinhas comuns da prova

- Um PC que pinga o próprio gateway mas nenhuma outra VLAN aponta para o roteamento desligado, não para um endereço errado.
- `show ip route` num switch sem `ip routing` não mostra nenhuma rota conectada.

<details>
<summary>Dicas</summary>

- Uma SVI fica down até a VLAN existir e ter uma porta ativa, local ou num trunk.
- Sem `ip routing`, o 3560 responde ao ping de cada SVI mas não roteia nada.
- `switchport mode trunk` num 3560 falha até definir o encapsulamento.

</details>

<details>
<summary>Configurações completas da solução</summary>

**MLS1**

```
hostname MLS1
ip routing
vlan 10
 name SALES
vlan 20
 name ENG
vlan 30
 name IT
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 30
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface Vlan30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
```

**SW1**

```
hostname SW1
vlan 10
 name SALES
vlan 20
 name ENG
vlan 30
 name IT
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC1, o PC2 e o PC5 pingam o próprio gateway, mas nenhum chega a outra VLAN. `show ip route` no MLS1 não tem rotas C. **Correção:** No MLS1, `ip routing`.

   ![Sintoma 1](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/fault-1.png)

   ![Sintoma 1](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/fault-1b.png)

2. **Sintoma:** O PC3 e o PC4 não pingam 192.168.20.1, e `show ip interface brief` mostra a Vlan20 administratively down. **Correção:** No MLS1 interface Vlan20, `no shutdown`.

   ![Sintoma 2](../../2-switching-and-network-access/13-layer-3-switch-svi-inter-vlan-routing/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../12-roteamento-entre-vlans-router-on-a-stick/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../14-cdp-lldp-descoberta-de-vizinhos/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20inter-VLAN%20routing%20on%20a%20layer%203%20switch.%20One%203560-24PS%20multilayer%20switch%20MLS1%20and%20one%202960%20switch%20SW1%20joined%20MLS1%20G0%2F1%20to%20SW1%20G0%2F1%20as%20an%20802.1Q%20trunk%20%28switchport%20trunk%20encapsulation%20dot1q%20on%20MLS1%29.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2030%20IT%20%28192.168.30.0%2F24%29%20on%20both%20switches.%20MLS1%20has%20ip%20routing%20and%20SVIs%20Vlan10%2C%20Vlan20%20and%20Vlan30%20at%20.1%20in%20each%20VLAN.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20.11%20and%20.12%2C%20PC3%20and%20PC4%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20.11%20and%20.12%2C%20PC5%20on%20MLS1%20F0%2F1%20in%20VLAN%2030%20at%20.11%2C%20each%20with%20its%20VLAN%27s%20.1%20as%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=13-layer-3-switch-svi-inter-vlan-routing-bottom).
