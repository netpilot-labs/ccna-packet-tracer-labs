# 31. PAT (NAT overload) para a internet: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/31-pat-overload-static-routing/) · [Español](../../es/31-pat-overload-rutas-estaticas/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, ISP, SW1, SW2, SRV-WEB, PC1, PC2, PC3](../../4-network-services-and-security/31-pat-overload-static-routing/images/topology.png)

Duas LANs, uma delas atrás de um segundo roteador, dividem o único endereço público do R1 para abrir um servidor web do lado da internet.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 3.2 (Rotas estáticas IPv4 e IPv6), 4.3 (NAT e PAT).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 3.3 (Rotas estáticas IPv4 e IPv6), 4.1 (NAT).

## O que você aprende

- Traduzir muitos hosts privados para um endereço público com PAT
- Ligar uma LAN atrás de um segundo roteador com rotas estáticas e padrão
- Separar uma falha de NAT de uma falha de roteamento

## Download

| Arquivo | O que é |
|---|---|
| [`pat-overload-static-routing-start.pkt`](../../4-network-services-and-security/31-pat-overload-static-routing/pat-overload-static-routing-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`pat-overload-static-routing-solution.pkt`](../../4-network-services-and-security/31-pat-overload-static-routing/pat-overload-static-routing-solution.pkt) | O laboratório pronto |
| [`pat-overload-static-routing-broken.pkt`](../../4-network-services-and-security/31-pat-overload-static-routing/pat-overload-static-routing-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20PAT%20%28NAT%20overload%29%20with%20static%20routing.%20Three%202911%20routers%20R1%2C%20R2%20and%20ISP%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20a%20server%20SRV-WEB.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20PC1%20is%20192.168.1.11%20and%20PC2%20is%20192.168.1.12%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F2%20is%2010.0.0.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.0.2%2F30.%20R2%20G0%2F1%20is%20192.168.2.1%2F24%20and%20PC3%20is%20192.168.2.11%20with%20the%20gateway%20192.168.2.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20a%20static%20route%20to%20192.168.2.0%2F24%20through%2010.0.0.2.%20R2%20has%20a%20default%20route%20to%2010.0.0.1.%20ISP%20has%20no%20route%20to%20any%20private%20network.%20On%20R1%2C%20PAT%20overloads%20the%20G0%2F1%20address%20for%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%20and%20192.168.2.0%200.0.0.255.%20G0%2F0%20and%20G0%2F2%20are%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Every%20PC%20must%20open%20the%20web%20page%20of%20SRV-WEB.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=31-pat-overload-static-routing-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| ISP | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN 1, 192.168.1.0/24: R1 G0/0 .1, PC1 .11 e PC2 .12, gateway 192.168.1.1. Enderece a LAN 2, 192.168.2.0/24: R2 G0/1 .1 e PC3 .11, gateway 192.168.2.1.
2. Enderece os enlaces: R1 G0/2 10.0.0.1/30 para R2 G0/0 10.0.0.2/30, e R1 G0/1 203.0.113.1/30 para ISP G0/0 203.0.113.2/30. A ISP G0/1 é 198.51.100.1/24 e o SRV-WEB 198.51.100.10, gateway 198.51.100.1.
3. No R1, `ip route 0.0.0.0 0.0.0.0 203.0.113.2` e `ip route 192.168.2.0 255.255.255.0 10.0.0.2`. No R2, `ip route 0.0.0.0 0.0.0.0 10.0.0.1`. O ISP não recebe rota para as redes privadas.
4. No R1, `access-list 1 permit 192.168.1.0 0.0.0.255` e `access-list 1 permit 192.168.2.0 0.0.0.255`.
5. No R1, `ip nat inside` na G0/0 e G0/2, `ip nat outside` na G0/1, e `ip nat inside source list 1 interface g0/1 overload`.

## Confira seu trabalho

1. No PC1 e no PC3, Desktop > Web Browser: `http://198.51.100.10`. A página do SRV-WEB abre nos dois.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/31-pat-overload-static-routing/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/31-pat-overload-static-routing/images/check-1b.png)

2. Logo depois, no R1: `show ip nat translations`. Entradas TCP de 192.168.1.11 e 192.168.2.11, as duas com o endereço inside global 203.0.113.1 e o endereço externo 198.51.100.10:80.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/31-pat-overload-static-routing/images/check-2.png)

