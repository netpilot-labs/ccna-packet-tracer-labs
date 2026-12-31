# 30. NAT de origem interna: estático e com um pool: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/30-static-nat-and-nat-pool/) · [Español](../../es/30-nat-estatico-y-pool-nat/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, ISP, SW1, SRV-WEB, SRV1, PC1, PC2, PC3](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/topology.png)

O R1 dá a um servidor interno um endereço público fixo e empresta aos PCs endereços públicos de um pool pequeno: um servidor externo alcança o primeiro e responde aos demais.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 4.3 (NAT e PAT).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.1 (NAT).

## O que você aprende

- Publicar um servidor interno com NAT estático
- Traduzir um grupo de hosts com uma lista de acesso e um pool NAT
- Ler `show ip nat translations` e `show ip nat statistics`

## Download

| Arquivo | O que é |
|---|---|
| [`static-nat-and-nat-pool-start.pkt`](../../4-network-services-and-security/30-static-nat-and-nat-pool/static-nat-and-nat-pool-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`static-nat-and-nat-pool-solution.pkt`](../../4-network-services-and-security/30-static-nat-and-nat-pool/static-nat-and-nat-pool-solution.pkt) | O laboratório pronto |
| [`static-nat-and-nat-pool-broken.pkt`](../../4-network-services-and-security/30-static-nat-and-nat-pool/static-nat-and-nat-pool-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20static%20NAT%20and%20dynamic%20NAT%20with%20a%20pool.%20Two%202911%20routers%20R1%20and%20ISP%2C%20one%202960%20switch%20SW1%2C%20an%20inside%20server%20SRV1%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20an%20outside%20server%20SRV-WEB.%20SW1%20G0%2F1%20to%20R1%20G0%2F0.%20SRV1%20on%20SW1%20F0%2F1%2C%20PC1%20on%20F0%2F2%2C%20PC2%20on%20F0%2F3%20and%20PC3%20on%20F0%2F4.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20Inside%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20SRV1%20192.168.1.10%2C%20PC1%20192.168.1.11%2C%20PC2%20192.168.1.12%20and%20PC3%20192.168.1.13%2C%20each%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2.%20ISP%20has%20a%20static%20route%20for%20the%20public%20block%20203.0.113.16%2F28%20to%20203.0.113.1%20and%20no%20route%20to%20192.168.1.0%2F24.%20On%20R1%3A%20static%20NAT%20maps%20192.168.1.10%20to%20203.0.113.17%2C%20and%20a%20pool%20named%20PUBLIC%20from%20203.0.113.18%20to%20203.0.113.20%20with%20the%20netmask%20255.255.255.240%20translates%20the%20hosts%20in%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%2C%20with%20no%20overload.%20R1%20G0%2F0%20is%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=30-static-nat-and-nat-pool-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| ISP | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV-WEB | Server-PT | Server |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN 192.168.1.0/24: R1 G0/0 .1, SRV1 .10, PC1 .11, PC2 .12 e PC3 .13, cada host com o gateway 192.168.1.1.
2. Enderece o lado externo: R1 G0/1 203.0.113.1/30, ISP G0/0 203.0.113.2/30, ISP G0/1 198.51.100.1/24, e SRV-WEB 198.51.100.10 com o gateway 198.51.100.1.
3. No R1, `ip route 0.0.0.0 0.0.0.0 203.0.113.2`. No ISP, `ip route 203.0.113.16 255.255.255.240 203.0.113.1`, o bloco público para o qual o R1 traduz. O ISP não recebe rota para 192.168.1.0/24.
4. No R1, coloque `ip nat inside` na G0/0 e `ip nat outside` na G0/1, e depois `ip nat inside source static 192.168.1.10 203.0.113.17`.
5. No R1, `access-list 1 permit 192.168.1.0 0.0.0.255`, `ip nat pool PUBLIC 203.0.113.18 203.0.113.20 netmask 255.255.255.240` e `ip nat inside source list 1 pool PUBLIC`.

## Confira seu trabalho

1. No SRV-WEB, Desktop > Command Prompt: `ping 203.0.113.17`. Respostas de 203.0.113.17, que é o SRV1 atrás da tradução estática. O primeiro ping pode se perder.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/check-1.png)

