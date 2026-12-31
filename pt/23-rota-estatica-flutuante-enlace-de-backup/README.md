# 23. Uma rota estática flutuante como enlace de backup: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../3-ip-routing/23-floating-static-route-backup-link/) · [Español](../../es/23-ruta-estatica-flotante-enlace-de-respaldo/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, SW1, SW2, PC1, PC2](../../3-ip-routing/23-floating-static-route-backup-link/images/topology.png)

Dois roteadores 2911 ligados por dois enlaces: as rotas estáticas usam o principal, e rotas estáticas flutuantes com distância administrativa 10 assumem quando ele cai.

**Seção:** 3. Roteamento IP · **Nível:** ⭐⭐ · **Tempo:** uns 25 minutos

**CCNA 200-301 v2.0:** 3.1 (Tabela de roteamento), 3.2 (Rotas estáticas IPv4 e IPv6).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 3.2 (Decisões de encaminhamento), 3.3 (Rotas estáticas IPv4 e IPv6).

## O que você aprende

- Criar uma rota de backup com uma distância administrativa maior
- Ver a rota flutuante entrar na tabela só quando a rota principal sai
- Conferir os dois sentidos de um caminho de backup

## Download

| Arquivo | O que é |
|---|---|
| [`floating-static-route-backup-link-start.pkt`](../../3-ip-routing/23-floating-static-route-backup-link/floating-static-route-backup-link-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`floating-static-route-backup-link-solution.pkt`](../../3-ip-routing/23-floating-static-route-backup-link/floating-static-route-backup-link-solution.pkt) | O laboratório pronto |
| [`floating-static-route-backup-link-broken.pkt`](../../3-ip-routing/23-floating-static-route-backup-link/floating-static-route-backup-link-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20floating%20static%20route%20as%20a%20backup%20link.%20Two%202911%20routers%20R1%20and%20R2%20joined%20by%20two%20links%3A%20the%20primary%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.1.0%2F30%20and%20the%20backup%20R1%20G0%2F1%20to%20R2%20G0%2F1%20on%2010.0.2.0%2F30%2C%20R1%20.1%20and%20R2%20.2%20on%20both.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20Each%20router%20has%20a%20static%20route%20to%20the%20other%20LAN%20over%20the%20primary%20link%20and%20a%20floating%20static%20route%20to%20it%20over%20the%20backup%20link%20with%20administrative%20distance%2010.%20When%20the%20primary%20link%20goes%20down%2C%20PC1%20must%20still%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=23-floating-static-route-backup-link-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece o enlace principal (G0/0) com 10.0.1.1/30 no R1 e 10.0.1.2/30 no R2, e o enlace de backup (G0/1) com 10.0.2.1/30 e 10.0.2.2/30.
2. Enderece as LANs na G0/2: R1 192.168.1.1/24, R2 192.168.2.1/24. Dê ao PC1 192.168.1.10 e ao PC2 192.168.2.10 com gateway .1.
3. No R1, `ip route 192.168.2.0 255.255.255.0 10.0.1.2` e `ip route 192.168.2.0 255.255.255.0 10.0.2.2 10`.
4. No R2, `ip route 192.168.1.0 255.255.255.0 10.0.1.1` e `ip route 192.168.1.0 255.255.255.0 10.0.2.1 10`.
5. Desligue a G0/0 do R1, pingue de novo o PC2 a partir do PC1 e depois religue a G0/0.

## Confira seu trabalho

1. No R1: `show ip route static`. Só S 192.168.2.0/24 [1/0] via 10.0.1.2. A rota flutuante não está na tabela.

   ![No Packet Tracer: Confira seu trabalho 1](../../3-ip-routing/23-floating-static-route-backup-link/images/check-1.png)

2. No R1: `interface g0/0` e depois `shutdown`, e `show ip route static` de novo. S 192.168.2.0/24 [10/0] via 10.0.2.2.

   ![No Packet Tracer: Confira seu trabalho 2](../../3-ip-routing/23-floating-static-route-backup-link/images/check-2.png)

3. Com a G0/0 ainda desligada, no PC1, Desktop > Command Prompt: `ping 192.168.2.10`. Depois `no shutdown` na G0/0 do R1. Respostas do PC2 pelo enlace de backup. Depois do `no shutdown` a rota [1/0] volta. Os primeiros pings podem falhar enquanto os roteadores aprendem os endereços MAC (ARP): repita o ping.

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/23-floating-static-route-backup-link/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../3-ip-routing/23-floating-static-route-backup-link/images/check-3b.png)

