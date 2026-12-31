# 39. Projeto: uma farm de servidores com DHCP, DNS, web, FTP e email: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/) · [Español](../../es/39-proyecto-granja-de-servidores-dhcp-dns-web-ftp-correo/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW-A, SW-B, SW-SRV, SRV-DHCP, SRV-DNS, SRV-FTP, SRV-MAIL, SRV-WEB, PC-A1, PC-A2, PC-B1, PC-B2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/topology.png)

Duas LANs de usuários recebem tudo de uma terceira: cinco servidores para DHCP, DNS, web, FTP e email, ligados por um roteador que faz o relay DHCP e salva a própria configuração por FTP.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐ · **Tempo:** uns 60 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor e relay), 4.4 (Problemas de registros DNS).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.3 (DHCP e DNS), 4.6 (Cliente e relay DHCP), 4.9 (TFTP e FTP).

## O que você aprende

- Juntar numa só rede os serviços da seção
- Dar DHCP a duas LANs por meio de um relay
- Levar uma falha ao serviço certo: endereço, nome, rota ou servidor

## Download

| Arquivo | O que é |
|---|---|
| [`project-server-farm-dhcp-dns-web-ftp-email-start.pkt`](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/project-server-farm-dhcp-dns-web-ftp-email-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`project-server-farm-dhcp-dns-web-ftp-email-solution.pkt`](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/project-server-farm-dhcp-dns-web-ftp-email-solution.pkt) | O laboratório pronto |
| [`project-server-farm-dhcp-dns-web-ftp-email-broken.pkt`](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/project-server-farm-dhcp-dns-web-ftp-email-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20server%20farm%20project%20with%20DHCP%2C%20DNS%2C%20web%2C%20FTP%20and%20email.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW-A%2C%20SW-B%20and%20SW-SRV%2C%20four%20PCs%20and%20five%20servers.%20R1%20G0%2F0%20to%20SW-A%20G0%2F1%2C%20with%20PC-A1%20on%20SW-A%20F0%2F1%20and%20PC-A2%20on%20F0%2F2.%20R1%20G0%2F1%20to%20SW-B%20G0%2F1%2C%20with%20PC-B1%20on%20SW-B%20F0%2F1%20and%20PC-B2%20on%20F0%2F2.%20R1%20G0%2F2%20to%20SW-SRV%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW-SRV%20F0%2F1%2C%20SRV-DNS%20on%20F0%2F2%2C%20SRV-WEB%20on%20F0%2F3%2C%20SRV-FTP%20on%20F0%2F4%20and%20SRV-MAIL%20on%20F0%2F5.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%2C%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20R1%20G0%2F2%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%2C%20SRV-DNS%20192.168.100.11%2C%20SRV-WEB%20192.168.100.12%2C%20SRV-FTP%20192.168.100.13%20and%20SRV-MAIL%20192.168.100.14%2C%20each%20with%20the%20gateway%20192.168.100.1%20and%20the%20DNS%20server%20192.168.100.11.%20SRV-DHCP%20has%20pool%20LANA%20for%20192.168.10.0%2F24%20%28gateway%20192.168.10.1%2C%20first%20address%20192.168.10.11%2C%2050%20users%29%20and%20pool%20LANB%20for%20192.168.20.0%2F24%20%28gateway%20192.168.20.1%2C%20first%20address%20192.168.20.11%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%20192.168.100.11.%20R1%20G0%2F0%20and%20G0%2F1%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20four%20PCs%20use%20DHCP.%20SRV-DNS%20has%20the%20A%20records%20www.farm.lab%20for%20192.168.100.12%2C%20ftp.farm.lab%20for%20192.168.100.13%20and%20mail.farm.lab%20for%20192.168.100.14.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20the%20server%20farm.%20SRV-FTP%20has%20the%20user%20student%2C%20password%20student123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20student%20and%20ip%20ftp%20password%20student123.%20SRV-MAIL%20has%20the%20mail%20domain%20farm.lab%20with%20the%20users%20alice%20%28password%20alice123%29%20and%20bob%20%28password%20bob123%29.%20Email%20is%20set%20up%20for%20alice%20on%20PC-A1%20and%20for%20bob%20on%20PC-B1%2C%20both%20on%20the%20mail%20server%20192.168.100.14.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=39-project-server-farm-dhcp-dns-web-ftp-email-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW-A | 2960-24TT | Switch |
| SW-B | 2960-24TT | Switch |
| SW-SRV | 2960-24TT | Switch |
| SRV-DHCP | Server-PT | Server |
| SRV-DNS | Server-PT | Server |
| SRV-FTP | Server-PT | Server |
| SRV-MAIL | Server-PT | Server |
| SRV-WEB | Server-PT | Server |
| PC-A1 | PC-PT | PC |
| PC-A2 | PC-PT | PC |
| PC-B1 | PC-PT | PC |
| PC-B2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece o R1: G0/0 192.168.10.1/24, G0/1 192.168.20.1/24 e G0/2 192.168.100.1/24. Enderece os servidores: SRV-DHCP 192.168.100.10, SRV-DNS .11, SRV-WEB .12, SRV-FTP .13 e SRV-MAIL .14, cada um com o gateway 192.168.100.1 e o servidor DNS 192.168.100.11.
2. No SRV-DHCP, coloque o DHCP em On e adicione o pool LANA (gateway 192.168.10.1, início 192.168.10.11) e o pool LANB (gateway 192.168.20.1, início 192.168.20.11), os dois com a máscara 255.255.255.0, o servidor DNS 192.168.100.11 e 50 usuários. Na G0/0 e na G0/1 do R1, `ip helper-address 192.168.100.10`. Coloque os quatro PCs em DHCP.
3. No SRV-DNS, coloque o DNS em On e adicione os registros A www.farm.lab com 192.168.100.12, ftp.farm.lab com 192.168.100.13 e mail.farm.lab com 192.168.100.14. No SRV-WEB, faça o index.html dizer Welcome to the server farm.
4. No SRV-FTP, adicione o usuário student com a senha student123 e as cinco permissões. No R1, `ip ftp username student` e `ip ftp password student123`.
5. No SRV-MAIL, defina o domínio farm.lab e adicione alice (senha alice123) e bob (senha bob123). Configure o email da alice no PC-A1 e o do bob no PC-B1, com 192.168.100.14 como os dois servidores.

## Confira seu trabalho

1. No PC-B1, Desktop > Command Prompt: `ipconfig /all`. Depois Desktop > Web Browser: `www.farm.lab`. Um endereço 192.168.20.x do .11 em diante com o servidor DNS 192.168.100.11, e a página Welcome to the server farm.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-1b.png)

