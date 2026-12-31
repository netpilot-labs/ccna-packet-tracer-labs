# 11. Trunks: 802.1Q, VLANs permitidas e a VLAN nativa: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/) · [Español](../../es/11-troncales-802-1q-vlan-nativa/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, SW2, PC-A1, PC-B1, PC-A2, PC-B2](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/topology.png)

Dois switches 2960 levam duas VLANs por um trunk 802.1Q estático com a VLAN nativa 99 e uma lista de VLANs permitidas enxuta.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 2.1.b (Trunks 802.1Q), 2.4 (Conectividade de camada 2 e 3 com show, ping e traceroute).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.1 (VLANs), 2.2 (Trunks e 802.1Q).

## O que você aprende

- Montar um trunk 802.1Q estático e desligar o DTP
- Definir a VLAN nativa e as VLANs permitidas nas duas pontas
- Perceber uma VLAN nativa diferente nas pontas e uma VLAN que falta no trunk

## Download

| Arquivo | O que é |
|---|---|
| [`trunks-802-1q-native-vlan-start.pkt`](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/trunks-802-1q-native-vlan-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`trunks-802-1q-native-vlan-solution.pkt`](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/trunks-802-1q-native-vlan-solution.pkt) | O laboratório pronto |
| [`trunks-802-1q-native-vlan-broken.pkt`](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/trunks-802-1q-native-vlan-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20802.1Q%20trunk%20lab.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2099%20NATIVE%20on%20both%20switches.%20PC-A1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC-B1%20on%20SW1%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC-A2%20on%20SW2%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC-B2%20on%20SW2%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20G0%2F1%20on%20both%20switches%20is%20a%20static%20802.1Q%20trunk%20with%20switchport%20nonegotiate%2C%20native%20VLAN%2099%20and%20allowed%20VLANs%2010%2C%2020%20and%2099.%20PC-A1%20pings%20PC-A2%20and%20PC-B1%20pings%20PC-B2%20across%20the%20trunk.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=11-trunks-802-1q-native-vlan-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC-A1 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Nos dois switches, crie a VLAN 10 SALES, a VLAN 20 ENG e a VLAN 99 NATIVE.
2. Coloque F0/1 na VLAN 10 e F0/2 na VLAN 20 em ambos os switches.
3. Configure G0/1 como trunk nos dois switches: `switchport mode trunk`, `switchport nonegotiate`, VLAN nativa 99, VLANs permitidas 10, 20 e 99.
4. Dê ao PC-A1 e PC-A2 192.168.10.11 e .12, ao PC-B1 e PC-B2 192.168.20.11 e .12, todos /24.
5. Faça ping do PC-A1 ao PC-A2 e do PC-B1 ao PC-B2.

## Confira seu trabalho

1. No PC-A1, Desktop > Command Prompt: `ping 192.168.10.12`. No PC-B1: `ping 192.168.20.12`. Resposta do PC-A2 e do PC-B2.

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/check-1b.png)

2. No SW1: `show interfaces trunk`. Gig0/1 em modo on, encapsulamento 802.1q, trunking, VLAN nativa 99, VLANs 10, 20 e 99 permitidas e ativas.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/check-2.png)

3. No SW2: `show interfaces g0/1 switchport`. Administrative Mode: trunk, Negotiation of Trunking: Off, Trunking Native Mode VLAN: 99 (NATIVE).

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/check-3.png)

## Pegadinhas comuns da prova

- VLAN nativa diferente nas pontas não derruba o trunk: gera uma mensagem do CDP e mistura quadros sem tag entre duas VLANs.
- `switchport trunk allowed vlan 10,99` substitui a lista. Use `allowed vlan add 20` para somar uma VLAN.

<details>
<summary>Dicas</summary>

- Configure o trunk nas duas pontas: um lado em trunk e o outro em access não é trunk.
- `switchport nonegotiate` corta os quadros DTP, então defina o modo trunk à mão antes.
- Compare `show interfaces trunk` nos dois switches linha por linha: a VLAN nativa e a lista permitida precisam bater.

</details>

<details>
<summary>Configurações completas da solução</summary>

**SW1**

```
hostname SW1
!
vlan 10
 name SALES
vlan 20
 name ENG
vlan 99
 name NATIVE
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
!
end
```

**SW2**

```
hostname SW2
!
vlan 10
 name SALES
vlan 20
 name ENG
vlan 99
 name NATIVE
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O SW1 e o SW2 mostram %CDP-4-NATIVE_VLAN_MISMATCH na G0/1, e `show interfaces trunk` no SW2 mostra a VLAN nativa 1. **Correção:** No SW2 G0/1, `switchport trunk native vlan 99`.

   ![Sintoma 1](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/fault-1.png)

2. **Sintoma:** O PC-A1 pinga o PC-A2, mas o PC-B1 não chega ao PC-B2. `show interfaces trunk` no SW1 só permite as VLANs 10 e 99. **Correção:** No SW1 G0/1, `switchport trunk allowed vlan 10,20,99`.

   ![Sintoma 2](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/fault-2.png)

   ![Sintoma 2](../../2-switching-and-network-access/11-trunks-802-1q-native-vlan/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../10-vlans-portas-de-acesso-dados-e-voz/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../12-roteamento-entre-vlans-router-on-a-stick/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20802.1Q%20trunk%20lab.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2099%20NATIVE%20on%20both%20switches.%20PC-A1%20on%20SW1%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.11%2C%20PC-B1%20on%20SW1%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.11%2C%20PC-A2%20on%20SW2%20F0%2F1%20in%20VLAN%2010%20at%20192.168.10.12%2C%20PC-B2%20on%20SW2%20F0%2F2%20in%20VLAN%2020%20at%20192.168.20.12.%20G0%2F1%20on%20both%20switches%20is%20a%20static%20802.1Q%20trunk%20with%20switchport%20nonegotiate%2C%20native%20VLAN%2099%20and%20allowed%20VLANs%2010%2C%2020%20and%2099.%20PC-A1%20pings%20PC-A2%20and%20PC-B1%20pings%20PC-B2%20across%20the%20trunk.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=11-trunks-802-1q-native-vlan-bottom).
