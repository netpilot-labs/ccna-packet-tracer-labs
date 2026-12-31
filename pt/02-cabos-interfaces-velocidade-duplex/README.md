# 2. Cabos e interfaces: velocidade, duplex e erros de interface: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/) · [Español](../../es/02-cables-interfaces-velocidad-duplex/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, SW2, PC1, PC2](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/topology.png)

Dois switches ligados por um cabo cruzado e dois PCs: configure velocidade e duplex na mão, desligue as portas sem uso e leia os contadores da interface.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐ · **Tempo:** uns 25 minutos

**CCNA 200-301 v2.0:** 1.1 (Problemas de interface e cabo).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.3 (Tipos de interface e cabeamento), 1.4 (Problemas de interface e cabo).

## O que você aprende

- Escolher o cabo de cada enlace: direto para um PC, cruzado entre dois switches
- Configurar velocidade e duplex e conferir no `show interfaces status`
- Identificar um duplex mismatch e uma porta desligada na saída da interface

## Download

| Arquivo | O que é |
|---|---|
| [`cables-interfaces-speed-duplex-start.pkt`](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/cables-interfaces-speed-duplex-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`cables-interfaces-speed-duplex-solution.pkt`](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/cables-interfaces-speed-duplex-solution.pkt) | O laboratório pronto |
| [`cables-interfaces-speed-duplex-broken.pkt`](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/cables-interfaces-speed-duplex-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20cables%2C%20interfaces%2C%20speed%20and%20duplex.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20F0%2F24%20to%20SW2%20F0%2F24%20with%20a%20copper%20cross-over%20cable.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1%20with%20straight-through%20cables%2C%20addresses%20192.168.1.10%20and%20192.168.1.11%20in%20192.168.1.0%2F24.%20On%20both%20switches%20F0%2F24%20has%20speed%20100%2C%20duplex%20full%20and%20the%20description%20link%20to%20the%20other%20switch%2C%20and%20the%20unused%20ports%20F0%2F2%20to%20F0%2F23%20are%20shut%20down.%20PC1%20must%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=02-cables-interfaces-speed-duplex-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Confira os cabos: PCs com cabo direto, F0/24 com F0/24 com cabo cruzado.
2. Nos dois switches, configure a F0/24 com `speed 100` e `duplex full` e uma descrição.
3. Desligue as portas sem uso F0/2 até F0/23 com `interface range`.
4. Dê ao PC1 192.168.1.10/24 e ao PC2 192.168.1.11/24.
5. Faça ping do PC1 para o PC2.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ping 192.168.1.11`. Resposta do PC2.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/check-1.png)

2. No SW1: `show interfaces status`. F0/24 connected, full, 100. F0/2 até F0/23 disabled.

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/check-2.png)

3. No SW1: `show interfaces f0/24`. Full-duplex, 100Mb/s, e nenhum contador de erro subindo.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/check-3.png)

## Pegadinhas comuns da prova

- Em switches reais, uma ponta em half e a outra em full deixa o enlace ativo: o preço são colisões tardias e tráfego lento. O Packet Tracer, em vez disso, derruba o enlace.
- Uma porta desligada aparece como administratively down. A correção é `no shutdown`, não um cabo novo.

<details>
<summary>Dicas</summary>

- `interface range f0/2 - 23` configura todas as portas sem uso de uma vez.
- Use a mesma velocidade e o mesmo duplex nas duas pontas do enlace, ou deixe as duas em auto.
- No Packet Tracer a luz do enlace fica verde quando as duas pontas estão ativas e o cabo está certo.

</details>

<details>
<summary>Configurações completas da solução</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/24
 description link to the other switch
 speed 100
 duplex full
!
interface FastEthernet0/2
 shutdown
interface FastEthernet0/3
 shutdown
interface FastEthernet0/4
 shutdown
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
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/24
 description link to the other switch
 speed 100
 duplex full
!
interface FastEthernet0/2
 shutdown
interface FastEthernet0/3
 shutdown
interface FastEthernet0/4
 shutdown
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
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O enlace entre o SW1 e o SW2 está caído, e o `show interfaces f0/24` no SW1 mostra half-duplex. **Correção:** No SW1 F0/24, `duplex full`.

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/fault-1.png)

2. **Sintoma:** O PC1 não pinga o PC2, e o `show interfaces f0/1` no SW2 mostra administratively down. **Correção:** No SW2 F0/1, `no shutdown`.

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/02-cables-interfaces-speed-duplex/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../01-primeira-rede-cabeamento-cli-basica-ping/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../04-enderecamento-ipv4-enderecos-privados/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20cables%2C%20interfaces%2C%20speed%20and%20duplex.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20F0%2F24%20to%20SW2%20F0%2F24%20with%20a%20copper%20cross-over%20cable.%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW2%20F0%2F1%20with%20straight-through%20cables%2C%20addresses%20192.168.1.10%20and%20192.168.1.11%20in%20192.168.1.0%2F24.%20On%20both%20switches%20F0%2F24%20has%20speed%20100%2C%20duplex%20full%20and%20the%20description%20link%20to%20the%20other%20switch%2C%20and%20the%20unused%20ports%20F0%2F2%20to%20F0%2F23%20are%20shut%20down.%20PC1%20must%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=02-cables-interfaces-speed-duplex-bottom).
