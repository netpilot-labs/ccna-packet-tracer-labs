# 55. Registros DNS: A, AAAA e CNAME, e as falhas que causam: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/) · [Español](../../es/55-registros-dns-a-aaaa-cname/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, SRV-DNS, SRV-WEB, PC1, PC2](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/topology.png)

Um servidor web responde por IPv4, por IPv6 e com um segundo nome, e três registros DNS tornam isso possível.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 4.4 (Problemas de registros DNS).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.3 (DHCP e DNS).

## O que você aprende

- Adicionar registros A, AAAA e CNAME em um servidor DNS
- Ver qual registro um PC usou pelo endereço que ele pinga
- Separar um registro errado de um servidor fora do ar

## Download

| Arquivo | O que é |
|---|---|
| [`dns-records-a-aaaa-cname-start.pkt`](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/dns-records-a-aaaa-cname-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`dns-records-a-aaaa-cname-solution.pkt`](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/dns-records-a-aaaa-cname-solution.pkt) | O laboratório pronto |
| [`dns-records-a-aaaa-cname-broken.pkt`](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/dns-records-a-aaaa-cname-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20DNS%20records.%20One%202960%20switch%20SW1%2C%20two%20servers%20and%20two%20PCs%3A%20SRV-DNS%20on%20SW1%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%2C%20PC1%20on%20F0%2F3%20and%20PC2%20on%20F0%2F4%2C%20all%20in%20VLAN%201%20on%20the%20same%20LAN%2C%20with%20no%20router%20and%20no%20default%20gateway.%20SRV-DNS%20is%20192.168.1.2%2F24%20and%202001%3Adb8%3Aa%3A%3A2%2F64.%20SRV-WEB%20is%20192.168.1.3%2F24%20and%202001%3Adb8%3Aa%3A%3A3%2F64.%20PC1%20uses%20IPv4%20only%3A%20192.168.1.10%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%20no%20IPv6%20address%20or%20IPv6%20DNS%20server.%20PC2%20uses%20IPv4%20and%20IPv6%3A%20192.168.1.11%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%202001%3Adb8%3Aa%3A%3A11%2F64%20with%20the%20IPv6%20DNS%20server%202001%3Adb8%3Aa%3A%3A2.%20SRV-DNS%20runs%20DNS%20with%20exactly%20three%20records%3A%20an%20A%20record%20web.lab.local%20for%20192.168.1.3%2C%20an%20AAAA%20record%20web.lab.local%20for%202001%3Adb8%3Aa%3A%3A3%2C%20and%20a%20CNAME%20record%20www.lab.local%20that%20points%20to%20web.lab.local.%20SRV-WEB%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Welcome%20to%20web.lab.local.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=55-dns-records-a-aaaa-cname-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-16: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SRV-DNS | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Dê ao SRV-DNS 192.168.1.2/24 e 2001:db8:a::2/64, e ao SRV-WEB 192.168.1.3/24 e 2001:db8:a::3/64. Não há roteador, então nenhum equipamento precisa de gateway.
2. Dê ao PC1 192.168.1.10/24 e o servidor DNS 192.168.1.2. Deixe a configuração IPv6 dele vazia.
3. Dê ao PC2 192.168.1.11/24 com o servidor DNS 192.168.1.2, e 2001:db8:a::11/64 com o servidor DNS IPv6 2001:db8:a::2.
4. No SRV-DNS, Services > DNS, coloque o serviço em On e adicione um registro A web.lab.local com 192.168.1.3 e um registro AAAA web.lab.local com 2001:db8:a::3.
5. Na mesma página, adicione um registro CNAME www.lab.local com o nome de host web.lab.local.
6. No SRV-WEB, Services > HTTP, edite o index.html para dizer Welcome to web.lab.local.

## Confira seu trabalho

1. No PC1, Command Prompt: `ping web.lab.local`. O PC1 pinga 192.168.1.3, o registro A, e recebe respostas.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/check-1.png)

2. No PC2, Command Prompt: `ping web.lab.local`. O mesmo nome, mas o PC2 pinga 2001:DB8:A::3, o registro AAAA, e recebe respostas.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/check-2.png)

