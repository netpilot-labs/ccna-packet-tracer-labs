# 5. Sub-redes com VLSM: um bloco dividido em três LANs: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/) · [Español](../../es/05-subneteo-vlsm-tres-lans/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW-A, SW-B, SW-C, PC-A, PC-B, PC-C](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/topology.png)

Uma /24 dividida em três com VLSM, começando pela maior LAN: 100, 50 e 20 hosts em um só roteador.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 1.3 (Endereçamento IPv4 e sub-redes).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.6 (Endereçamento IPv4 e sub-redes).

## O que você aprende

- Dimensionar uma sub-rede pela quantidade de hosts e dar o primeiro bloco para a maior LAN
- Achar o primeiro endereço utilizável, o último e o de broadcast de uma /25, uma /26 e uma /27
- Comprovar o plano com pings através do roteador

## Download

| Arquivo | O que é |
|---|---|
| [`subnetting-vlsm-three-lans-start.pkt`](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/subnetting-vlsm-three-lans-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`subnetting-vlsm-three-lans-solution.pkt`](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/subnetting-vlsm-three-lans-solution.pkt) | O laboratório pronto |
| [`subnetting-vlsm-three-lans-broken.pkt`](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/subnetting-vlsm-three-lans-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLSM%20subnetting%20lab.%20Split%20192.168.10.0%2F24%20for%20three%20LANs%20on%20one%202911%20router%20R1%3A%20LAN-A%20for%20100%20hosts%20is%20192.168.10.0%2F25%20on%20R1%20G0%2F0%2C%20LAN-B%20for%2050%20hosts%20is%20192.168.10.128%2F26%20on%20R1%20G0%2F1%2C%20LAN-C%20for%2020%20hosts%20is%20192.168.10.192%2F27%20on%20R1%20G0%2F2.%20R1%20takes%20the%20first%20usable%20address%20of%20each%20subnet.%20Each%20LAN%20has%20a%202960%20switch%20%28SW-A%2C%20SW-B%2C%20SW-C%29%20cabled%20from%20its%20R1%20port%20to%20the%20switch%20G0%2F1%2C%20and%20one%20PC%20on%20the%20switch%20F0%2F1%20%28PC-A%2C%20PC-B%2C%20PC-C%29%20with%20the%20last%20usable%20address%20of%20its%20subnet%20and%20R1%20as%20the%20default%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=05-subnetting-vlsm-three-lans-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| SW-C | 2960-24TT | Switch |
| PC-A | PC-PT | PC |
| PC-B | PC-PT | PC |
| PC-C | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Monte o plano: LAN-A /25, LAN-B /26, LAN-C /27, nessa ordem a partir de 192.168.10.0.
2. No R1, dê à G0/0, G0/1 e G0/2 o primeiro endereço utilizável da LAN-A, LAN-B e LAN-C e ative as interfaces.
3. Dê ao PC-A 192.168.10.126/25, ao PC-B 192.168.10.190/26 e ao PC-C 192.168.10.222/27, cada um com o endereço do R1 na sua LAN como gateway.
4. Faça ping entre os três PCs.

## Confira seu trabalho

1. No PC-A, Desktop > Command Prompt: `ping 192.168.10.190` e `ping 192.168.10.222`. Resposta do PC-B e do PC-C.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/check-1.png)

2. No R1: `show ip interface brief`. G0/0 192.168.10.1, G0/1 192.168.10.129, G0/2 192.168.10.193, todas up/up.

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/check-2.png)

3. No R1: `show ip route connected`. 192.168.10.0/25, 192.168.10.128/26 e 192.168.10.192/27 diretamente conectadas.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/check-3.png)

## Pegadinhas comuns da prova

- Atribua primeiro a maior sub-rede, senão os blocos se sobrepõem.
- A máscara precisa ser igual no roteador e no host. Um host com uma sub-rede menor que a do roteador pode ficar sem gateway.

<details>
<summary>Dicas</summary>

- 100 hosts precisam de 7 bits de host (126 utilizáveis), 50 precisam de 6 (62), 20 precisam de 5 (30).
- Uma /26 que começa em .128 termina em .191, então o último host utilizável é .190.
- Uma /27 que começa em .192 termina em .223.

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
 description LAN-A 192.168.10.0/25
 ip address 192.168.10.1 255.255.255.128
 no shutdown
!
interface GigabitEthernet0/1
 description LAN-B 192.168.10.128/26
 ip address 192.168.10.129 255.255.255.192
 no shutdown
!
interface GigabitEthernet0/2
 description LAN-C 192.168.10.192/27
 ip address 192.168.10.193 255.255.255.224
 no shutdown
!
end
```

**SW-A**

```
hostname SW-A
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW-B**

```
hostname SW-B
!
interface FastEthernet0/1
 switchport mode access
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
end
```

**SW-C**

```
hostname SW-C
!
interface FastEthernet0/1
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

1. **Sintoma:** O PC-B não pinga o PC-A nem o PC-C, mas o R1 pinga o PC-B. **Correção:** Coloque o gateway do PC-B em 192.168.10.129 (estava 192.168.10.190, o próprio endereço dele).

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/fault-1.png)

2. **Sintoma:** O PC-C não pinga nada fora da sua LAN. **Correção:** Coloque a máscara do PC-C em 255.255.255.224 (estava /28, que deixa o gateway .193 fora da sub-rede).

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/05-subnetting-vlsm-three-lans/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../04-enderecamento-ipv4-enderecos-privados/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../07-enderecamento-ipv6-link-local-eui-64/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20VLSM%20subnetting%20lab.%20Split%20192.168.10.0%2F24%20for%20three%20LANs%20on%20one%202911%20router%20R1%3A%20LAN-A%20for%20100%20hosts%20is%20192.168.10.0%2F25%20on%20R1%20G0%2F0%2C%20LAN-B%20for%2050%20hosts%20is%20192.168.10.128%2F26%20on%20R1%20G0%2F1%2C%20LAN-C%20for%2020%20hosts%20is%20192.168.10.192%2F27%20on%20R1%20G0%2F2.%20R1%20takes%20the%20first%20usable%20address%20of%20each%20subnet.%20Each%20LAN%20has%20a%202960%20switch%20%28SW-A%2C%20SW-B%2C%20SW-C%29%20cabled%20from%20its%20R1%20port%20to%20the%20switch%20G0%2F1%2C%20and%20one%20PC%20on%20the%20switch%20F0%2F1%20%28PC-A%2C%20PC-B%2C%20PC-C%29%20with%20the%20last%20usable%20address%20of%20its%20subnet%20and%20R1%20as%20the%20default%20gateway.%20Every%20PC%20must%20ping%20every%20other%20PC.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=05-subnetting-vlsm-three-lans-bottom).
