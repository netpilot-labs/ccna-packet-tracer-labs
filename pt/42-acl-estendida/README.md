# 42. ACL estendida: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/42-extended-acl/) · [Español](../../es/42-acl-extendida/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SW2, SW3, SRV-FTP, SRV-WEB, PC1, PC2](../../4-network-services-and-security/42-extended-acl/images/topology.png)

Duas ACLs estendidas nomeadas em um roteador: a equipe perde só o FTP para um servidor e os visitantes ficam só com a página web.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 4.6 (Listas de controle de acesso IPv4).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 5.6 (Listas de controle de acesso).

## O que você aprende

- Filtrar por protocolo, origem, destino e porta
- Colocar uma ACL estendida perto da origem, na entrada
- Ordenar as linhas permit e deny para a exceção vir primeiro

## Download

| Arquivo | O que é |
|---|---|
| [`extended-acl-start.pkt`](../../4-network-services-and-security/42-extended-acl/extended-acl-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`extended-acl-solution.pkt`](../../4-network-services-and-security/42-extended-acl/extended-acl-solution.pkt) | O laboratório pronto |
| [`extended-acl-broken.pkt`](../../4-network-services-and-security/42-extended-acl/extended-acl-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20extended%20access%20lists.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20two%20PCs%20PC1%20and%20PC2%2C%20and%20two%20servers%20SRV-WEB%20and%20SRV-FTP.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%20and%20SW3%20G0%2F1%20to%20R1%20G0%2F2.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20SW3%20F0%2F1%20and%20SRV-FTP%20on%20SW3%20F0%2F2.%20Staff%20LAN%20192.168.10.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Guest%20LAN%20192.168.20.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC2%20at%20.11.%20Server%20LAN%20192.168.100.0%2F24%20with%20R1%20G0%2F2%20at%20.1%2C%20SRV-WEB%20at%20.10%20and%20SRV-FTP%20at%20.20.%20Each%20host%20uses%20R1%20as%20its%20gateway.%20SRV-WEB%20serves%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20web%20server.%20SRV-FTP%20has%20the%20FTP%20user%20student%20with%20password%20student123.%20Named%20extended%20access%20list%20STAFF-IN%2C%20inbound%20on%20R1%20G0%2F0%3A%20deny%20tcp%20192.168.10.0%200.0.0.255%20host%20192.168.100.20%20eq%20ftp%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20GUEST-IN%2C%20inbound%20on%20R1%20G0%2F1%3A%20permit%20tcp%20192.168.20.0%200.0.0.255%20host%20192.168.100.10%20eq%20www%2C%20then%20deny%20ip%20192.168.20.0%200.0.0.255%20192.168.100.0%200.0.0.255%2C%20then%20permit%20ip%20any%20any.%20So%20PC1%20reaches%20everything%20but%20FTP%20on%20SRV-FTP%2C%20and%20PC2%20reaches%20only%20the%20web%20page%20in%20the%20server%20LAN.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=42-extended-acl-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SW3 | 2960-24TT | Switch |
| SRV-FTP | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece as LANs, com o R1 em .1 em cada uma: equipe 192.168.10.0/24 (G0/0, PC1 .11), visitantes 192.168.20.0/24 (G0/1, PC2 .11), servidores 192.168.100.0/24 (G0/2, SRV-WEB .10, SRV-FTP .20). Cada host usa o R1 como gateway.
2. No SRV-WEB ligue o HTTP com uma página que diz Welcome to the web server. No SRV-FTP adicione o usuário FTP student, senha student123.
3. No R1, `ip access-list extended STAFF-IN`: `deny tcp 192.168.10.0 0.0.0.255 host 192.168.100.20 eq ftp`, depois `permit ip any any`. Na G0/0, `ip access-group STAFF-IN in`.
4. No R1, `ip access-list extended GUEST-IN`: `permit tcp 192.168.20.0 0.0.0.255 host 192.168.100.10 eq www`, `deny ip 192.168.20.0 0.0.0.255 192.168.100.0 0.0.0.255`, depois `permit ip any any`.
5. Na G0/1, `ip access-group GUEST-IN in`.

## Confira seu trabalho

1. No PC2, Desktop > Web Browser: `http://192.168.100.10`. Depois Command Prompt: `ping 192.168.100.10`. A página Welcome to the web server abre. O ping recebe Destination host unreachable de 192.168.20.1.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/42-extended-acl/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/42-extended-acl/images/check-1b.png)

2. No PC1, Command Prompt: `ping 192.168.100.20`, depois `ftp 192.168.100.20`. O ping recebe respostas. A conexão FTP esgota o tempo.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/42-extended-acl/images/check-2.png)

3. No R1: `show access-lists`. As duas listas em ordem, com ocorrências no permit `eq www`, no deny dos visitantes e no deny `eq ftp`.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/42-extended-acl/images/check-3.png)

## Pegadinhas comuns da prova

- Sem `permit ip any any` no fim, o `deny ip any any` oculto bloqueia todo o resto.
- Uma interface aceita uma ACL por direção e protocolo. Um segundo `ip access-group ... in` substitui o primeiro.

