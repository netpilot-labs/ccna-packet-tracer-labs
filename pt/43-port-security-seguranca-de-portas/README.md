# 43. Port security: segurança de portas no switch: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/43-port-security/) · [Español](../../es/43-port-security-seguridad-de-puertos/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, SRV1, PC1, PC2, PC3, PC4, HUB1](../../4-network-services-and-security/43-port-security/images/topology.png)

Um switch 2960 limita quem pode se conectar: endereços MAC sticky em três portas, cada uma com outro modo de violação, uma delas atrás de um hub.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐ · **Tempo:** uns 25 minutos

**CCNA 200-301 v2.0:** 4.7.e (Segurança de portas).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 5.7 (Segurança de camada 2).

## O que você aprende

- Ativar o port security e definir o máximo de endereços MAC
- Aprender endereços com sticky e vê-los na configuração
- Diferenciar os modos de violação shutdown, restrict e protect

## Download

| Arquivo | O que é |
|---|---|
| [`port-security-start.pkt`](../../4-network-services-and-security/43-port-security/port-security-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`port-security-solution.pkt`](../../4-network-services-and-security/43-port-security/port-security-solution.pkt) | O laboratório pronto |
| [`port-security-broken.pkt`](../../4-network-services-and-security/43-port-security/port-security-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20switch%20port%20security.%20One%202960%20switch%20SW1%2C%20one%20hub%20HUB1%2C%20one%20server%20SRV1%20and%20four%20PCs%20PC1%2C%20PC2%2C%20PC3%20and%20PC4.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20HUB1%20port%200%20to%20SW1%20F0%2F3%2C%20PC3%20on%20HUB1%20port%201%2C%20PC4%20on%20HUB1%20port%202%20and%20SRV1%20on%20SW1%20F0%2F24.%20One%20LAN%20in%20VLAN%201%2C%20192.168.1.0%2F24%3A%20PC1%20is%20.11%2C%20PC2%20.12%2C%20PC3%20.13%2C%20PC4%20.14%20and%20SRV1%20.10%2C%20with%20no%20gateway.%20SW1%20F0%2F1%2C%20F0%2F2%20and%20F0%2F3%20are%20access%20ports%20with%20port%20security%20on%20and%20sticky%20MAC%20learning%3A%20F0%2F1%20maximum%201%20with%20violation%20shutdown%2C%20F0%2F2%20maximum%201%20with%20violation%20restrict%2C%20F0%2F3%20maximum%202%20with%20violation%20protect.%20Leave%20every%20sticky%20MAC%20address%20to%20be%20learned%2C%20write%20none%20in%20the%20config.%20F0%2F24%20is%20an%20access%20port%20without%20port%20security.%20Every%20PC%20pings%20SRV1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=43-port-security-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |
| PC4 | PC-PT | PC |
| HUB1 | Hub-PT | Hub |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN 192.168.1.0/24, sem gateway: SRV1 .10, PC1 .11, PC2 .12, PC3 .13 e PC4 .14.
2. No SW1 F0/1, F0/2 e F0/3, `switchport mode access`, depois `switchport port-security` e `switchport port-security mac-address sticky`.
3. F0/1: `switchport port-security maximum 1` e `switchport port-security violation shutdown`.
4. F0/2: `switchport port-security maximum 1` e `switchport port-security violation restrict`.
5. A F0/3 leva ao HUB1 com dois PCs: `switchport port-security maximum 2` e `switchport port-security violation protect`.
6. Pingue o SRV1 de cada PC para o SW1 aprender os quatro endereços.

## Confira seu trabalho

1. Em cada PC, Desktop > Command Prompt: `ping 192.168.1.10`. Depois no SW1: `show port-security`. Respostas nos quatro PCs. Fa0/1 1 de 1 com Shutdown, Fa0/2 1 de 1 com Restrict, Fa0/3 2 de 2 com Protect.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/43-port-security/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/43-port-security/images/check-1b.png)

