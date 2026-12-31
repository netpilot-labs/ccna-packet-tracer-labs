# 10. VLANs: portas de acesso para dados e voz: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/) · [Español](../../es/10-vlans-puertos-de-acceso-datos-y-voz/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, PC-S1, PC-S2, PC-E1, PC-E2](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/topology.png)

Um switch 2960 separa quatro PCs em duas VLANs, com uma VLAN de voz em cada porta de PC pronta para um telefone IP.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐ · **Tempo:** uns 25 minutos

**CCNA 200-301 v2.0:** 2.2.a (Portas para PCs e impressoras), 2.2.c (Portas para telefones IP).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.1 (VLANs).

## O que você aprende

- Criar VLANs com nome e colocar portas de acesso nelas
- Adicionar uma VLAN de voz a uma porta de acesso junto da VLAN de dados
- Ler `show vlan brief` e `show interfaces switchport` para achar uma porta no lugar errado

## Download

| Arquivo | O que é |
|---|---|
| [`vlans-access-ports-data-voice-start.pkt`](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/vlans-access-ports-data-voice-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`vlans-access-ports-data-voice-solution.pkt`](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/vlans-access-ports-data-voice-solution.pkt) | O laboratório pronto |
| [`vlans-access-ports-data-voice-broken.pkt`](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/vlans-access-ports-data-voice-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLAN%20lab%20with%20access%20ports%20for%20data%20and%20voice.%20One%202960%20switch%20SW1%20and%20four%20PCs.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2050%20VOICE.%20PC-S1%20and%20PC-S2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20192.168.10.11%20and%20.12%2C%20PC-E1%20and%20PC-E2%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20192.168.20.11%20and%20.12.%20F0%2F1%20to%20F0%2F4%20are%20static%20access%20ports%20with%20switchport%20voice%20vlan%2050.%20Every%20unused%20port%20from%20F0%2F5%20to%20F0%2F24%20and%20G0%2F1%20to%20G0%2F2%20is%20shut%20down.%20PCs%20in%20the%20same%20VLAN%20ping%20each%20other%2C%20and%20PCs%20in%20different%20VLANs%20cannot.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=10-vlans-access-ports-data-voice-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| PC-S1 | PC-PT | PC |
| PC-S2 | PC-PT | PC |
| PC-E1 | PC-PT | PC |
| PC-E2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No SW1, crie a VLAN 10 SALES, a VLAN 20 ENG e a VLAN 50 VOICE.
2. Configure F0/1 a F0/4 como portas de acesso estáticas: F0/1 e F0/2 na VLAN 10, F0/3 e F0/4 na VLAN 20.
3. Adicione `switchport voice vlan 50` de F0/1 a F0/4.
4. Desligue todas as portas sem uso: F0/5 a F0/24, G0/1 e G0/2.
5. Dê ao PC-S1 e PC-S2 192.168.10.11 e .12, ao PC-E1 e PC-E2 192.168.20.11 e .12, todos /24.
6. Faça ping dentro de cada VLAN e depois tente um ping entre VLANs.

## Confira seu trabalho

1. No PC-S1, Desktop > Command Prompt: `ping 192.168.10.12` e depois `ping 192.168.20.11`. Resposta do PC-S2. O ping ao PC-E1 falha: não há roteador entre as VLANs.

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/check-1.png)

2. No SW1: `show vlan brief`. A VLAN 10 SALES com Fa0/1 e Fa0/2, a VLAN 20 ENG com Fa0/3 e Fa0/4, e a VLAN 50 VOICE na lista.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/check-2.png)

3. No SW1: `show interfaces f0/1 switchport`. Administrative Mode: static access, Access Mode VLAN: 10 (SALES), Voice VLAN: 50.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/check-3.png)

## Pegadinhas comuns da prova

- Uma porta listada na VLAN 1 em `show vlan brief` nunca foi movida, diga o que disser o endereço do PC.
- Uma porta desligada não aparece como faltando em `show vlan brief`: veja `show interfaces status` e procure disabled.

<details>
<summary>Dicas</summary>

- `interface range f0/1 - 2` configura as duas portas de uma vez.
- A linha de VLAN de voz não muda a VLAN de acesso: uma porta leva as duas.
- Um PC da VLAN 10 nunca responde a um da VLAN 20 sem roteador, mesmo com os endereços certos.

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
vlan 50
 name VOICE
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 50
 spanning-tree portfast
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 50
 spanning-tree portfast
!
interface FastEthernet0/5
 shutdown
interface FastEthernet0/6
 shutdown
interface FastEthernet0/7
 shutdown
interface FastEthernet0/8
 shutdown
interface FastEthernet0/9
 shutdown
interface FastEthernet0/10
 shutdown
interface FastEthernet0/11
 shutdown
interface FastEthernet0/12
 shutdown
interface FastEthernet0/13
 shutdown
interface FastEthernet0/14
 shutdown
interface FastEthernet0/15
 shutdown
interface FastEthernet0/16
 shutdown
interface FastEthernet0/17
 shutdown
interface FastEthernet0/18
 shutdown
interface FastEthernet0/19
 shutdown
interface FastEthernet0/20
 shutdown
interface FastEthernet0/21
 shutdown
interface FastEthernet0/22
 shutdown
interface FastEthernet0/23
 shutdown
interface FastEthernet0/24
 shutdown
!
interface GigabitEthernet0/1
 shutdown
interface GigabitEthernet0/2
 shutdown
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC-S1 não pinga o PC-S2, embora os dois tenham endereços 192.168.10.x. **Correção:** No SW1 F0/2, `switchport access vlan 10` (estava na VLAN 20).

   ![Sintoma 1](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/fault-1.png)

2. **Sintoma:** `show interfaces f0/3 switchport` mostra Voice VLAN: none, então um telefone nessa porta cairia na VLAN de dados. **Correção:** No SW1 F0/3, `switchport voice vlan 50`.

   ![Sintoma 2](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/fault-2.png)

3. **Sintoma:** O PC-E2 não pinga o PC-E1, e `show interfaces status` mostra Fa0/4 disabled. **Correção:** No SW1 F0/4, `no shutdown`.

   ![Sintoma 3](../../2-switching-and-network-access/10-vlans-access-ports-data-voice/images/fault-3.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../56-diagnostico-de-conectividade-de-clientes/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../11-trunks-802-1q-vlan-nativa/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLAN%20lab%20with%20access%20ports%20for%20data%20and%20voice.%20One%202960%20switch%20SW1%20and%20four%20PCs.%20VLAN%2010%20SALES%20%28192.168.10.0%2F24%29%2C%20VLAN%2020%20ENG%20%28192.168.20.0%2F24%29%20and%20VLAN%2050%20VOICE.%20PC-S1%20and%20PC-S2%20on%20SW1%20F0%2F1%20and%20F0%2F2%20in%20VLAN%2010%20at%20192.168.10.11%20and%20.12%2C%20PC-E1%20and%20PC-E2%20on%20SW1%20F0%2F3%20and%20F0%2F4%20in%20VLAN%2020%20at%20192.168.20.11%20and%20.12.%20F0%2F1%20to%20F0%2F4%20are%20static%20access%20ports%20with%20switchport%20voice%20vlan%2050.%20Every%20unused%20port%20from%20F0%2F5%20to%20F0%2F24%20and%20G0%2F1%20to%20G0%2F2%20is%20shut%20down.%20PCs%20in%20the%20same%20VLAN%20ping%20each%20other%2C%20and%20PCs%20in%20different%20VLANs%20cannot.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=10-vlans-access-ports-data-voice-bottom).
