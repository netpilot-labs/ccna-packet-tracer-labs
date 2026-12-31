# 41. ACL padrão: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/41-standard-acl/) · [Español](../../es/41-acl-estandar/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, SW1, SW2, SW3, SRV1, PC1, PC2, PC3](../../4-network-services-and-security/41-standard-acl/images/topology.png)

Uma ACL padrão nomeada no R2 decide quais hosts chegam à LAN do servidor: o PC1 entra, o PC2 e a segunda LAN não.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 4.6 (Listas de controle de acesso IPv4).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 5.6 (Listas de controle de acesso).

## O que você aprende

- Escrever uma ACL padrão nomeada, com uma linha de host e uma wildcard
- Colocá-la perto do destino e na direção certa
- Ler os contadores do `show access-lists`

## Download

| Arquivo | O que é |
|---|---|
| [`standard-acl-start.pkt`](../../4-network-services-and-security/41-standard-acl/standard-acl-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`standard-acl-solution.pkt`](../../4-network-services-and-security/41-standard-acl/standard-acl-solution.pkt) | O laboratório pronto |
| [`standard-acl-broken.pkt`](../../4-network-services-and-security/41-standard-acl/standard-acl-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20standard%20access%20lists.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20one%20server%20SRV1.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%2C%20R1%20G0%2F2%20to%20R2%20G0%2F0%2C%20and%20R2%20G0%2F1%20to%20SW3%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%20and%20SRV1%20on%20SW3%20F0%2F1.%20LAN%201%20is%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%2C%20PC1%20at%20.11%20and%20PC2%20at%20.12.%20LAN%202%20is%20192.168.2.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC3%20at%20.11.%20The%20server%20LAN%20is%20192.168.3.0%2F24%20with%20R2%20G0%2F1%20at%20.1%20and%20SRV1%20at%20.10.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20The%20link%20R1%20to%20R2%20is%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29.%20R1%20has%20a%20static%20route%20to%20192.168.3.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20On%20R2%20a%20named%20standard%20access%20list%20TO-SERVERS%20has%20two%20lines%2C%20deny%20host%20192.168.1.12%20and%20then%20permit%20192.168.1.0%200.0.0.255%2C%20and%20is%20applied%20outbound%20on%20R2%20G0%2F1.%20So%20PC1%20reaches%20SRV1%2C%20PC2%20and%20PC3%20do%20not%2C%20and%20the%20three%20PCs%20reach%20each%20other.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=41-standard-acl-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-16: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece as LANs: LAN 1 192.168.1.0/24 (R1 G0/0 .1, PC1 .11, PC2 .12), LAN 2 192.168.2.0/24 (R1 G0/1 .1, PC3 .11), LAN do servidor 192.168.3.0/24 (R2 G0/1 .1, SRV1 .10). O gateway de cada host é o endereço LAN do seu roteador.
2. Enderece o link 10.0.12.0/30: R1 G0/2 .1, R2 G0/0 .2.
3. No R1, `ip route 192.168.3.0 255.255.255.0 10.0.12.2`. No R2, `ip route 192.168.1.0 255.255.255.0 10.0.12.1` e `ip route 192.168.2.0 255.255.255.0 10.0.12.1`. Confira que cada PC pinga o SRV1 antes de filtrar.
4. No R2, `ip access-list standard TO-SERVERS`, depois `deny host 192.168.1.12` e `permit 192.168.1.0 0.0.0.255`.
5. No R2 G0/1, `ip access-group TO-SERVERS out`.

## Confira seu trabalho

1. No PC1 e depois no PC2, Desktop > Command Prompt: `ping 192.168.3.10`. O PC1 recebe respostas. O PC2 recebe Destination host unreachable de 10.0.12.2.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/41-standard-acl/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/41-standard-acl/images/check-1b.png)

