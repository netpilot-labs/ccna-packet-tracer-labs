# 3. Como um switch aprende: a tabela de endereços MAC, a inundação e o aging: laboratório do Cisco Packet Tracer (.pkt)

[English](../../foundations/03-switching-mac-address-table/) · [Español](../../es/03-switch-tabla-de-direcciones-mac/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, SW2, PC1, PC2, PC3, PC4](../../foundations/03-switching-mac-address-table/images/topology.png)

Quatro PCs em dois switches: veja a tabela de endereços MAC se encher conforme os quadros chegam, o switch inundar quando não conhece um endereço e as entradas expirarem.

**Seção:** Fundamentos · **Nível:** ⭐ · **Tempo:** uns 20 minutos

**CCNA 200-301 v2.0:** Não aparece nos tópicos da v2.0: continua sendo a base.

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.13 (Conceitos de switching).

## O que você aprende

- Como um switch aprende um MAC de origem na porta por onde o quadro entrou
- Quando um switch inunda um quadro e quando encaminha por uma só porta
- Ler, limpar e ajustar o tempo da tabela de endereços MAC

## Download

| Arquivo | O que é |
|---|---|
| [`switching-mac-address-table-start.pkt`](../../foundations/03-switching-mac-address-table/switching-mac-address-table-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`switching-mac-address-table-solution.pkt`](../../foundations/03-switching-mac-address-table/switching-mac-address-table-solution.pkt) | O laboratório pronto |
| [`switching-mac-address-table-broken.pkt`](../../foundations/03-switching-mac-address-table/switching-mac-address-table-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20how%20a%20switch%20learns%20MAC%20addresses.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20addresses%20192.168.1.11%20to%20192.168.1.14%20in%20192.168.1.0%2F24.%20Both%20switches%20have%20mac%20address-table%20aging-time%20600.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=03-switching-mac-address-table-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Dê do PC1 ao PC4 os endereços 192.168.1.11 a 192.168.1.14 com a máscara 255.255.255.0.
2. Nos dois switches, configure `mac address-table aging-time 600`.
3. Rode `show mac address-table` no SW1 antes de qualquer tráfego, depois faça ping do PC1 para o PC4 e rode de novo.
4. Limpe a tabela com `clear mac address-table dynamic` e veja ela se encher de novo no modo simulação.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ping 192.168.1.14`. Resposta do PC4.

   ![No Packet Tracer: Confira seu trabalho 1](../../foundations/03-switching-mac-address-table/images/check-1.png)

2. No SW1, logo depois do ping: `show mac address-table`. O MAC do PC1 na F0/1 e o MAC do PC4 na G0/1, todos DYNAMIC.

   ![No Packet Tracer: Confira seu trabalho 2](../../foundations/03-switching-mac-address-table/images/check-2.png)

## Pegadinhas comuns da prova

- O switch aprende pelo endereço de origem e encaminha pelo endereço de destino.
- Um unicast desconhecido é inundado por todas as portas da VLAN, menos a porta por onde entrou.

<details>
<summary>Dicas</summary>

- A tabela fica vazia até um PC enviar um quadro. Faça o ping primeiro e depois olhe.
- Todo MAC aprendido pelo SW2 aparece na porta G0/1 do SW1.
- No modo simulação, filtre por ARP e ICMP para ver o primeiro quadro ser inundado.
- O Packet Tracer pode esvaziar a tabela em menos de um minuto, mesmo com 600 segundos configurados, e não tem `show mac address-table aging-time`. Veja o valor no `show running-config`.

</details>

<details>
<summary>Configurações completas da solução</summary>

**SW1**

```
hostname SW1
mac address-table aging-time 600
```

**SW2**

```
hostname SW2
mac address-table aging-time 600
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC1 e o PC2 não chegam ao PC3 nem ao PC4, e o SW1 não aprende nenhum MAC na G0/1. **Correção:** No SW2 G0/1, `no shutdown`.

   ![Sintoma 1](../../foundations/03-switching-mac-address-table/images/fault-1.png)

2. **Sintoma:** O PC3 não pinga nem o PC4, que está no mesmo switch. **Correção:** Dê ao PC3 192.168.1.13 com a máscara 255.255.255.0 (estava 192.168.1.130/25, outra sub-rede).

   ![Sintoma 2](../../foundations/03-switching-mac-address-table/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../50-redes-baseadas-em-controladora-network-controller/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../06-tcp-udp-modo-simulacao-web-dns/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20how%20a%20switch%20learns%20MAC%20addresses.%20Two%202960%20switches%20SW1%20and%20SW2%20joined%20SW1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20addresses%20192.168.1.11%20to%20192.168.1.14%20in%20192.168.1.0%2F24.%20Both%20switches%20have%20mac%20address-table%20aging-time%20600.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=03-switching-mac-address-table-bottom).