3. No PC1, Command Prompt: `nslookup www.lab.local`. A resposta é o nome web.lab.local com o endereço 192.168.1.3: o alias levou ao nome real.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/check-3.png)

4. No PC1, Desktop > Web Browser: `http://www.lab.local`. A página Welcome to web.lab.local.

   ![No Packet Tracer: Confira seu trabalho 4](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/check-4.png)

## Pegadinhas comuns da prova

- A liga um nome a um endereço IPv4 e AAAA a um endereço IPv6. Um nome pode ter os dois, e cada um pode estar errado sozinho.
- Um CNAME aponta para um nome, nunca para um endereço.
- No Packet Tracer um PC com servidor DNS IPv6 não consegue pingar um alias, então teste www.lab.local a partir do PC1. Um PC real consegue.

<details>
<summary>Dicas</summary>

- Primeiro pingue o SRV-WEB pelo endereço. Se funcionar e o nome falhar, o erro está no registro, não no servidor.
- Leia o endereço na primeira linha do ping: é o que diz o registro DNS.
- Um alias só funciona se o nome para o qual ele aponta tiver o próprio registro.

</details>

<details>
<summary>Configurações completas da solução</summary>

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 1
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 1
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 1
!
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 1
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** No PC1, `ping web.lab.local` vai para 192.168.1.30 e não recebe resposta, enquanto `ping 192.168.1.3` funciona. **Correção:** No SRV-DNS, mude o registro A de web.lab.local para 192.168.1.3.

   ![Sintoma 1](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/fault-1.png)

2. **Sintoma:** No PC2, `ping web.lab.local` vai para 2001:DB8:A::30 e não recebe resposta, enquanto `ping 2001:db8:a::3` funciona. **Correção:** No SRV-DNS, mude o registro AAAA de web.lab.local para 2001:db8:a::3.

   ![Sintoma 2](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/fault-2.png)

3. **Sintoma:** No PC1, `ping www.lab.local` não encontra o host, mesmo depois que web.lab.local funciona. O registro CNAME no SRV-DNS aponta para wed.lab.local, que não tem registro. **Correção:** No SRV-DNS, aponte o registro CNAME www.lab.local para web.lab.local.

   ![Sintoma 3](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/fault-3.png)

   ![Sintoma 3](../../4-network-services-and-security/55-dns-records-a-aaaa-cname/images/fault-3b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../35-servidores-dns-web-e-email/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../41-acl-padrao/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20DNS%20records.%20One%202960%20switch%20SW1%2C%20two%20servers%20and%20two%20PCs%3A%20SRV-DNS%20on%20SW1%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%2C%20PC1%20on%20F0%2F3%20and%20PC2%20on%20F0%2F4%2C%20all%20in%20VLAN%201%20on%20the%20same%20LAN%2C%20with%20no%20router%20and%20no%20default%20gateway.%20SRV-DNS%20is%20192.168.1.2%2F24%20and%202001%3Adb8%3Aa%3A%3A2%2F64.%20SRV-WEB%20is%20192.168.1.3%2F24%20and%202001%3Adb8%3Aa%3A%3A3%2F64.%20PC1%20uses%20IPv4%20only%3A%20192.168.1.10%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%20no%20IPv6%20address%20or%20IPv6%20DNS%20server.%20PC2%20uses%20IPv4%20and%20IPv6%3A%20192.168.1.11%2F24%20with%20the%20DNS%20server%20192.168.1.2%2C%20and%202001%3Adb8%3Aa%3A%3A11%2F64%20with%20the%20IPv6%20DNS%20server%202001%3Adb8%3Aa%3A%3A2.%20SRV-DNS%20runs%20DNS%20with%20exactly%20three%20records%3A%20an%20A%20record%20web.lab.local%20for%20192.168.1.3%2C%20an%20AAAA%20record%20web.lab.local%20for%202001%3Adb8%3Aa%3A%3A3%2C%20and%20a%20CNAME%20record%20www.lab.local%20that%20points%20to%20web.lab.local.%20SRV-WEB%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Welcome%20to%20web.lab.local.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=55-dns-records-a-aaaa-cname-bottom).
