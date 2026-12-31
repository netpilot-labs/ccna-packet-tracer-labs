# 46. AAA: login verificado por um servidor RADIUS: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/46-aaa-radius-server-login/) · [Español](../../es/46-aaa-login-servidor-radius/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, SW1, SRV-AAA, PC-ADMIN](../../4-network-services-and-security/46-aaa-radius-server-login/images/topology.png)

Dois roteadores 2911 perguntam a um servidor RADIUS quem pode entrar, e usam um usuário local só quando o servidor não responde.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 4.1 (Usuários locais e AAA (TACACS+ e RADIUS)).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.8 (Acesso de gerência), 5.8 (AAA).

## O que você aprende

- Ativar o AAA e apontar um roteador para um servidor RADIUS
- Criar listas de métodos de login com reserva local
- Comparar RADIUS e TACACS+ no login dos equipamentos

## Download

| Arquivo | O que é |
|---|---|
| [`aaa-radius-server-login-start.pkt`](../../4-network-services-and-security/46-aaa-radius-server-login/aaa-radius-server-login-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`aaa-radius-server-login-solution.pkt`](../../4-network-services-and-security/46-aaa-radius-server-login/aaa-radius-server-login-solution.pkt) | O laboratório pronto |
| [`aaa-radius-server-login-broken.pkt`](../../4-network-services-and-security/46-aaa-radius-server-login/aaa-radius-server-login-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20AAA%20logins%20checked%20by%20a%20RADIUS%20server.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20one%20server%20SRV-AAA%20and%20one%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW1%20G0%2F2%2C%20SRV-AAA%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20.1%2C%20R2%20G0%2F0%20is%20.2%2C%20SRV-AAA%20is%20.10%20and%20PC-ADMIN%20is%20.11%2C%20both%20hosts%20with%20the%20gateway%20192.168.1.1.%20SRV-AAA%20runs%20the%20AAA%20RADIUS%20service%20on%20port%201645%20with%20two%20clients%2C%20each%20given%20as%20IP%20address%2C%20key%20and%20name%20in%20that%20order%3A%20192.168.1.1%20Radius123%20R1%20and%20192.168.1.2%20Radius123%20R2.%20Its%20one%20user%20is%20netadmin%20with%20password%20Net12345.%20On%20R1%20and%20R2%3A%20aaa%20new-model%2C%20radius-server%20host%20192.168.1.10%20auth-port%201645%20key%20Radius123%2C%20aaa%20authentication%20login%20default%20group%20radius%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20localadmin%20with%20secret%20Local123%2C%20domain%20lab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20the%20console%20line%20with%20login%20authentication%20CONSOLE%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20authentication%20default%20and%20transport%20input%20ssh.%20PC-ADMIN%20logs%20in%20to%20R1%20and%20R2%20by%20SSH%20as%20netadmin.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=46-aaa-radius-server-login-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-16: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV-AAA | Server-PT | Server |
| PC-ADMIN | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN 192.168.1.0/24: R1 G0/0 .1, R2 G0/0 .2, SRV-AAA .10 e PC-ADMIN .11, os dois hosts com o gateway 192.168.1.1.
2. No SRV-AAA, Services > AAA: coloque em On, porta 1645. Adicione os clientes R1 (192.168.1.1) e R2 (192.168.1.2), tipo Radius, chave Radius123, e o usuário netadmin com senha Net12345.
3. No R1 e no R2: `username localadmin secret Local123`, `ip domain-name lab.local`, `crypto key generate rsa` com 1024 bits e `ip ssh version 2`.
4. No R1 e no R2: `aaa new-model` e `radius-server host 192.168.1.10 auth-port 1645 key Radius123`.
5. No R1 e no R2: `aaa authentication login default group radius local` e `aaa authentication login CONSOLE none`.
6. No R1 e no R2: `login authentication CONSOLE` na `line console 0`. Na `line vty 0 4`, `login authentication default` e `transport input ssh`.
7. Entre a partir do PC-ADMIN com `ssh -l netadmin 192.168.1.1` e Net12345. Depois coloque em Off o serviço AAA do SRV-AAA e entre como localadmin com Local123: só agora a lista local responde. Volte o AAA para On.

## Confira seu trabalho

1. No R1: `show running-config | include radius`. A lista de login padrão diz `group radius local`, e o servidor é 192.168.1.10. `show running-config | begin radius server` mostra também a porta 1645 e a chave Radius123.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/46-aaa-radius-server-login/images/check-1.png)

2. No PC-ADMIN, Desktop > Command Prompt: `ssh -l netadmin 192.168.1.1`. O R1 pede a senha, embora não tenha um usuário local netadmin.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/46-aaa-radius-server-login/images/check-2.png)

