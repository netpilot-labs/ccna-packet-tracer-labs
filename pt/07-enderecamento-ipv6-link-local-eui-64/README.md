# 7. Endereçamento IPv6: global, link-local, local única e EUI-64: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/) · [Español](../../es/07-direccionamiento-ipv6-link-local-eui-64/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SW2, PC1, PC2](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/topology.png)

Um roteador, duas LANs IPv6: um endereço global, um local único e um link-local em uma interface, e um endereço EUI-64 na outra.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 1.4 (Endereçamento e prefixos IPv6).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.8 (Endereçamento e prefixo IPv6), 1.9 (Tipos de endereço IPv6).

## O que você aprende

- Endereços unicast globais, locais únicos e link-local lado a lado
- Como o EUI-64 monta o ID da interface a partir do endereço MAC
- Por que um gateway link-local funciona para todos os hosts de uma LAN

## Download

| Arquivo | O que é |
|---|---|
| [`ipv6-addressing-link-local-eui64-start.pkt`](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/ipv6-addressing-link-local-eui64-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ipv6-addressing-link-local-eui64-solution.pkt`](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/ipv6-addressing-link-local-eui64-solution.pkt) | O laboratório pronto |
| [`ipv6-addressing-link-local-eui64-broken.pkt`](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/ipv6-addressing-link-local-eui64-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20IPv6%20addressing%20lab.%20One%202911%20router%20R1%20with%20ipv6%20unicast-routing.%20R1%20G0%2F0%20to%202960%20switch%20SW1%20G0%2F1%3A%20global%202001%3Adb8%3Aacad%3A1%3A%3A1%2F64%2C%20unique%20local%20fd00%3Aacad%3A1%3A%3A1%2F64%20and%20link-local%20fe80%3A%3A1.%20R1%20G0%2F1%20to%202960%20switch%20SW2%20G0%2F1%3A%20global%20from%202001%3Adb8%3Aacad%3A2%3A%3A%2F64%20with%20eui-64%20and%20link-local%20fe80%3A%3A1.%20PC1%20on%20SW1%20F0%2F1%20has%20the%20static%20address%202001%3Adb8%3Aacad%3A1%3A%3A10%2F64%20and%20PC2%20on%20SW2%20F0%2F1%20has%202001%3Adb8%3Aacad%3A2%3A%3A10%2F64%2C%20both%20with%20the%20gateway%20fe80%3A%3A1.%20PC1%20must%20ping%20PC2%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=07-ipv6-addressing-link-local-eui64-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No R1, ative `ipv6 unicast-routing`.
2. No R1 G0/0, adicione 2001:db8:acad:1::1/64, fd00:acad:1::1/64 e `ipv6 address fe80::1 link-local`. Ative a interface com `no shutdown`.
3. No R1 G0/1, adicione `ipv6 address 2001:db8:acad:2::/64 eui-64` e o link-local fe80::1. Ative a interface com `no shutdown`.
4. Dê ao PC1 2001:db8:acad:1::10/64 e ao PC2 2001:db8:acad:2::10/64, os dois com o gateway fe80::1.
5. Faça ping do PC1 para o PC2.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ping 2001:db8:acad:2::10`. Resposta do PC2.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/check-1.png)

2. No R1: `show ipv6 interface brief`. G0/0 com FE80::1, 2001:DB8:ACAD:1::1 e FD00:ACAD:1::1. G0/1 com FE80::1 e 2001:DB8:ACAD:2::1: o Packet Tracer monta este endereço EUI-64 a partir do link-local que você definiu na mão, não do MAC.

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/check-2.png)

3. No PC2: `ipconfig`. Endereço IPv6 2001:db8:acad:2::10 e gateway FE80::1.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/check-3.png)

## Pegadinhas comuns da prova

- fe80::/10 nunca sai do enlace, fd00::/8 é a faixa local única, 2000::/3 é global.
- `::` pode substituir uma sequência de grupos de zeros uma única vez em um endereço.

<details>
<summary>Dicas</summary>

- O EUI-64 divide o MAC de 48 bits, insere FFFE no meio e inverte o sétimo bit.
- O mesmo link-local fe80::1 pode estar em todas as interfaces: ele só precisa ser único no próprio enlace.
- Sem `ipv6 unicast-routing` o roteador responde pings, mas não encaminha nada.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 description to SW1
 no shutdown
 ipv6 address 2001:db8:acad:1::1/64
 ipv6 address fd00:acad:1::1/64
 ipv6 address fe80::1 link-local
!
interface GigabitEthernet0/1
 description to SW2
 no shutdown
 ipv6 address 2001:db8:acad:2::/64 eui-64
 ipv6 address fe80::1 link-local
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
!
interface GigabitEthernet0/1
 switchport mode access
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
!
interface GigabitEthernet0/1
 switchport mode access
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC1 pinga fe80::1 e 2001:db8:acad:1::1, mas não o PC2. **Correção:** No R1, `ipv6 unicast-routing`.

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/fault-1.png)

2. **Sintoma:** Depois dessa correção o PC1 continua sem chegar ao PC2, e o `ipconfig` no PC2 mostra o gateway FE80::2. **Correção:** Coloque o gateway IPv6 do PC2 em fe80::1 (estava fe80::2).

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/07-ipv6-addressing-link-local-eui64/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../05-sub-redes-vlsm-tres-lans/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../08-redes-sem-fio-wifi-ssid-canais/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20an%20IPv6%20addressing%20lab.%20One%202911%20router%20R1%20with%20ipv6%20unicast-routing.%20R1%20G0%2F0%20to%202960%20switch%20SW1%20G0%2F1%3A%20global%202001%3Adb8%3Aacad%3A1%3A%3A1%2F64%2C%20unique%20local%20fd00%3Aacad%3A1%3A%3A1%2F64%20and%20link-local%20fe80%3A%3A1.%20R1%20G0%2F1%20to%202960%20switch%20SW2%20G0%2F1%3A%20global%20from%202001%3Adb8%3Aacad%3A2%3A%3A%2F64%20with%20eui-64%20and%20link-local%20fe80%3A%3A1.%20PC1%20on%20SW1%20F0%2F1%20has%20the%20static%20address%202001%3Adb8%3Aacad%3A1%3A%3A10%2F64%20and%20PC2%20on%20SW2%20F0%2F1%20has%202001%3Adb8%3Aacad%3A2%3A%3A10%2F64%2C%20both%20with%20the%20gateway%20fe80%3A%3A1.%20PC1%20must%20ping%20PC2%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=07-ipv6-addressing-link-local-eui64-bottom).
