# 4. Endereçamento IPv4, faixas privadas e a configuração IP de um cliente: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/) · [Español](../../es/04-direccionamiento-ipv4-direcciones-privadas/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SW2, PC-A1, PC-A2, PC-B1, Laptop-B2](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/topology.png)

Um roteador liga duas redes privadas, 10.1.1.0/24 e 172.16.1.0/24: configure o endereço de cada host e confira as configurações dele como faria em um cliente de verdade.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐ · **Tempo:** uns 25 minutos

**CCNA 200-301 v2.0:** 1.3 (Endereçamento IPv4 e sub-redes), 1.6 (Conectividade de clientes com e sem fio).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.6 (Endereçamento IPv4 e sub-redes), 1.7 (Endereços IPv4 privados), 1.10 (Configuração IP do cliente).

## O que você aprende

- As três faixas IPv4 privadas e onde 10.x e 172.16.x se encaixam
- Os endereços de rede, de host e de broadcast de uma /24
- Conferir o endereço, a máscara, o gateway e o DNS de um host com `ipconfig /all`

## Download

| Arquivo | O que é |
|---|---|
| [`ipv4-addressing-private-ranges-client-ip-start.pkt`](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/ipv4-addressing-private-ranges-client-ip-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ipv4-addressing-private-ranges-client-ip-solution.pkt`](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/ipv4-addressing-private-ranges-client-ip-solution.pkt) | O laboratório pronto |
| [`ipv4-addressing-private-ranges-client-ip-broken.pkt`](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/ipv4-addressing-private-ranges-client-ip-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20IPv4%20addressing%2C%20private%20ranges%20and%20client%20IP%20settings.%20One%202911%20router%20R1.%20R1%20G0%2F0%20to%20switch%20SW1%20G0%2F1%20with%20the%20LAN%2010.1.1.0%2F24%2C%20R1%20at%2010.1.1.1%2C%20PC-A1%20on%20SW1%20F0%2F1%20at%2010.1.1.10%20and%20PC-A2%20on%20SW1%20F0%2F2%20at%2010.1.1.11.%20R1%20G0%2F1%20to%20switch%20SW2%20G0%2F1%20with%20the%20LAN%20172.16.1.0%2F24%2C%20R1%20at%20172.16.1.1%2C%20PC-B1%20on%20SW2%20F0%2F1%20at%20172.16.1.10%20and%20Laptop-B2%20on%20SW2%20F0%2F2%20at%20172.16.1.11.%20SW1%20and%20SW2%20are%202960%20switches.%20Every%20host%20uses%20its%20LAN%27s%20.1%20as%20the%20default%20gateway%20and%2010.1.1.1%20as%20the%20DNS%20server.%20Every%20host%20must%20ping%20every%20other%20host.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=04-ipv4-addressing-private-ranges-client-ip-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| Laptop-B2 | Laptop-PT | Laptop |

## Tarefas

Abra o arquivo inicial e:

1. No R1, coloque 10.1.1.1/24 na G0/0 e 172.16.1.1/24 na G0/1 e ative as duas.
2. Dê ao PC-A1 e ao PC-A2 10.1.1.10 e .11, ao PC-B1 e ao Laptop-B2 172.16.1.10 e .11, cada um com o .1 da sua LAN como gateway e 10.1.1.1 como DNS.
3. Em cada host, rode `ipconfig /all` e anote o endereço, a máscara e o gateway.
4. Faça ping através do roteador de cada LAN para a outra.

## Confira seu trabalho

1. No PC-A1, Desktop > Command Prompt: `ping 172.16.1.10` e `ping 172.16.1.11`. Resposta dos dois hosts da outra LAN.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/check-1.png)

2. No PC-B1: `ipconfig /all`. Endereço IPv4 172.16.1.10, máscara 255.255.255.0, gateway 172.16.1.1, DNS 10.1.1.1.

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/check-2.png)

3. No R1: `show ip interface brief`. G0/0 10.1.1.1 e G0/1 172.16.1.1, as duas up/up.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/check-3.png)

## Pegadinhas comuns da prova

- 172.32.0.1 não é privado: a faixa 172 termina em 172.31.255.255.
- Em uma /24 o primeiro endereço é o de rede e o último é o de broadcast. Nenhum dos dois vai em um host.

<details>
<summary>Dicas</summary>

- As faixas privadas são 10.0.0.0/8, 172.16.0.0/12 e 192.168.0.0/16.
- Um host com o endereço certo e o gateway errado ainda pinga a própria LAN.
- O `ipconfig /all` em um PC do Packet Tracer mostra os mesmos campos que no Windows.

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
 description LAN A 10.1.1.0/24
 ip address 10.1.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 description LAN B 172.16.1.0/24
 ip address 172.16.1.1 255.255.255.0
 no shutdown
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
interface FastEthernet0/2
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
interface FastEthernet0/2
 switchport mode access
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC-A2 não pinga nada, nem o PC-A1. **Correção:** Dê ao PC-A2 10.1.1.11 (estava 10.1.2.11, fora da sua LAN).

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/fault-1.png)

2. **Sintoma:** O PC-B1 pinga o Laptop-B2, mas nada em 10.1.1.0/24. **Correção:** Coloque o gateway do PC-B1 em 172.16.1.1 (estava 172.16.1.254).

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/04-ipv4-addressing-private-ranges-client-ip/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../02-cabos-interfaces-velocidade-duplex/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../05-sub-redes-vlsm-tres-lans/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20IPv4%20addressing%2C%20private%20ranges%20and%20client%20IP%20settings.%20One%202911%20router%20R1.%20R1%20G0%2F0%20to%20switch%20SW1%20G0%2F1%20with%20the%20LAN%2010.1.1.0%2F24%2C%20R1%20at%2010.1.1.1%2C%20PC-A1%20on%20SW1%20F0%2F1%20at%2010.1.1.10%20and%20PC-A2%20on%20SW1%20F0%2F2%20at%2010.1.1.11.%20R1%20G0%2F1%20to%20switch%20SW2%20G0%2F1%20with%20the%20LAN%20172.16.1.0%2F24%2C%20R1%20at%20172.16.1.1%2C%20PC-B1%20on%20SW2%20F0%2F1%20at%20172.16.1.10%20and%20Laptop-B2%20on%20SW2%20F0%2F2%20at%20172.16.1.11.%20SW1%20and%20SW2%20are%202960%20switches.%20Every%20host%20uses%20its%20LAN%27s%20.1%20as%20the%20default%20gateway%20and%2010.1.1.1%20as%20the%20DNS%20server.%20Every%20host%20must%20ping%20every%20other%20host.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=04-ipv4-addressing-private-ranges-client-ip-bottom).