<details>
<summary>Dicas</summary>

- Um pedido web é TCP para a porta 80, `www`. O controle do FTP é TCP para a porta 21, `ftp`.
- O permit específico fica acima do deny amplo.
- Na entrada da interface LAN o pacote é descartado antes de o R1 roteá-lo.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip access-list extended STAFF-IN
 deny tcp 192.168.10.0 0.0.0.255 host 192.168.100.20 eq ftp
 permit ip any any
!
ip access-list extended GUEST-IN
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.100.10 eq www
 deny ip 192.168.20.0 0.0.0.255 192.168.100.0 0.0.0.255
 permit ip any any
!
interface GigabitEthernet0/0
 description Staff LAN
 ip address 192.168.10.1 255.255.255.0
 ip access-group STAFF-IN in
 no shutdown
!
interface GigabitEthernet0/1
 description Guest LAN
 ip address 192.168.20.1 255.255.255.0
 ip access-group GUEST-IN in
 no shutdown
!
interface GigabitEthernet0/2
 description Server LAN
 ip address 192.168.100.1 255.255.255.0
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
end
```

**SW2**

```
hostname SW2
!
interface FastEthernet0/1
 switchport mode access
!
end
```

**SW3**

```
hostname SW3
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

1. **Sintoma:** No PC1, `ftp 192.168.100.20` conecta e pede um usuário. `show access-lists` no R1 tem `eq www` na STAFF-IN. **Correção:** No R1, em `ip access-list extended STAFF-IN`, `no 10` e `10 deny tcp 192.168.10.0 0.0.0.255 host 192.168.100.20 eq ftp`.

   ![Sintoma 1](../../4-network-services-and-security/42-extended-acl/images/fault-1.png)

2. **Sintoma:** O PC2 pinga o SRV-WEB e o SRV-FTP. `show ip interface g0/1` no R1 mostra GUEST-IN como lista de saída (outgoing). **Correção:** No R1 G0/1, `no ip access-group GUEST-IN out` e `ip access-group GUEST-IN in`.

   ![Sintoma 2](../../4-network-services-and-security/42-extended-acl/images/fault-2.png)

   ![Sintoma 2](../../4-network-services-and-security/42-extended-acl/images/fault-2b.png)

3. **Sintoma:** Depois dessa correção o PC2 não abre http://192.168.100.10. `show access-lists` no R1 permite www para o host 192.168.100.11. **Correção:** No R1, em `ip access-list extended GUEST-IN`, `no 10` e `10 permit tcp 192.168.20.0 0.0.0.255 host 192.168.100.10 eq www`.

   ![Sintoma 3](../../4-network-services-and-security/42-extended-acl/images/fault-3.png)

   ![Sintoma 3](../../4-network-services-and-security/42-extended-acl/images/fault-3b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../41-acl-padrao/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../43-port-security-seguranca-de-portas/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20extended%20access%20lists.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW1%2C%20SW2%20and%20SW3%2C%20two%20PCs%20PC1%20and%20PC2%2C%20and%20two%20servers%20SRV-WEB%20and%20SRV-FTP.%20SW1%20G0%2F1%20to%20R1%20G0%2F0%2C%20SW2%20G0%2F1%20to%20R1%20G0%2F1%20and%20SW3%20G0%2F1%20to%20R1%20G0%2F2.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20SW3%20F0%2F1%20and%20SRV-FTP%20on%20SW3%20F0%2F2.%20Staff%20LAN%20192.168.10.0%2F24%20with%20R1%20G0%2F0%20at%20.1%20and%20PC1%20at%20.11.%20Guest%20LAN%20192.168.20.0%2F24%20with%20R1%20G0%2F1%20at%20.1%20and%20PC2%20at%20.11.%20Server%20LAN%20192.168.100.0%2F24%20with%20R1%20G0%2F2%20at%20.1%2C%20SRV-WEB%20at%20.10%20and%20SRV-FTP%20at%20.20.%20Each%20host%20uses%20R1%20as%20its%20gateway.%20SRV-WEB%20serves%20a%20web%20page%20with%20the%20text%20Welcome%20to%20the%20web%20server.%20SRV-FTP%20has%20the%20FTP%20user%20student%20with%20password%20student123.%20Named%20extended%20access%20list%20STAFF-IN%2C%20inbound%20on%20R1%20G0%2F0%3A%20deny%20tcp%20192.168.10.0%200.0.0.255%20host%20192.168.100.20%20eq%20ftp%2C%20then%20permit%20ip%20any%20any.%20Named%20extended%20access%20list%20GUEST-IN%2C%20inbound%20on%20R1%20G0%2F1%3A%20permit%20tcp%20192.168.20.0%200.0.0.255%20host%20192.168.100.10%20eq%20www%2C%20then%20deny%20ip%20192.168.20.0%200.0.0.255%20192.168.100.0%200.0.0.255%2C%20then%20permit%20ip%20any%20any.%20So%20PC1%20reaches%20everything%20but%20FTP%20on%20SRV-FTP%2C%20and%20PC2%20reaches%20only%20the%20web%20page%20in%20the%20server%20LAN.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=42-extended-acl-bottom).
