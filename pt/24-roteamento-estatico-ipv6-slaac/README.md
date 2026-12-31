# 24. Roteamento estático IPv6 e SLAAC: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/24-ipv6-static-routing-slaac/) · [Español](../../es/24-enrutamiento-estatico-ipv6-slaac/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, SW1, SW2, PC1, PC2, PC3, PC4](../../3-ip-routing/24-ipv6-static-routing-slaac/images/topology.png)

Dois roteadores 1941 roteiam IPv6 entre duas LANs com rotas estáticas, e cada PC pega o seu endereço e o gateway por SLAAC.

**Seção:** 3. Roteamento IP · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 1.4 (Endereçamento e prefixos IPv6), 3.2 (Rotas estáticas IPv4 e IPv6).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.8 (Endereçamento e prefixo IPv6), 3.3 (Rotas estáticas IPv4 e IPv6).

## O que você aprende

- Ligar o roteamento IPv6 e endereçar as interfaces do roteador com endereços globais e link-local
- Deixar os hosts montarem o próprio endereço com SLAAC
- Escrever rotas estáticas IPv6 e ler `show ipv6 route`

## Download

| Arquivo | O que é |
|---|---|
| [`ipv6-static-routing-slaac-start.pkt`](../../3-ip-routing/24-ipv6-static-routing-slaac/ipv6-static-routing-slaac-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ipv6-static-routing-slaac-solution.pkt`](../../3-ip-routing/24-ipv6-static-routing-slaac/ipv6-static-routing-slaac-solution.pkt) | O laboratório pronto |
| [`ipv6-static-routing-slaac-broken.pkt`](../../3-ip-routing/24-ipv6-static-routing-slaac/ipv6-static-routing-slaac-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv6%20static%20routing%20and%20SLAAC.%20Two%201941%20routers%20R1%20and%20R2%20with%20ipv6%20unicast-routing%2C%20joined%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%202001%3Adb8%3A12%3A%3A%2F64%20%28R1%202001%3Adb8%3A12%3A%3A1%2C%20R2%202001%3Adb8%3A12%3A%3A2%29.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20with%20R1%20at%202001%3Adb8%3A1%3A%3A1.%20R2%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A2%3A%3A%2F64%20with%20R2%20at%202001%3Adb8%3A2%3A%3A1.%20Link-local%20fe80%3A%3A1%20on%20both%20R1%20interfaces%20and%20fe80%3A%3A2%20on%20both%20R2%20interfaces.%20Every%20PC%20takes%20its%20IPv6%20address%20and%20gateway%20by%20SLAAC.%20R1%20has%20the%20static%20route%202001%3Adb8%3A2%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A2%20and%20R2%20the%20static%20route%202001%3Adb8%3A1%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A1.%20Every%20PC%20must%20ping%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=24-ipv6-static-routing-slaac-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| R2 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No R1 e no R2, `ipv6 unicast-routing`.
2. Enderece o enlace: R1 G0/0 2001:db8:12::1/64 e R2 G0/0 2001:db8:12::2/64.
3. Enderece as LANs na G0/1: R1 2001:db8:1::1/64, R2 2001:db8:2::1/64. Coloque o link-local fe80::1 nas duas interfaces do R1 e fe80::2 nas duas do R2.
4. No R1, `ipv6 route 2001:db8:2::/64 2001:db8:12::2`. No R2, `ipv6 route 2001:db8:1::/64 2001:db8:12::1`.
5. Em cada PC, Desktop > IP Configuration > IPv6 Configuration: Automatic. Depois faça ping de uma LAN para a outra.

## Confira seu trabalho

1. No PC3, Desktop > Command Prompt: `ipconfig`. Um endereço IPv6 em 2001:db8:2::/64 e o gateway FE80::2.

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/24-ipv6-static-routing-slaac/images/check-1.png)

2. No R1: `show ipv6 route`. S 2001:DB8:2::/64 [1/0] via 2001:DB8:12::2. O 1941 do Packet Tracer não aceita `show ipv6 route static`, então leia a tabela inteira.

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/24-ipv6-static-routing-slaac/images/check-2.png)

3. No PC1: `ping` para o endereço do PC3 que o `ipconfig` dele mostra. Respostas do PC3.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/24-ipv6-static-routing-slaac/images/check-3.png)

## Pegadinhas comuns da prova

- O próximo salto de uma rota estática IPv6 precisa ser o endereço de um vizinho num enlace conectado.
- Cada roteador do caminho precisa de `ipv6 unicast-routing`, não só o primeiro.

<details>
<summary>Dicas</summary>

- Sem `ipv6 unicast-routing` um roteador não envia Router Advertisements, então os hosts com SLAAC não recebem prefixo nem gateway.
- O gateway de um host com SLAAC é o endereço link-local do roteador, não o global.
- Se um PC não mostra endereço, mude para Static e de volta para Automatic.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c1900 technology-package securityk9
!
hostname R1
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:12::1/64
 no shutdown
interface GigabitEthernet0/1
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:1::1/64
 no shutdown
ipv6 route 2001:db8:2::/64 2001:db8:12::2
```

**R2**

```
license boot module c1900 technology-package securityk9
!
hostname R2
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:12::2/64
 no shutdown
interface GigabitEthernet0/1
 ipv6 address fe80::2 link-local
 ipv6 address 2001:db8:2::1/64
 no shutdown
ipv6 route 2001:db8:1::/64 2001:db8:12::1
```

**SW1**

```
hostname SW1
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 no shutdown
interface FastEthernet0/1
 spanning-tree portfast
!
interface FastEthernet0/2
 spanning-tree portfast
!
interface GigabitEthernet0/1
 spanning-tree portfast
!
```

**SW2**

```
hostname SW2
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
interface GigabitEthernet0/1
 no shutdown
interface FastEthernet0/1
 spanning-tree portfast
!
interface FastEthernet0/2
 spanning-tree portfast
!
interface GigabitEthernet0/1
 spanning-tree portfast
!
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC3 e o PC4 não recebem endereço 2001:db8:2:: nem gateway, e o PC1 e o PC2 recebem. **Correção:** No R2, `ipv6 unicast-routing`. Depois coloque o PC3 e o PC4 de volta em Automatic.

   ![Sintoma 1](../../3-ip-routing/24-ipv6-static-routing-slaac/images/fault-1.png)

   ![Sintoma 1](../../3-ip-routing/24-ipv6-static-routing-slaac/images/fault-1b.png)

   ![Sintoma 1](../../3-ip-routing/24-ipv6-static-routing-slaac/images/fault-1c.png)

2. **Sintoma:** O R1 pinga 2001:db8:12::2 mas não 2001:db8:2::1. `show ipv6 route` no R1 mostra o próximo salto 2001:DB8:12::3. **Correção:** No R1, `no ipv6 route 2001:db8:2::/64 2001:db8:12::3` e `ipv6 route 2001:db8:2::/64 2001:db8:12::2`.

   ![Sintoma 2](../../3-ip-routing/24-ipv6-static-routing-slaac/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../23-rota-estatica-flutuante-enlace-de-backup/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../25-ospf-area-unica-ponto-a-ponto/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv6%20static%20routing%20and%20SLAAC.%20Two%201941%20routers%20R1%20and%20R2%20with%20ipv6%20unicast-routing%2C%20joined%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%202001%3Adb8%3A12%3A%3A%2F64%20%28R1%202001%3Adb8%3A12%3A%3A1%2C%20R2%202001%3Adb8%3A12%3A%3A2%29.%20R1%20G0%2F1%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20and%20PC2%20on%20SW1%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A1%3A%3A%2F64%20with%20R1%20at%202001%3Adb8%3A1%3A%3A1.%20R2%20G0%2F1%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC3%20and%20PC4%20on%20SW2%20F0%2F1%20and%20F0%2F2%2C%20LAN%202001%3Adb8%3A2%3A%3A%2F64%20with%20R2%20at%202001%3Adb8%3A2%3A%3A1.%20Link-local%20fe80%3A%3A1%20on%20both%20R1%20interfaces%20and%20fe80%3A%3A2%20on%20both%20R2%20interfaces.%20Every%20PC%20takes%20its%20IPv6%20address%20and%20gateway%20by%20SLAAC.%20R1%20has%20the%20static%20route%202001%3Adb8%3A2%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A2%20and%20R2%20the%20static%20route%202001%3Adb8%3A1%3A%3A%2F64%20via%202001%3Adb8%3A12%3A%3A1.%20Every%20PC%20must%20ping%20every%20other%20PC%20over%20IPv6.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=24-ipv6-static-routing-slaac-bottom).
