# 34. Relay DHCP com ip helper-address: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/) · [Español](../../es/34-relay-dhcp-ip-helper-address/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, SW1, SW2, SW3, SRV-DHCP, PC1, PC2, PC3](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/topology.png)

Um servidor DHCP a dois roteadores de distância atende duas LANs, porque o R1 encaminha a ele como unicast o broadcast de cada PC.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor e relay).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.3 (DHCP e DNS), 4.6 (Cliente e relay DHCP).

## O que você aprende

- Encaminhar pedidos DHCP entre roteadores com `ip helper-address`
- Criar no servidor um pool para cada LAN remota
- Conferir os dois sentidos: o pedido na ida e a oferta na volta

## Download

| Arquivo | O que é |
|---|---|
| [`dhcp-relay-ip-helper-start.pkt`](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/dhcp-relay-ip-helper-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`dhcp-relay-ip-helper-solution.pkt`](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/dhcp-relay-ip-helper-solution.pkt) | O laboratório pronto |
| [`dhcp-relay-ip-helper-broken.pkt`](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/dhcp-relay-ip-helper-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20DHCP%20relay%20with%20ip%20helper-address.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20a%20server%20SRV-DHCP%20and%20three%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW3%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW3%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20R1%20G0%2F2%20is%20192.168.2.1%2F24%2C%20R1%20G0%2F1%20is%2010.0.12.1%2F30%2C%20R2%20G0%2F0%20is%2010.0.12.2%2F30%20and%20R2%20G0%2F1%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%20with%20the%20gateway%20192.168.100.1.%20R1%20has%20a%20static%20route%20to%20192.168.100.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20SRV-DHCP%20has%20pool%20LAN1%20for%20192.168.1.0%2F24%20%28gateway%20192.168.1.1%2C%20first%20address%20192.168.1.100%2C%2050%20users%29%20and%20pool%20LAN2%20for%20192.168.2.0%2F24%20%28gateway%20192.168.2.1%2C%20first%20address%20192.168.2.100%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20R1%20G0%2F0%20and%20R1%20G0%2F2%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20three%20PCs%20use%20DHCP.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=34-dhcp-relay-ip-helper-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV-DHCP | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece o R1: G0/0 192.168.1.1/24, G0/2 192.168.2.1/24 e G0/1 10.0.12.1/30. Enderece o R2: G0/0 10.0.12.2/30 e G0/1 192.168.100.1/24. O SRV-DHCP é 192.168.100.10 com o gateway 192.168.100.1.
2. No R1, `ip route 192.168.100.0 255.255.255.0 10.0.12.2`. No R2, `ip route 192.168.1.0 255.255.255.0 10.0.12.1` e `ip route 192.168.2.0 255.255.255.0 10.0.12.1`.
3. No SRV-DHCP, Services > DHCP, coloque o serviço em On e adicione o pool LAN1 (gateway 192.168.1.1, DNS 8.8.8.8, início 192.168.1.100, 50 usuários) e o pool LAN2 (gateway 192.168.2.1, DNS 8.8.8.8, início 192.168.2.100, 50 usuários), os dois com a máscara 255.255.255.0.
4. Na G0/0 e na G0/2 do R1, `ip helper-address 192.168.100.10`.
5. No PC1, PC2 e PC3, Desktop > IP Configuration, escolha DHCP.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ipconfig /all`. Um endereço 192.168.1.x do .100 em diante, gateway 192.168.1.1 e servidor DHCP 192.168.100.10.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/check-1.png)

2. No PC3: `ipconfig`, e depois `ping 192.168.100.10`. Um endereço 192.168.2.x do .100 em diante com o gateway 192.168.2.1, e respostas do SRV-DHCP.

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/check-2.png)

3. No R1: `show ip interface g0/0`. Helper address is 192.168.100.10.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/check-3.png)

## Pegadinhas comuns da prova

- Roteadores não encaminham broadcasts. Sem helper, o pedido do PC para no R1.
- O endereço do helper é o do servidor, não o do próximo roteador.

<details>
<summary>Dicas</summary>

- O helper vai na interface voltada para os PCs, não na voltada para o servidor.
- O R1 coloca no pedido o seu próprio endereço daquela LAN, e com ele o servidor escolhe o pool.
- A resposta do servidor vai para o endereço LAN do R1, então o R2 precisa de uma rota para essa LAN.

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
 ip helper-address 192.168.100.10
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 192.168.100.10
 no shutdown
!
ip route 192.168.100.0 255.255.255.0 10.0.12.2
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.100.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.2.0 255.255.255.0 10.0.12.1
!
end
```

**SW1**

```
hostname SW1
!
end
```

**SW2**

```
hostname SW2
!
end
```

**SW3**

```
hostname SW3
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC3 não recebe um endereço 192.168.2.x: `ipconfig` mostra 0.0.0.0 ou 169.254.x.x. No R1, `show ip interface g0/2` diz Helper address is 192.168.100.1, que é o R2. **Correção:** Na G0/2 do R1, `no ip helper-address 192.168.100.1` e `ip helper-address 192.168.100.10`.

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/fault-1.png)

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/fault-1b.png)

2. **Sintoma:** O PC1 e o PC2 não recebem um endereço 192.168.1.x, embora a G0/0 do R1 tenha o helper certo. No R2, `show ip route static` não tem rota para 192.168.1.0/24. **Correção:** No R2, `ip route 192.168.1.0 255.255.255.0 10.0.12.1`.

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/fault-2.png)

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/34-dhcp-relay-ip-helper/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../33-servidor-dhcp-em-um-roteador/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../56-diagnostico-de-conectividade-de-clientes/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20DHCP%20relay%20with%20ip%20helper-address.%20Two%202911%20routers%20R1%20and%20R2%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20a%20server%20SRV-DHCP%20and%20three%20PCs.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW3%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW3%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20R1%20G0%2F2%20is%20192.168.2.1%2F24%2C%20R1%20G0%2F1%20is%2010.0.12.1%2F30%2C%20R2%20G0%2F0%20is%2010.0.12.2%2F30%20and%20R2%20G0%2F1%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%20with%20the%20gateway%20192.168.100.1.%20R1%20has%20a%20static%20route%20to%20192.168.100.0%2F24%20through%2010.0.12.2.%20R2%20has%20static%20routes%20to%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20through%2010.0.12.1.%20SRV-DHCP%20has%20pool%20LAN1%20for%20192.168.1.0%2F24%20%28gateway%20192.168.1.1%2C%20first%20address%20192.168.1.100%2C%2050%20users%29%20and%20pool%20LAN2%20for%20192.168.2.0%2F24%20%28gateway%20192.168.2.1%2C%20first%20address%20192.168.2.100%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%208.8.8.8.%20R1%20G0%2F0%20and%20R1%20G0%2F2%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20three%20PCs%20use%20DHCP.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=34-dhcp-relay-ip-helper-bottom).
