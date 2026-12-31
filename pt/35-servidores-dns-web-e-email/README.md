# 35. Servidores DNS, web e email: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/35-dns-web-email-servers/) · [Español](../../es/35-servidores-dns-web-y-correo/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SW2, SRV-DNS, SRV-MAIL, SRV-WEB, PC1, PC2, PC3](../../4-network-services-and-security/35-dns-web-email-servers/images/topology.png)

Três servidores na sua própria LAN dão a três PCs resolução de nomes, uma página web e email, por meio de um roteador.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 4.4 (Problemas de registros DNS).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.3 (DHCP e DNS).

## O que você aprende

- Adicionar registros DNS e seguir uma consulta com `nslookup`
- Servir uma página web e abri-la pelo nome
- Configurar um servidor de email, duas caixas e dois clientes

## Download

| Arquivo | O que é |
|---|---|
| [`dns-web-email-servers-start.pkt`](../../4-network-services-and-security/35-dns-web-email-servers/dns-web-email-servers-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`dns-web-email-servers-solution.pkt`](../../4-network-services-and-security/35-dns-web-email-servers/dns-web-email-servers-solution.pkt) | O laboratório pronto |
| [`dns-web-email-servers-broken.pkt`](../../4-network-services-and-security/35-dns-web-email-servers/dns-web-email-servers-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DNS%2C%20web%20and%20email%20servers.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20and%20three%20servers.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20F0%2F2%20and%20PC3%20on%20F0%2F3.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20SRV-DNS%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%20and%20SRV-MAIL%20on%20F0%2F3.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20PC1%2C%20PC2%20and%20PC3%20are%20192.168.1.11%2C%20192.168.1.12%20and%20192.168.1.13%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.2.%20R1%20G0%2F1%20is%20192.168.2.1%2F24%20and%20SRV-DNS%20is%20192.168.2.2%2C%20SRV-WEB%20192.168.2.3%20and%20SRV-MAIL%20192.168.2.4%2C%20each%20with%20the%20gateway%20192.168.2.1.%20SRV-DNS%20has%20the%20A%20records%20www.netlab.com%20for%20192.168.2.3%20and%20mail.netlab.com%20for%20192.168.2.4.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20netlab.com.%20SRV-MAIL%20has%20the%20mail%20domain%20netlab.com%20with%20the%20users%20user1%20%28password%20pass1%29%20and%20user2%20%28password%20pass2%29.%20Email%20is%20set%20up%20for%20user1%20on%20PC1%20and%20for%20user2%20on%20PC2%2C%20both%20on%20the%20mail%20server%20192.168.2.4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=35-dns-web-email-servers-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV-DNS | Server-PT | Server |
| SRV-MAIL | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| PC3 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No R1, G0/0 192.168.1.1/24 e G0/1 192.168.2.1/24, as duas ativas.
2. Dê ao PC1, PC2 e PC3 192.168.1.11, .12 e .13, gateway 192.168.1.1, servidor DNS 192.168.2.2. Dê ao SRV-DNS 192.168.2.2, ao SRV-WEB 192.168.2.3 e ao SRV-MAIL 192.168.2.4, gateway 192.168.2.1.
3. No SRV-DNS, Services > DNS, coloque o serviço em On e adicione os registros A www.netlab.com com 192.168.2.3 e mail.netlab.com com 192.168.2.4.
4. No SRV-WEB, Services > HTTP, edite o index.html para dizer Welcome to netlab.com.
5. No SRV-MAIL, Services > EMAIL, defina o domínio netlab.com e adicione user1 (senha pass1) e user2 (senha pass2).
6. No PC1, Desktop > Email, configure o user1 com 192.168.2.4 como servidor de entrada e de saída. Faça o mesmo para o user2 no PC2.

## Confira seu trabalho

1. No PC3, Desktop > Web Browser: `www.netlab.com`. A página Welcome to netlab.com.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/35-dns-web-email-servers/images/check-1.png)

