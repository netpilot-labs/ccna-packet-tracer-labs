# 33. Um servidor DHCP em um roteador: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/) · [Español](../../es/33-servidor-dhcp-en-un-router/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SW2, PC1, PC2, PC3, PC4](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/topology.png)

Um roteador distribui endereços, gateways e DNS aos PCs de duas LANs, e reserva os dez primeiros endereços de cada uma.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐ · **Tempo:** uns 25 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor e relay).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.3 (DHCP e DNS), 4.6 (Cliente e relay DHCP).

## O que você aprende

- Criar um pool DHCP por LAN em um roteador Cisco
- Deixar endereços fora de um pool com `ip dhcp excluded-address`
- Seguir uma concessão do PC até `show ip dhcp binding`

## Download

| Arquivo | O que é |
|---|---|
| [`dhcp-server-on-a-router-start.pkt`](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/dhcp-server-on-a-router-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`dhcp-server-on-a-router-solution.pkt`](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/dhcp-server-on-a-router-solution.pkt) | O laboratório pronto |
| [`dhcp-server-on-a-router-broken.pkt`](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/dhcp-server-on-a-router-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20router%20as%20the%20DHCP%20server%20for%20two%20LANs.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20four%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1%20and%20PC4%20on%20SW2%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.20.1%2F24.%20On%20R1%2C%20exclude%20192.168.10.1%20to%20192.168.10.10%20and%20192.168.20.1%20to%20192.168.20.10%20from%20DHCP.%20Pool%20LAN10%20serves%20192.168.10.0%2F24%20with%20the%20default%20router%20192.168.10.1%20and%20pool%20LAN20%20serves%20192.168.20.0%2F24%20with%20the%20default%20router%20192.168.20.1%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20All%20four%20PCs%20use%20DHCP%2C%20and%20every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=33-dhcp-server-on-a-router-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No R1, G0/0 192.168.10.1/24 e G0/1 192.168.20.1/24, as duas ativas.
2. No R1, `ip dhcp excluded-address 192.168.10.1 192.168.10.10` e `ip dhcp excluded-address 192.168.20.1 192.168.20.10`.
3. No R1, `ip dhcp pool LAN10` com `network 192.168.10.0 255.255.255.0`, `default-router 192.168.10.1` e `dns-server 8.8.8.8`.
4. No R1, `ip dhcp pool LAN20` com `network 192.168.20.0 255.255.255.0`, `default-router 192.168.20.1` e `dns-server 8.8.8.8`.
5. Do PC1 ao PC4, Desktop > IP Configuration, escolha DHCP.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ipconfig /all`. Um endereço 192.168.10.x do .11 em diante, gateway 192.168.10.1 e servidor DNS 8.8.8.8.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/check-1.png)

2. No R1: `show ip dhcp binding`. Quatro concessões: duas em 192.168.10.0/24 e duas em 192.168.20.0/24, com o endereço MAC de cada PC.

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/check-2.png)

3. No PC1: `ping` no endereço do PC3 que aparece no `ipconfig` dele. Respostas do PC3. O primeiro ping pode se perder.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/check-3.png)

## Pegadinhas comuns da prova

- `ip dhcp excluded-address` é um comando global, não uma linha dentro do pool.
- O `default-router` do pool é o gateway do PC. Um errado também gera concessão, e o PC parece bem até sair da sua LAN.

<details>
<summary>Dicas</summary>

- O R1 escolhe o pool pelo endereço da interface por onde o pedido entrou.
- Exclua os endereços antes de criar o pool, para que nenhum seja emprestado.
- Um PC que mostra 0.0.0.0 ou um endereço 169.254.x.x não recebeu resposta de nenhum servidor DHCP.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
!
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
!
ip dhcp pool LAN20
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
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
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
interface FastEthernet0/2
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC1 e o PC2 não recebem um endereço 192.168.10.x. `show running-config` no R1 tem `network 192.168.100.0 255.255.255.0` no pool LAN10. **Correção:** No R1, em `ip dhcp pool LAN10`, `network 192.168.10.0 255.255.255.0`. Depois coloque o PC1 e o PC2 em Static e de novo em DHCP.

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/fault-1.png)

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/fault-1b.png)

2. **Sintoma:** O PC3 recebe um endereço 192.168.20.x mas não pinga 192.168.10.1. O `ipconfig` dele mostra o gateway 192.168.20.254. **Correção:** No R1, em `ip dhcp pool LAN20`, `default-router 192.168.20.1`. Depois renove o PC3 e o PC4.

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/33-dhcp-server-on-a-router/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../09-projeto-pequeno-escritorio-wifi-dhcp-dns-web/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../34-relay-dhcp-ip-helper-address/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20router%20as%20the%20DHCP%20server%20for%20two%20LANs.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20and%20four%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1%20and%20PC4%20on%20SW2%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.20.1%2F24.%20On%20R1%2C%20exclude%20192.168.10.1%20to%20192.168.10.10%20and%20192.168.20.1%20to%20192.168.20.10%20from%20DHCP.%20Pool%20LAN10%20serves%20192.168.10.0%2F24%20with%20the%20default%20router%20192.168.10.1%20and%20pool%20LAN20%20serves%20192.168.20.0%2F24%20with%20the%20default%20router%20192.168.20.1%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20All%20four%20PCs%20use%20DHCP%2C%20and%20every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=33-dhcp-server-on-a-router-bottom).