2. No PC3: `ping 192.168.3.10`, depois `ping 192.168.1.11`. O ping para o SRV1 falha: nenhuma linha permite a LAN 2. O PC1 responde, porque esse tráfego nunca passa pelo R2.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/41-standard-acl/images/check-2.png)

3. No R2: `show access-lists`. TO-SERVERS com `deny host 192.168.1.12` primeiro e depois o permit de 192.168.1.0, cada linha com as suas ocorrências.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/41-standard-acl/images/check-3.png)

## Pegadinhas comuns da prova

- Toda ACL termina com um `deny any` oculto. Por isso o PC3 é bloqueado sem uma linha própria.
- Uma ACL padrão fica perto do destino. Perto da origem ela cortaria o host de tudo.

<details>
<summary>Dicas</summary>

- Uma ACL padrão só olha o endereço de origem.
- As linhas são lidas de cima para baixo e a primeira que combina decide.
- Outbound na G0/1 são os pacotes que o R2 envia para o SRV1.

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
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
ip route 192.168.3.0 255.255.255.0 10.0.12.2
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
ip access-list standard TO-SERVERS
 deny host 192.168.1.12
 permit 192.168.1.0 0.0.0.255
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.3.1 255.255.255.0
 ip access-group TO-SERVERS out
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.2.0 255.255.255.0 10.0.12.1
```

**SW1**

```
hostname SW1
```

**SW2**

```
hostname SW2
```

**SW3**

```
hostname SW3
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** Nenhum PC pinga o SRV1. `show ip interface g0/1` no R2 mostra TO-SERVERS como lista de entrada (inbound). **Correção:** No R2 G0/1, `no ip access-group TO-SERVERS in` e `ip access-group TO-SERVERS out`.

   ![Sintoma 1](../../4-network-services-and-security/41-standard-acl/images/fault-1.png)

   ![Sintoma 1](../../4-network-services-and-security/41-standard-acl/images/fault-1b.png)

2. **Sintoma:** Depois dessa correção o PC2 ainda pinga o SRV1. `show access-lists` no R2 nega o host 192.168.1.21. **Correção:** No R2, em `ip access-list standard TO-SERVERS`, `no 10` e `10 deny host 192.168.1.12`.

   ![Sintoma 2](../../4-network-services-and-security/41-standard-acl/images/fault-2.png)

   ![Sintoma 2](../../4-network-services-and-security/41-standard-acl/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../55-registros-dns-a-aaaa-cname/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../42-acl-estendida/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20standard%20access%20lists.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20one%20server%20SRV1.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%2C%20R1%20G0%2F2%20to%20R2%20G0%2F0%2C%20and%20R2%20G0%2F1%20to%20SW3%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20PC3%20on%20SW2%20F0%2F1%20and%20SRV1%20on%20SW3%20F0%2F1.%20LAN%201%20is%20192.168.1.0%2F24%20with%20R1%20G0%2F0%20at%20.1%2C%20PC1%20at%20.11%20and%20PC2%20at%20.12.%20LAN%202%20is%20192.168.2.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC3%20at%20.11.%20The%20server%20LAN%20is%20192.168.3.0%2F24%20with%20R2%20G0%2F1%20at%20.1%20and%20SRV1%20at%20.10.%20Each%20host%20uses%20its%20router%27s%20LAN%20address%20as%20the%20gateway.%20The%20link%20R1%20to%20R2%20is%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29.%20R1%20has%20a%20static%20route%20to%20192.168.3.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20On%20R2%20a%20named%20standard%20access%20list%20TO-SERVERS%20has%20two%20lines%2C%20deny%20host%20192.168.1.12%20and%20then%20permit%20192.168.1.0%200.0.0.255%2C%20and%20is%20applied%20outbound%20on%20R2%20G0%2F1.%20So%20PC1%20reaches%20SRV1%2C%20PC2%20and%20PC3%20do%20not%2C%20and%20the%20three%20PCs%20reach%20each%20other.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=41-standard-acl-bottom).