2. No SW1: `show port-security address`. Quatro endereços SecureSticky: um na Fa0/1, um na Fa0/2 e dois na Fa0/3.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/43-port-security/images/check-2.png)

3. No PC1, Config > FastEthernet0, mude o último dígito do endereço MAC e pingue 192.168.1.10. No SW1: `show port-security interface f0/1`. O ping falha e a Fa0/1 está em Secure-shutdown com um contador de violações de 1.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/43-port-security/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/43-port-security/images/check-3b.png)

## Pegadinhas comuns da prova

- As outras linhas `switchport port-security` não fazem nada até existir o `switchport port-security` sozinho.
- Shutdown desativa a porta. Restrict descarta os quadros e conta. Protect descarta e não conta nada.

<details>
<summary>Dicas</summary>

- A porta precisa ser de acesso antes de o SW1 aceitar o port security.
- Um hub passa todos os endereços MAC que tem atrás para uma só porta do switch.
- Para recuperar a Fa0/1, restaure o endereço MAC e depois `shutdown` e `no shutdown` na porta.

</details>

<details>
<summary>Configurações completas da solução</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
!
interface FastEthernet0/3
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect
 switchport port-security mac-address sticky
!
interface FastEthernet0/24
 switchport mode access
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** `show port-security` no SW1 não mostra a Fa0/1, embora as linhas sticky e maximum estejam na configuração. **Correção:** No SW1 F0/1, `switchport port-security`.

   ![Sintoma 1](../../4-network-services-and-security/43-port-security/images/fault-1.png)

2. **Sintoma:** O PC2 não pinga o SRV1, e o contador de violações do `show port-security interface f0/2` sobe a cada tentativa. **Correção:** No SW1 F0/2, `no switchport port-security mac-address 0001.0001.0001` e `switchport port-security mac-address sticky`.

   ![Sintoma 2](../../4-network-services-and-security/43-port-security/images/fault-2.png)

   ![Sintoma 2](../../4-network-services-and-security/43-port-security/images/fault-2b.png)

3. **Sintoma:** Só um entre PC3 e PC4 pinga o SRV1. `show port-security` dá à Fa0/3 um máximo de 1. **Correção:** No SW1 F0/3, `switchport port-security maximum 2`.

   ![Sintoma 3](../../4-network-services-and-security/43-port-security/images/fault-3.png)

   ![Sintoma 3](../../4-network-services-and-security/43-port-security/images/fault-3b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../42-acl-estendida/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../44-dhcp-snooping-servidor-intruso/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20switch%20port%20security.%20One%202960%20switch%20SW1%2C%20one%20hub%20HUB1%2C%20one%20server%20SRV1%20and%20four%20PCs%20PC1%2C%20PC2%2C%20PC3%20and%20PC4.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20HUB1%20port%200%20to%20SW1%20F0%2F3%2C%20PC3%20on%20HUB1%20port%201%2C%20PC4%20on%20HUB1%20port%202%20and%20SRV1%20on%20SW1%20F0%2F24.%20One%20LAN%20in%20VLAN%201%2C%20192.168.1.0%2F24%3A%20PC1%20is%20.11%2C%20PC2%20.12%2C%20PC3%20.13%2C%20PC4%20.14%20and%20SRV1%20.10%2C%20with%20no%20gateway.%20SW1%20F0%2F1%2C%20F0%2F2%20and%20F0%2F3%20are%20access%20ports%20with%20port%20security%20on%20and%20sticky%20MAC%20learning%3A%20F0%2F1%20maximum%201%20with%20violation%20shutdown%2C%20F0%2F2%20maximum%201%20with%20violation%20restrict%2C%20F0%2F3%20maximum%202%20with%20violation%20protect.%20Leave%20every%20sticky%20MAC%20address%20to%20be%20learned%2C%20write%20none%20in%20the%20config.%20F0%2F24%20is%20an%20access%20port%20without%20port%20security.%20Every%20PC%20pings%20SRV1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=43-port-security-bottom).
