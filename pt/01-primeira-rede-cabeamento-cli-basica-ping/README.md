# 1. Sua primeira rede: cabeamento, CLI básica e ping: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/) · [Español](../../es/01-primera-red-cableado-cli-basica-ping/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, PC1, PC2](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/topology.png)

Um roteador, um switch e dois PCs: a primeira rede que todo estudante de CCNA monta, configurada pela CLI.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐ · **Tempo:** uns 20 minutos

**CCNA 200-301 v2.0:** 1.3 (Endereçamento IPv4 e sub-redes), 2.4 (Conectividade de camada 2 e 3 com show, ping e traceroute).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.1 (Componentes de rede), 1.6 (Endereçamento IPv4 e sub-redes).

## O que você aprende

- Navegar entre os modos usuário, privilegiado e de configuração no IOS
- Configurar um hostname, um banner e o endereço de uma interface
- Dar ao switch um endereço de gerência e testar a LAN com ping

## Download

| Arquivo | O que é |
|---|---|
| [`first-network-cli-basics-start.pkt`](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/first-network-cli-basics-start.pkt) | Dispositivos posicionados e cabeados, sem configuração: faça as tarefas aqui |
| [`first-network-cli-basics-solution.pkt`](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/first-network-cli-basics-solution.pkt) | O laboratório pronto |
| [`first-network-cli-basics-broken.pkt`](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/first-network-cli-basics-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20first%20network%20with%20CLI%20basics.%20One%202911%20router%20R1%20and%20one%202960%20switch%20SW1%2C%20with%20R1%20G0%2F0%20cabled%20to%20SW1%20G0%2F1.%20Two%20PCs%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20The%20LAN%20is%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%20with%20the%20description%20LAN%2C%20PC1%20is%20192.168.1.10%20and%20PC2%20is%20192.168.1.11%2C%20both%20with%20the%20default%20gateway%20192.168.1.1.%20SW1%20has%20the%20management%20address%20192.168.1.2%20on%20VLAN%201%20and%20the%20default%20gateway%20192.168.1.1.%20Both%20devices%20have%20a%20hostname%2C%20a%20banner%20motd%20that%20says%20Authorized%20access%20only%2C%20and%20no%20ip%20domain-lookup.%20Every%20device%20must%20ping%20every%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=01-first-network-cli-basics-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No R1 e no SW1, configure o hostname, `no ip domain-lookup` e um `banner motd` com o texto Authorized access only.
2. No R1 G0/0, coloque 192.168.1.1/24, a descrição LAN e `no shutdown`.
3. No SW1, dê à interface VLAN 1 o endereço 192.168.1.2/24, ative a interface e configure `ip default-gateway 192.168.1.1`.
4. Dê ao PC1 192.168.1.10/24 e ao PC2 192.168.1.11/24, os dois com o gateway 192.168.1.1.
5. Faça ping para todos os equipamentos a partir do PC1 e depois salve as configurações com `copy running-config startup-config`.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ping 192.168.1.1` e `ping 192.168.1.11`. Resposta do R1 e do PC2.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/check-1.png)

2. No SW1: `ping 192.168.1.1`. Success rate de 80 ou 100 por cento (o primeiro pacote pode se perder no ARP).

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/check-2.png)

3. No R1: `show ip interface brief`. G0/0 up/up com 192.168.1.1.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/check-3.png)

## Pegadinhas comuns da prova

- `ip default-gateway` é para um switch que não roteia. Um roteador nunca precisa dele.
- `show ip interface brief` mostra administratively down para uma interface desligada e down para um cabo faltando. São duas correções diferentes.

<details>
<summary>Dicas</summary>

- As interfaces do roteador ficam desligadas até você digitar `no shutdown`. As portas do switch já vêm ativas.
- O endereço do próprio switch fica na interface VLAN 1, não em uma porta.
- `no ip domain-lookup` evita que um comando digitado errado trave enquanto o IOS procura por ele como nome de host.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
no ip domain-lookup
banner motd ^Authorized access only^
!
interface GigabitEthernet0/0
 description LAN
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
no ip domain-lookup
banner motd ^Authorized access only^
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** Nenhum PC pinga 192.168.1.1, e o `show ip interface brief` do R1 mostra a G0/0 administratively down. **Correção:** No R1 G0/0, `no shutdown`.

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/fault-1.png)

2. **Sintoma:** O PC2 não pinga nada na LAN. **Correção:** Dê ao PC2 o endereço 192.168.1.11 (estava 192.168.2.11, outra sub-rede).

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/01-first-network-cli-basics/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[Todos os laboratórios do CCNA](../README.md) · [Próximo →](../02-cabos-interfaces-velocidade-duplex/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20first%20network%20with%20CLI%20basics.%20One%202911%20router%20R1%20and%20one%202960%20switch%20SW1%2C%20with%20R1%20G0%2F0%20cabled%20to%20SW1%20G0%2F1.%20Two%20PCs%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20The%20LAN%20is%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%20with%20the%20description%20LAN%2C%20PC1%20is%20192.168.1.10%20and%20PC2%20is%20192.168.1.11%2C%20both%20with%20the%20default%20gateway%20192.168.1.1.%20SW1%20has%20the%20management%20address%20192.168.1.2%20on%20VLAN%201%20and%20the%20default%20gateway%20192.168.1.1.%20Both%20devices%20have%20a%20hostname%2C%20a%20banner%20motd%20that%20says%20Authorized%20access%20only%2C%20and%20no%20ip%20domain-lookup.%20Every%20device%20must%20ping%20every%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=01-first-network-cli-basics-bottom).