3. No modo Simulation, mostrando só RADIUS, pressione Enter nesse prompt de senha sem digitar nada. O R1 envia um pacote RADIUS ao SRV-AAA, e outro volta. Clique nele quando chegar ao R1: a camada 7 da aba OSI Model diz access reject, porque a senha estava vazia.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/46-aaa-radius-server-login/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/46-aaa-radius-server-login/images/check-3b.png)

## Pegadinhas comuns da prova

- `local` depois de `group radius` só é usado quando nenhum servidor responde, nunca quando o servidor diz não.
- O RADIUS usa UDP e cifra só a senha. O TACACS+ usa TCP 49, cifra o pacote inteiro e separa a autenticação da autorização.

<details>
<summary>Dicas</summary>

- Crie o usuário local antes do `aaa new-model`, para não ficar trancado do lado de fora.
- A chave precisa ser igual no roteador e na linha de cliente dele no servidor.
- O servidor conhece cada roteador pelo endereço IP.
- Aqui a lista do console é `none` para abrir o laboratório com facilidade. Um roteador real também pede login no console.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
ip domain-name lab.local
username localadmin secret Local123
aaa new-model
radius-server host 192.168.1.10 auth-port 1645 key Radius123
aaa authentication login default group radius local
aaa authentication login CONSOLE none
ip ssh version 2
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
line con 0
 login authentication CONSOLE
line vty 0 4
 login authentication default
 transport input ssh
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
ip domain-name lab.local
username localadmin secret Local123
aaa new-model
radius-server host 192.168.1.10 auth-port 1645 key Radius123
aaa authentication login default group radius local
aaa authentication login CONSOLE none
ip ssh version 2
interface GigabitEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
line con 0
 login authentication CONSOLE
line vty 0 4
 login authentication default
 transport input ssh
```

**SW1**

```
hostname SW1
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** `show running-config | begin radius server` no R1 tem a chave Radius321, enquanto o SRV-AAA tem Radius123 para o R1. Com duas chaves diferentes, o netadmin não consegue entrar no R1. Testar com a senha vazia não mostra esta falha: ela também é recusada com a chave certa. **Correção:** No R1, `no radius-server host 192.168.1.10` e depois `radius-server host 192.168.1.10 auth-port 1645 key Radius123`.

   ![Sintoma 1](../../4-network-services-and-security/46-aaa-radius-server-login/images/fault-1.png)

2. **Sintoma:** `show running-config | include radius` no R2 aponta para 192.168.1.100, e `ping 192.168.1.100` falha. Nenhum servidor responde ali, então o R2 só tem a lista local, e o netadmin não está nela. **Correção:** No R2, `no radius-server host 192.168.1.100` e depois `radius-server host 192.168.1.10 auth-port 1645 key Radius123`.

   ![Sintoma 2](../../4-network-services-and-security/46-aaa-radius-server-login/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../40-senhas-locais-enable-secret/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../54-backup-de-configuracao-com-scp/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20AAA%20logins%20checked%20by%20a%20RADIUS%20server.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20one%20server%20SRV-AAA%20and%20one%20PC%20PC-ADMIN.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20R2%20G0%2F0%20to%20SW1%20G0%2F2%2C%20SRV-AAA%20on%20SW1%20F0%2F1%20and%20PC-ADMIN%20on%20SW1%20F0%2F2.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20.1%2C%20R2%20G0%2F0%20is%20.2%2C%20SRV-AAA%20is%20.10%20and%20PC-ADMIN%20is%20.11%2C%20both%20hosts%20with%20the%20gateway%20192.168.1.1.%20SRV-AAA%20runs%20the%20AAA%20RADIUS%20service%20on%20port%201645%20with%20two%20clients%2C%20each%20given%20as%20IP%20address%2C%20key%20and%20name%20in%20that%20order%3A%20192.168.1.1%20Radius123%20R1%20and%20192.168.1.2%20Radius123%20R2.%20Its%20one%20user%20is%20netadmin%20with%20password%20Net12345.%20On%20R1%20and%20R2%3A%20aaa%20new-model%2C%20radius-server%20host%20192.168.1.10%20auth-port%201645%20key%20Radius123%2C%20aaa%20authentication%20login%20default%20group%20radius%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20localadmin%20with%20secret%20Local123%2C%20domain%20lab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20the%20console%20line%20with%20login%20authentication%20CONSOLE%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20authentication%20default%20and%20transport%20input%20ssh.%20PC-ADMIN%20logs%20in%20to%20R1%20and%20R2%20by%20SSH%20as%20netadmin.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=46-aaa-radius-server-login-bottom).