## Pegadinhas comuns da prova

- Uma rota flutuante nunca aparece em `show ip route` enquanto a principal está ativa. Procure na configuração em execução.
- Uma rota de backup num só roteador só dá tráfego num sentido quando a principal falha.

<details>
<summary>Dicas</summary>

- O número depois do próximo salto é a distância administrativa. Ele precisa ser maior que o da rota principal.
- `show running-config | include ip route` mostra a rota flutuante mesmo quando ela não está na tabela.
- Desligar uma ponta de um enlace derruba a outra ponta também, então os dois roteadores trocam de caminho.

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
 description Primary to R2
 ip address 10.0.1.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 description Backup to R2
 ip address 10.0.2.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 description LAN
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
ip route 192.168.2.0 255.255.255.0 10.0.1.2
ip route 192.168.2.0 255.255.255.0 10.0.2.2 10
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
 description Primary to R1
 ip address 10.0.1.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 description Backup to R1
 ip address 10.0.2.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 description LAN
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.1.1
ip route 192.168.1.0 255.255.255.0 10.0.2.1 10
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

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** No R1, `show ip route static` mostra 192.168.2.0/24 [10/0] via 10.0.2.2 com o enlace principal ativo. **Correção:** No R1, `no ip route 192.168.2.0 255.255.255.0 10.0.1.2 250` e `ip route 192.168.2.0 255.255.255.0 10.0.1.2`.

   ![Sintoma 1](../../3-ip-routing/23-floating-static-route-backup-link/images/fault-1.png)

2. **Sintoma:** Desligue a G0/0 do R2: o PC1 não pinga mais o PC2, e o `show ip route` do R2 não tem rota para 192.168.1.0/24. **Correção:** No R2, `ip route 192.168.1.0 255.255.255.0 10.0.2.1 10`, depois `no shutdown` na G0/0.

   ![Sintoma 2](../../3-ip-routing/23-floating-static-route-backup-link/images/fault-2.png)

   ![Sintoma 2](../../3-ip-routing/23-floating-static-route-backup-link/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../22-rotas-estaticas-ipv4-rede-host-padrao/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../24-roteamento-estatico-ipv6-slaac/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20floating%20static%20route%20as%20a%20backup%20link.%20Two%202911%20routers%20R1%20and%20R2%20joined%20by%20two%20links%3A%20the%20primary%20R1%20G0%2F0%20to%20R2%20G0%2F0%20on%2010.0.1.0%2F30%20and%20the%20backup%20R1%20G0%2F1%20to%20R2%20G0%2F1%20on%2010.0.2.0%2F30%2C%20R1%20.1%20and%20R2%20.2%20on%20both.%20R1%20G0%2F2%20goes%20to%202960%20switch%20SW1%20G0%2F1%20with%20PC1%20on%20SW1%20F0%2F1%2C%20LAN%20192.168.1.0%2F24.%20R2%20G0%2F2%20goes%20to%202960%20switch%20SW2%20G0%2F1%20with%20PC2%20on%20SW2%20F0%2F1%2C%20LAN%20192.168.2.0%2F24.%20Routers%20are%20.1%20on%20their%20LANs%20and%20the%20PCs%20.10%20with%20gateway%20.1.%20Each%20router%20has%20a%20static%20route%20to%20the%20other%20LAN%20over%20the%20primary%20link%20and%20a%20floating%20static%20route%20to%20it%20over%20the%20backup%20link%20with%20administrative%20distance%2010.%20When%20the%20primary%20link%20goes%20down%2C%20PC1%20must%20still%20ping%20PC2.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=23-floating-static-route-backup-link-bottom).