2. No PC1 e no PC2: `ping 198.51.100.10`. Logo depois, no R1: `show ip nat translations`. 192.168.1.10 corresponde a 203.0.113.17, e o PC1 e o PC2 têm cada um o seu endereço entre 203.0.113.18 e 203.0.113.20.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/check-2.png)

3. No R1: `show ip nat statistics`. GigabitEthernet0/1 como interface externa, GigabitEthernet0/0 como interface interna e um contador Hits acima de zero.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/check-3.png)

## Pegadinhas comuns da prova

- Um pool sem `overload` dá um endereço público a cada host interno. Com três endereços, um quarto PC fica sem nenhum.
- Inside local é o endereço privado do host. Inside global é o endereço público visto de fora.

<details>
<summary>Dicas</summary>

- O NAT estático não precisa de lista de acesso. O pool precisa.
- Os endereços do pool não estão em nenhuma interface, então o ISP precisa de uma rota para o bloco deles.
- As entradas do pool expiram: olhe a tabela logo depois de um ping.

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
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
 no shutdown
!
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 no shutdown
!
ip nat pool PUBLIC 203.0.113.18 203.0.113.20 netmask 255.255.255.240
ip nat inside source static 192.168.1.10 203.0.113.17
ip nat inside source list 1 pool PUBLIC
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
!
access-list 1 permit 192.168.1.0 0.0.0.255
!
end
```

**ISP**

```
license boot module c2900 technology-package securityk9
!
hostname ISP
!
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
!
ip route 203.0.113.16 255.255.255.240 203.0.113.1
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
interface FastEthernet0/2
 switchport mode access
interface FastEthernet0/3
 switchport mode access
interface FastEthernet0/4
 switchport mode access
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O SRV-WEB não pinga 203.0.113.17. No R1, `show ip nat translations` associa 203.0.113.17 a 192.168.1.100. **Correção:** No R1, `no ip nat inside source static 192.168.1.100 203.0.113.17` e `ip nat inside source static 192.168.1.10 203.0.113.17`.

   ![Sintoma 1](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/fault-1.png)

   ![Sintoma 1](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/fault-1b.png)

2. **Sintoma:** O PC1, o PC2 e o PC3 não pingam 198.51.100.10, e o R1 pinga. `show access-lists` no R1 permite 192.168.10.0. **Correção:** No R1, `no access-list 1` e `access-list 1 permit 192.168.1.0 0.0.0.255`.

   ![Sintoma 2](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/fault-2.png)

   ![Sintoma 2](../../4-network-services-and-security/30-static-nat-and-nat-pool/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../54-backup-de-configuracao-com-scp/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../31-pat-overload-rotas-estaticas/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20static%20NAT%20and%20dynamic%20NAT%20with%20a%20pool.%20Two%202911%20routers%20R1%20and%20ISP%2C%20one%202960%20switch%20SW1%2C%20an%20inside%20server%20SRV1%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20an%20outside%20server%20SRV-WEB.%20SW1%20G0%2F1%20to%20R1%20G0%2F0.%20SRV1%20on%20SW1%20F0%2F1%2C%20PC1%20on%20F0%2F2%2C%20PC2%20on%20F0%2F3%20and%20PC3%20on%20F0%2F4.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20Inside%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20SRV1%20192.168.1.10%2C%20PC1%20192.168.1.11%2C%20PC2%20192.168.1.12%20and%20PC3%20192.168.1.13%2C%20each%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2.%20ISP%20has%20a%20static%20route%20for%20the%20public%20block%20203.0.113.16%2F28%20to%20203.0.113.1%20and%20no%20route%20to%20192.168.1.0%2F24.%20On%20R1%3A%20static%20NAT%20maps%20192.168.1.10%20to%20203.0.113.17%2C%20and%20a%20pool%20named%20PUBLIC%20from%20203.0.113.18%20to%20203.0.113.20%20with%20the%20netmask%20255.255.255.240%20translates%20the%20hosts%20in%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%2C%20with%20no%20overload.%20R1%20G0%2F0%20is%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=30-static-nat-and-nat-pool-bottom).
