# 14. CDP e LLDP: mapeie uma rede que você não vê: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/) · [Español](../../es/14-cdp-lldp-descubrimiento-de-vecinos/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, SW1, SW2, PC1](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/topology.png)

Dois roteadores, dois switches e um PC numa sub-rede, mapeados pela linha de comando com CDP e LLDP.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐ · **Tempo:** uns 20 minutos

**CCNA 200-301 v2.0:** 2.3 (CDP e LLDP contra a documentação).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.3 (CDP e LLDP).

## O que você aprende

- Ler `show cdp neighbors` e `show cdp neighbors detail` para desenhar uma topologia
- Ligar o LLDP e ler `show lldp neighbors`
- Desligar o CDP num equipamento ou numa só porta e ver o que some

## Download

| Arquivo | O que é |
|---|---|
| [`cdp-lldp-neighbor-discovery-start.pkt`](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/cdp-lldp-neighbor-discovery-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`cdp-lldp-neighbor-discovery-solution.pkt`](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/cdp-lldp-neighbor-discovery-solution.pkt) | O laboratório pronto |
| [`cdp-lldp-neighbor-discovery-broken.pkt`](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/cdp-lldp-neighbor-discovery-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20CDP%20and%20LLDP%20neighbor%20discovery%20lab.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%20and%20one%20PC%20PC1%2C%20all%20in%20192.168.1.0%2F24.%20R1%20G0%2F0%20%28192.168.1.1%29%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20R2%20G0%2F0%20%28192.168.1.2%29%20to%20SW2%20F0%2F24%2C%20PC1%20%28192.168.1.100%2C%20gateway%20192.168.1.1%29%20on%20SW1%20F0%2F1.%20SW1%20interface%20Vlan1%20192.168.1.11%20and%20SW2%20interface%20Vlan1%20192.168.1.12.%20CDP%20runs%20on%20every%20device%20and%20lldp%20run%20is%20set%20on%20R1%2C%20R2%2C%20SW1%20and%20SW2.%20PC1%20must%20ping%20every%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=14-cdp-lldp-neighbor-discovery-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Cabeie e endereçe os equipamentos: R1 G0/0 192.168.1.1, R2 G0/0 192.168.1.2, SW1 Vlan1 .11, SW2 Vlan1 .12, PC1 .100 com gateway .1.
2. Deixe o CDP ligado em tudo (ele vem ligado por padrão).
3. Rode `lldp run` no R1, R2, SW1 e SW2.
4. Sem olhar a área de trabalho, desenhe a topologia com `show cdp neighbors` no SW1 e no SW2.
5. Ache o endereço do R2 a partir do SW2 com `show cdp neighbors detail`.

## Confira seu trabalho

1. No SW1: `show cdp neighbors`. R1 na Gig 0/1 (porta Gig 0/0) e SW2 na Gig 0/2 (porta Gig 0/1).

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/check-1.png)

2. No SW2: `show cdp neighbors detail`. R2 na Fas 0/24 com o endereço IP 192.168.1.2 e a versão do IOS.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/check-2.png)

3. No R1: `show lldp neighbors`. SW1 na Gig0/0 com a porta Gig0/1.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/check-3.png)

## Pegadinhas comuns da prova

- `no cdp run` desliga o CDP no equipamento inteiro, `no cdp enable` numa interface.
- Um PC não envia CDP, então nunca aparece na lista de vizinhos de um switch.

<details>
<summary>Dicas</summary>

- CDP e LLDP só veem equipamentos ligados diretamente. O SW1 nunca mostra o R2.
- `show cdp neighbors` mostra primeiro a porta local e por último a porta do vizinho.
- Os vizinhos podem levar até um minuto para aparecer depois de uma mudança.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
cdp run
lldp run
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
cdp run
lldp run
interface GigabitEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
```

**SW1**

```
hostname SW1
cdp run
lldp run
interface Vlan1
 ip address 192.168.1.11 255.255.255.0
 no shutdown
ip default-gateway 192.168.1.1
```

**SW2**

```
hostname SW2
cdp run
lldp run
interface Vlan1
 ip address 192.168.1.12 255.255.255.0
 no shutdown
ip default-gateway 192.168.1.1
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** `show cdp neighbors` no SW2 não mostra o R2, embora o R2 responda ao ping. **Correção:** No R2, `cdp run`.

   ![Sintoma 1](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/fault-1.png)

2. **Sintoma:** O SW1 e o SW2 não se veem em `show cdp neighbors`, embora o PC1 pingue o SW2. **Correção:** No SW1 G0/2, `cdp enable`.

   ![Sintoma 2](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/fault-2.png)

   ![Sintoma 2](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/fault-2b.png)

3. **Sintoma:** `show lldp neighbors` no SW1 mostra o SW2 mas não o R1. **Correção:** No R1, `lldp run`.

   ![Sintoma 3](../../2-switching-and-network-access/14-cdp-lldp-neighbor-discovery/images/fault-3.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../13-roteamento-entre-vlans-switch-camada-3-svi/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../15-rapid-pvst-root-bridge-portfast-bpdu-guard/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20CDP%20and%20LLDP%20neighbor%20discovery%20lab.%20Two%202911%20routers%20R1%20and%20R2%2C%20two%202960%20switches%20SW1%20and%20SW2%20and%20one%20PC%20PC1%2C%20all%20in%20192.168.1.0%2F24.%20R1%20G0%2F0%20%28192.168.1.1%29%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20R2%20G0%2F0%20%28192.168.1.2%29%20to%20SW2%20F0%2F24%2C%20PC1%20%28192.168.1.100%2C%20gateway%20192.168.1.1%29%20on%20SW1%20F0%2F1.%20SW1%20interface%20Vlan1%20192.168.1.11%20and%20SW2%20interface%20Vlan1%20192.168.1.12.%20CDP%20runs%20on%20every%20device%20and%20lldp%20run%20is%20set%20on%20R1%2C%20R2%2C%20SW1%20and%20SW2.%20PC1%20must%20ping%20every%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=14-cdp-lldp-neighbor-discovery-bottom).