2. No R1: `copy running-config ftp:`, host 192.168.100.13, nome de arquivo R1-confg. No SRV-FTP, Services > FTP. A cópia termina com OK, e R1-confg está na lista de arquivos do SRV-FTP.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-2.png)

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-2b.png)

3. No PC-A1, Desktop > Email, Compose: envie uma mensagem para bob no domínio farm.lab. No PC-B1, Desktop > Email, Receive. A mensagem da alice está na caixa de entrada do bob no PC-B1.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/check-3b.png)

## Pegadinhas comuns da prova

- O servidor DNS que um PC usa vem do pool DHCP, então um pool errado quebra os nomes de uma LAN inteira.
- Um servidor com o gateway errado ainda responde na própria LAN. Teste a partir de outra.

<details>
<summary>Dicas</summary>

- Monte na ordem em que um PC precisa: endereço, depois nome, depois serviço.
- As duas LANs de usuários precisam do helper. A LAN dos servidores não.
- Teste cada servidor primeiro pelo endereço IP e depois pelo nome.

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
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.100.10
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.100.10
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.100.1 255.255.255.0
 no shutdown
!
ip ftp username student
ip ftp password student123
!
end
```

**SW-A**

```
hostname SW-A
!
end
```

**SW-B**

```
hostname SW-B
!
end
```

**SW-SRV**

```
hostname SW-SRV
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC-B1 e o PC-B2 não recebem um endereço 192.168.20.x, e o PC-A1 e o PC-A2 têm o deles. `show ip interface g0/1` no R1 diz Helper address is 192.168.100.11. **Correção:** Na G0/1 do R1, `no ip helper-address 192.168.100.11` e `ip helper-address 192.168.100.10`.

   ![Sintoma 1](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-1.png)

   ![Sintoma 1](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-1b.png)

