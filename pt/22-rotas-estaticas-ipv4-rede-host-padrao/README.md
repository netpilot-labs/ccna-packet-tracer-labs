# 22. Rotas estáticas IPv4: rotas de rede, de host e padrão: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/22-ipv4-static-default-host-routes/) · [Español](../../es/22-rutas-estaticas-ipv4-red-host-por-defecto/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, R3, SW1, SW2, SW3, SRV1, PC1, PC2](../../3-ip-routing/22-ipv4-static-default-host-routes/images/topology.png)

Três roteadores 2911 em linha sem protocolo de roteamento: um roteador stub só com uma rota padrão, uma rota de host para um servidor e rotas de rede de volta.

**Seção:** 3. Roteamento IP · **Nível:** ⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 3.2 (Rotas estáticas IPv4 e IPv6).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 3.3 (Rotas estáticas IPv4 e IPv6).

## O que você aprende

- Escrever rotas estáticas de rede, de host (/32) e padrão
- Escolher uma rota padrão para uma rede stub com uma única saída
- Ler as entradas S e S* em `show ip route`

## Download

| Arquivo | O que é |
|---|---|
| [`ipv4-static-default-host-routes-start.pkt`](../../3-ip-routing/22-ipv4-static-default-host-routes/ipv4-static-default-host-routes-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ipv4-static-default-host-routes-solution.pkt`](../../3-ip-routing/22-ipv4-static-default-host-routes/ipv4-static-default-host-routes-solution.pkt) | O laboratório pronto |
| [`ipv4-static-default-host-routes-broken.pkt`](../../3-ip-routing/22-ipv4-static-default-host-routes/ipv4-static-default-host-routes-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv4%20static%20routes%3A%20network%2C%20host%20and%20default%20routes.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%20on%20SW1%20F0%2F1%2C%20R2%20LAN%20192.168.2.0%2F24%20with%20PC2%20at%20192.168.2.10%20on%20SW2%20F0%2F1%2C%20R3%20LAN%20203.0.113.0%2F24%20with%20server%20SRV1%20at%20203.0.113.10%20on%20SW3%20F0%2F1%20running%20a%20web%20page.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20host%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20No%20dynamic%20routing.%20R1%20has%20only%20a%20default%20route%20via%2010.0.12.2.%20R2%20has%20the%20network%20route%20192.168.1.0%2F24%20via%2010.0.12.1%20and%20the%20host%20route%20203.0.113.10%2F32%20via%2010.0.23.2%2C%20and%20no%20other%20route%20into%20203.0.113.0%2F24.%20R3%20has%20the%20network%20routes%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20via%2010.0.23.1.%20PC1%20and%20PC2%20must%20ping%20each%20other%20and%20open%20SRV1%27s%20web%20page.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=22-ipv4-static-default-host-routes-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| R3 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece os enlaces: R1 G0/0 10.0.12.1/30 e R2 G0/0 10.0.12.2/30, R2 G0/1 10.0.23.1/30 e R3 G0/0 10.0.23.2/30.
2. Enderece as LANs na G0/2: R1 192.168.1.1/24, R2 192.168.2.1/24, R3 203.0.113.1/24. Dê ao PC1 192.168.1.10, ao PC2 192.168.2.10 e ao SRV1 203.0.113.10, cada um com o .1 do seu roteador como gateway, e ligue o serviço HTTP do SRV1.
3. No R1, uma rota padrão: `ip route 0.0.0.0 0.0.0.0 10.0.12.2`.
4. No R2, a rota de rede para 192.168.1.0/24 via 10.0.12.1 e, para a LAN do R3, só a rota de host `ip route 203.0.113.10 255.255.255.255 10.0.23.2`.
5. No R3, rotas de rede para 192.168.1.0/24 e 192.168.2.0/24 via 10.0.23.1. Depois faça ping e abra a página do SRV1 nos dois PCs.

## Confira seu trabalho

1. No R1: `show ip route`. S* 0.0.0.0/0 [1/0] via 10.0.12.2 e Gateway of last resort is 10.0.12.2.

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/22-ipv4-static-default-host-routes/images/check-1.png)

2. No R2: `show ip route static`. S 192.168.1.0/24 [1/0] via 10.0.12.1 e S 203.0.113.10/32 [1/0] via 10.0.23.2.

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/22-ipv4-static-default-host-routes/images/check-2.png)

3. No PC1, Desktop > Web Browser: `http://203.0.113.10`. No PC2, Command Prompt: `ping 192.168.1.10`. A página web do SRV1 abre, e o PC1 responde ao PC2. Os primeiros pings podem falhar enquanto os roteadores aprendem os endereços MAC (ARP): repita o ping.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/22-ipv4-static-default-host-routes/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/22-ipv4-static-default-host-routes/images/check-3b.png)

## Pegadinhas comuns da prova

- O R2 não tem rota para 203.0.113.1, só para o .10, então `ping 203.0.113.1` a partir do R2 falha. É a rota de host fazendo o seu trabalho.
- Uma rota padrão num roteador no meio da rede pode criar um loop de tráfego entre dois roteadores.

<details>
<summary>Dicas</summary>

- Uma rota de host usa a máscara 255.255.255.255.
- Uma rota estática só funciona num sentido: cada roteador do caminho precisa de uma rota de volta.
- `show ip route` mostra o gateway of last resort quando há uma rota padrão na tabela.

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
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.2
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
 ip address 10.0.23.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 203.0.113.10 255.255.255.255 10.0.23.2
```

**R3**

```
license boot module c2900 technology-package securityk9
!
hostname R3
!
interface GigabitEthernet0/0
 ip address 10.0.23.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 ip address 203.0.113.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.23.1
ip route 192.168.2.0 255.255.255.0 10.0.23.1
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

1. **Sintoma:** O PC1 pinga o gateway e 10.0.12.2, mas nada depois do R2. No R1, `show ip route` diz Gateway of last resort is not set. **Correção:** No R1, `ip route 0.0.0.0 0.0.0.0 10.0.12.2`.

   ![Sintoma 1](../../3-ip-routing/22-ipv4-static-default-host-routes/images/fault-1.png)

   ![Sintoma 1](../../3-ip-routing/22-ipv4-static-default-host-routes/images/fault-1b.png)

2. **Sintoma:** O PC2 não pinga nem abre 203.0.113.10. No R2, `show ip route static` mostra 203.0.113.100/32. **Correção:** No R2, `no ip route 203.0.113.100 255.255.255.255 10.0.23.2` e `ip route 203.0.113.10 255.255.255.255 10.0.23.2`.

   ![Sintoma 2](../../3-ip-routing/22-ipv4-static-default-host-routes/images/fault-2.png)

   ![Sintoma 2](../../3-ip-routing/22-ipv4-static-default-host-routes/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../21-tabela-de-roteamento-prefixo-mais-longo/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../23-rota-estatica-flutuante-enlace-de-backup/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IPv4%20static%20routes%3A%20network%2C%20host%20and%20default%20routes.%20Three%202911%20routers%20in%20a%20line%3A%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.12.0%2F30%20%28R1%20.1%2C%20R2%20.2%29%20and%20R2%20G0%2F1%20to%20R3%20G0%2F0%20on%2010.0.23.0%2F30%20%28R2%20.1%2C%20R3%20.2%29.%20Each%20router%27s%20G0%2F2%20goes%20to%20a%202960%20switch%20G0%2F1%20%28SW1%20on%20R1%2C%20SW2%20on%20R2%2C%20SW3%20on%20R3%29%3A%20R1%20LAN%20192.168.1.0%2F24%20with%20PC1%20at%20192.168.1.10%20on%20SW1%20F0%2F1%2C%20R2%20LAN%20192.168.2.0%2F24%20with%20PC2%20at%20192.168.2.10%20on%20SW2%20F0%2F1%2C%20R3%20LAN%20203.0.113.0%2F24%20with%20server%20SRV1%20at%20203.0.113.10%20on%20SW3%20F0%2F1%20running%20a%20web%20page.%20Each%20router%20is%20.1%20on%20its%20LAN%20and%20each%20host%20uses%20its%20router%27s%20.1%20as%20the%20gateway.%20No%20dynamic%20routing.%20R1%20has%20only%20a%20default%20route%20via%2010.0.12.2.%20R2%20has%20the%20network%20route%20192.168.1.0%2F24%20via%2010.0.12.1%20and%20the%20host%20route%20203.0.113.10%2F32%20via%2010.0.23.2%2C%20and%20no%20other%20route%20into%20203.0.113.0%2F24.%20R3%20has%20the%20network%20routes%20192.168.1.0%2F24%20and%20192.168.2.0%2F24%20via%2010.0.23.1.%20PC1%20and%20PC2%20must%20ping%20each%20other%20and%20open%20SRV1%27s%20web%20page.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=22-ipv4-static-default-host-routes-bottom).