3. No R1: `show ip route static`. S 192.168.2.0/24 [1/0] via 10.0.0.2 e S* 0.0.0.0/0 [1/0] via 203.0.113.2.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/31-pat-overload-static-routing/images/check-3.png)

## Pegadinhas comuns da prova

- Sem `overload`, só um host interno por vez poderia usar o único endereço público.
- Uma lista de acesso para NAT escolhe o que é traduzido. Ela não bloqueia nada.

<details>
<summary>Dicas</summary>

- O PAT separa os hosts pelo número da porta.
- Uma LAN atrás de outro roteador precisa da sua própria linha na lista de acesso e de `ip nat inside` no enlace até ela.
- Teste primeiro de LAN para LAN e depois o lado da internet.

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
interface GigabitEthernet0/2
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
 no shutdown
!
ip nat inside source list 1 interface GigabitEthernet0/1 overload
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
ip route 192.168.2.0 255.255.255.0 10.0.0.2
!
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.2.0 0.0.0.255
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
 ip address 10.0.0.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.0.1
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

1. **Sintoma:** O PC1 e o PC2 não abrem 198.51.100.10, e o R1 pinga esse endereço. `show access-lists` no R1 mostra a wildcard 0.0.0.7, que termina em 192.168.1.7. **Correção:** No R1, remova essa linha e adicione `access-list 1 permit 192.168.1.0 0.0.0.255`.

   ![Sintoma 1](../../4-network-services-and-security/31-pat-overload-static-routing/images/fault-1.png)

   ![Sintoma 1](../../4-network-services-and-security/31-pat-overload-static-routing/images/fault-1b.png)

2. **Sintoma:** O PC3 não pinga 192.168.1.1, embora pingue o R2. No R1, `show ip route static` lista 192.168.20.0/24 e nenhuma rota para 192.168.2.0/24. **Correção:** No R1, `no ip route 192.168.20.0 255.255.255.0 10.0.0.2` e `ip route 192.168.2.0 255.255.255.0 10.0.0.2`.

   ![Sintoma 2](../../4-network-services-and-security/31-pat-overload-static-routing/images/fault-2.png)

   ![Sintoma 2](../../4-network-services-and-security/31-pat-overload-static-routing/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../30-nat-estatico-e-pool-nat/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../35-servidores-dns-web-e-email/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20PAT%20%28NAT%20overload%29%20with%20static%20routing.%20Three%202911%20routers%20R1%2C%20R2%20and%20ISP%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20PC1%2C%20PC2%20and%20PC3%2C%20and%20a%20server%20SRV-WEB.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20R1%20G0%2F2%20to%20R2%20G0%2F0.%20R2%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20PC3%20on%20SW2%20F0%2F1.%20R1%20G0%2F1%20to%20ISP%20G0%2F0.%20ISP%20G0%2F1%20to%20SRV-WEB.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20PC1%20is%20192.168.1.11%20and%20PC2%20is%20192.168.1.12%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F2%20is%2010.0.0.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.0.2%2F30.%20R2%20G0%2F1%20is%20192.168.2.1%2F24%20and%20PC3%20is%20192.168.2.11%20with%20the%20gateway%20192.168.2.1.%20R1%20G0%2F1%20is%20203.0.113.1%2F30%20and%20ISP%20G0%2F0%20is%20203.0.113.2%2F30.%20ISP%20G0%2F1%20is%20198.51.100.1%2F24%20and%20SRV-WEB%20is%20198.51.100.10%20with%20the%20gateway%20198.51.100.1.%20R1%20has%20a%20default%20route%20to%20203.0.113.2%20and%20a%20static%20route%20to%20192.168.2.0%2F24%20through%2010.0.0.2.%20R2%20has%20a%20default%20route%20to%2010.0.0.1.%20ISP%20has%20no%20route%20to%20any%20private%20network.%20On%20R1%2C%20PAT%20overloads%20the%20G0%2F1%20address%20for%20standard%20access%20list%201%2C%20which%20permits%20192.168.1.0%200.0.0.255%20and%20192.168.2.0%200.0.0.255.%20G0%2F0%20and%20G0%2F2%20are%20NAT%20inside%20and%20G0%2F1%20is%20NAT%20outside.%20Every%20PC%20must%20open%20the%20web%20page%20of%20SRV-WEB.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=31-pat-overload-static-routing-bottom).