2. **Sintoma:** No PC-A1, `www.farm.lab` não abre, mas `http://192.168.100.12` abre. `nslookup www.farm.lab` responde 192.168.100.21. **Correção:** No SRV-DNS, mude o registro A de www.farm.lab para 192.168.100.12.

   ![Sintoma 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-2.png)

   ![Sintoma 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-2b.png)

   ![Sintoma 2](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-2c.png)

3. **Sintoma:** O PC-A1 não consegue pingar 192.168.100.13, e o R1 consegue. O `ipconfig` do SRV-FTP mostra o gateway 192.168.100.254. **Correção:** No SRV-FTP, coloque o gateway 192.168.100.1.

   ![Sintoma 3](../../4-network-services-and-security/39-project-server-farm-dhcp-dns-web-ftp-email/images/fault-3.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../47-vpn-ipsec-site-a-site/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../49-projeto-banco-matriz-e-agencias/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20server%20farm%20project%20with%20DHCP%2C%20DNS%2C%20web%2C%20FTP%20and%20email.%20One%202911%20router%20R1%2C%20three%202960%20switches%20SW-A%2C%20SW-B%20and%20SW-SRV%2C%20four%20PCs%20and%20five%20servers.%20R1%20G0%2F0%20to%20SW-A%20G0%2F1%2C%20with%20PC-A1%20on%20SW-A%20F0%2F1%20and%20PC-A2%20on%20F0%2F2.%20R1%20G0%2F1%20to%20SW-B%20G0%2F1%2C%20with%20PC-B1%20on%20SW-B%20F0%2F1%20and%20PC-B2%20on%20F0%2F2.%20R1%20G0%2F2%20to%20SW-SRV%20G0%2F1%2C%20with%20SRV-DHCP%20on%20SW-SRV%20F0%2F1%2C%20SRV-DNS%20on%20F0%2F2%2C%20SRV-WEB%20on%20F0%2F3%2C%20SRV-FTP%20on%20F0%2F4%20and%20SRV-MAIL%20on%20F0%2F5.%20R1%20G0%2F0%20is%20192.168.10.1%2F24%2C%20R1%20G0%2F1%20is%20192.168.20.1%2F24%20and%20R1%20G0%2F2%20is%20192.168.100.1%2F24.%20SRV-DHCP%20is%20192.168.100.10%2C%20SRV-DNS%20192.168.100.11%2C%20SRV-WEB%20192.168.100.12%2C%20SRV-FTP%20192.168.100.13%20and%20SRV-MAIL%20192.168.100.14%2C%20each%20with%20the%20gateway%20192.168.100.1%20and%20the%20DNS%20server%20192.168.100.11.%20SRV-DHCP%20has%20pool%20LANA%20for%20192.168.10.0%2F24%20%28gateway%20192.168.10.1%2C%20first%20address%20192.168.10.11%2C%2050%20users%29%20and%20pool%20LANB%20for%20192.168.20.0%2F24%20%28gateway%20192.168.20.1%2C%20first%20address%20192.168.20.11%2C%2050%20users%29%2C%20both%20with%20the%20DNS%20server%20192.168.100.11.%20R1%20G0%2F0%20and%20G0%2F1%20each%20have%20ip%20helper-address%20192.168.100.10.%20All%20four%20PCs%20use%20DHCP.%20SRV-DNS%20has%20the%20A%20records%20www.farm.lab%20for%20192.168.100.12%2C%20ftp.farm.lab%20for%20192.168.100.13%20and%20mail.farm.lab%20for%20192.168.100.14.%20SRV-WEB%20shows%20the%20page%20Welcome%20to%20the%20server%20farm.%20SRV-FTP%20has%20the%20user%20student%2C%20password%20student123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20student%20and%20ip%20ftp%20password%20student123.%20SRV-MAIL%20has%20the%20mail%20domain%20farm.lab%20with%20the%20users%20alice%20%28password%20alice123%29%20and%20bob%20%28password%20bob123%29.%20Email%20is%20set%20up%20for%20alice%20on%20PC-A1%20and%20for%20bob%20on%20PC-B1%2C%20both%20on%20the%20mail%20server%20192.168.100.14.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=39-project-server-farm-dhcp-dns-web-ftp-email-bottom).