2. No PC3, Command Prompt: `nslookup www.netlab.com`. O servidor 192.168.2.2 responde com 192.168.2.3.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/35-dns-web-email-servers/images/check-2.png)

3. No PC1, Desktop > Email, Compose: envie uma mensagem para o user2 no domínio netlab.com. No PC2, Desktop > Email, Receive. O PC1 informa que o envio funcionou, e a mensagem do user1 está na caixa de entrada do PC2.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/35-dns-web-email-servers/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/35-dns-web-email-servers/images/check-3b.png)

## Pegadinhas comuns da prova

- O DNS só transforma o nome em um endereço. A página web continua vindo do SRV-WEB.
- O SMTP envia o email e o POP3 o busca. O Packet Tracer os mostra como servidor de saída e de entrada.

<details>
<summary>Dicas</summary>

- Teste o endereço IP do servidor quando um nome falhar: se funcionar, olhe o DNS.
- Um endereço de email é o nome do usuário mais o domínio definido no servidor de email.
- Servidores também precisam de gateway, ou as respostas deles nunca saem da LAN.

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
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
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

1. **Sintoma:** No PC1, `www.netlab.com` não abre, mas `http://192.168.2.3` abre. `nslookup www.netlab.com` responde 192.168.2.30. **Correção:** No SRV-DNS, mude o registro A de www.netlab.com para 192.168.2.3.

   ![Sintoma 1](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-1.png)

   ![Sintoma 1](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-1b.png)

   ![Sintoma 1](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-1c.png)

2. **Sintoma:** No PC3, `nslookup www.netlab.com` termina com DNS request timed out, e o PC1 recebe resposta. A mesma saída cita o servidor que ele consultou, 192.168.2.3. **Correção:** No PC3, coloque o servidor DNS 192.168.2.2.

   ![Sintoma 2](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-2.png)

3. **Sintoma:** O PC1 não consegue enviar email (Connection timeout) nem pingar 192.168.2.4, e o R1 pinga. O `ipconfig` do SRV-MAIL mostra o gateway 192.168.2.254. **Correção:** No SRV-MAIL, coloque o gateway 192.168.2.1.

   ![Sintoma 3](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-3.png)

   ![Sintoma 3](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-3b.png)

   ![Sintoma 3](../../4-network-services-and-security/35-dns-web-email-servers/images/fault-3c.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../31-pat-overload-rotas-estaticas/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../55-registros-dns-a-aaaa-cname/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20DNS%2C%20web%20and%20email%20servers.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20three%20PCs%20and%20three%20servers.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20with%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20F0%2F2%20and%20PC3%20on%20F0%2F3.%20R1%20G0%2F1%20to%20SW2%20G0%2F1%2C%20with%20SRV-DNS%20on%20SW2%20F0%2F1%2C%20SRV-WEB%20on%20F0%2F2%20and%20SRV-MAIL%20on%20F0%2F3.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20PC1%2C%20PC2%20and%20PC3%20are%20192.168.1.11%2C%20192.168.1.12%20and%20192.168.1.13%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.2.%20R1%20G0%2F1%20is%20192.168.2.1%2F24%20and%20SRV-DNS%20is%20192.168.2.2%2C%20SRV-WEB%20192.168.2.3%20and%20SRV-MAIL%20192.168.2.4%2C%20each%20with%20the%20gateway%20192.168.2.1.%20SRV-DNS%20has%20the%20A%20records%20www.netlab.com%20for%20192.168.2.3%20and%20mail.netlab.com%20for%20192.168.2.4.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20netlab.com.%20SRV-MAIL%20has%20the%20mail%20domain%20netlab.com%20with%20the%20users%20user1%20%28password%20pass1%29%20and%20user2%20%28password%20pass2%29.%20Email%20is%20set%20up%20for%20user1%20on%20PC1%20and%20for%20user2%20on%20PC2%2C%20both%20on%20the%20mail%20server%20192.168.2.4.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=35-dns-web-email-servers-bottom).
