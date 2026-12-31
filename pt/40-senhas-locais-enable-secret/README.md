# 40. Acesso ao equipamento com senhas locais e enable secret: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/40-local-passwords-enable-secret/) · [Español](../../es/40-contrasenas-locales-enable-secret/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, PC1, PC2](../../4-network-services-and-security/40-local-passwords-enable-secret/images/topology.png)

Um roteador 2911 e um switch 2960 recebem as senhas que o equipamento guarda sozinho: o console, as linhas remotas, os usuários locais e o enable secret.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐ · **Tempo:** uns 20 minutos

**CCNA 200-301 v2.0:** 4.1 (Usuários locais e AAA (TACACS+ e RADIUS)).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 5.3 (Senhas locais).

## O que você aprende

- Proteger a linha de console e o modo privilegiado
- Dar a cada administrador um usuário local com `login local`
- Diferenciar um secret com hash de uma senha tipo 7 na configuração

## Download

| Arquivo | O que é |
|---|---|
| [`local-passwords-enable-secret-start.pkt`](../../4-network-services-and-security/40-local-passwords-enable-secret/local-passwords-enable-secret-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`local-passwords-enable-secret-solution.pkt`](../../4-network-services-and-security/40-local-passwords-enable-secret/local-passwords-enable-secret-solution.pkt) | O laboratório pronto |
| [`local-passwords-enable-secret-broken.pkt`](../../4-network-services-and-security/40-local-passwords-enable-secret/local-passwords-enable-secret-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20device%20access%20with%20local%20passwords.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20A%20console%20cable%20also%20runs%20from%20PC1%20RS%20232%20to%20R1%20Console.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20PC1%20192.168.1.11%20and%20PC2%20192.168.1.12%2C%20both%20with%20the%20gateway%20192.168.1.1.%20On%20R1%20and%20SW1%3A%20enable%20secret%20Enable123%2C%20service%20password-encryption%2C%20and%20a%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20On%20R1%20also%20two%20local%20users%2C%20admin%20with%20secret%20Admin123%20and%20helpdesk%20with%20secret%20Help123%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20local%20and%20transport%20input%20telnet.%20PC1%20opens%20R1%20over%20the%20console%20cable%20and%20PC2%20opens%20R1%20by%20Telnet.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=40-local-passwords-enable-secret-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-16: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN 192.168.1.0/24: R1 G0/0 .1, PC1 .11 e PC2 .12, os dois PCs com o gateway 192.168.1.1.
2. No R1 e no SW1: `enable secret Enable123` e `service password-encryption`.
3. No R1 e no SW1, na `line console 0`: `password Console123`, `login` e `exec-timeout 5 0`.
4. No R1: `username admin secret Admin123` e `username helpdesk secret Help123`.
5. No R1, na `line vty 0 4`: `login local` e `transport input telnet`. O Telnet deixa o laboratório curto: uma rede real usa SSH, como no laboratório 17.
6. Teste: no PC1, Desktop > Terminal, entre com Console123 e depois `enable` com Enable123. No PC2, `telnet 192.168.1.1` como helpdesk com Help123. No `show running-config`, compare os hashes `secret 5` com a linha `password 7`.

## Confira seu trabalho

1. No PC1, Desktop > Terminal, OK, e pressione Enter. O R1 mostra User Access Verification e pede a senha da linha antes de qualquer prompt.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/40-local-passwords-enable-secret/images/check-1.png)

2. No PC2, Desktop > Command Prompt: `telnet 192.168.1.1`. O R1 pede um usuário: o `login local` está funcionando.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/40-local-passwords-enable-secret/images/check-2.png)

## Pegadinhas comuns da prova

- Com `enable password` e `enable secret` juntos, o equipamento aceita só o secret.
- `service password-encryption` grava tipo 7, fácil de reverter. Os comandos `secret` guardam um hash.

<details>
<summary>Dicas</summary>

- A senha de uma linha não faz nada até a linha ter também `login`.
- `login` pede a senha da linha. `login local` pede um usuário da lista do próprio equipamento.
- O cabo de console do PC1 não leva IP: ele funciona antes de qualquer endereço.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
service password-encryption
enable secret Enable123
username admin secret Admin123
username helpdesk secret Help123
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
line con 0
 password Console123
 login
 exec-timeout 5 0
line vty 0 4
 login local
 transport input telnet
end
```

**SW1**

```
hostname SW1
service password-encryption
enable secret Enable123
line con 0
 password Console123
 login
 exec-timeout 5 0
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** No PC1, Desktop > Terminal abre o R1 em R1> sem pedir senha. **Correção:** No R1 `line console 0`, `login`.

   ![Sintoma 1](../../4-network-services-and-security/40-local-passwords-enable-secret/images/fault-1.png)

2. **Sintoma:** No mesmo terminal, `enable` vai para R1# sem pedir senha. **Correção:** No R1, `enable secret Enable123`.

   ![Sintoma 2](../../4-network-services-and-security/40-local-passwords-enable-secret/images/fault-2.png)

3. **Sintoma:** No PC2, `telnet 192.168.1.1` abre e o R1 fecha na hora, sem perguntar nada: Connection to 192.168.1.1 closed by foreign host. **Correção:** No R1 `line vty 0 4`, `login local`.

   ![Sintoma 3](../../4-network-services-and-security/40-local-passwords-enable-secret/images/fault-3.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../17-gerencia-de-equipamentos-console-telnet-ssh/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../46-aaa-login-servidor-radius/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20device%20access%20with%20local%20passwords.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%20and%20two%20PCs%20PC1%20and%20PC2.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC1%20on%20SW1%20F0%2F1%20and%20PC2%20on%20SW1%20F0%2F2.%20A%20console%20cable%20also%20runs%20from%20PC1%20RS%20232%20to%20R1%20Console.%20LAN%20192.168.1.0%2F24%3A%20R1%20G0%2F0%20is%20192.168.1.1%2C%20PC1%20192.168.1.11%20and%20PC2%20192.168.1.12%2C%20both%20with%20the%20gateway%20192.168.1.1.%20On%20R1%20and%20SW1%3A%20enable%20secret%20Enable123%2C%20service%20password-encryption%2C%20and%20a%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20On%20R1%20also%20two%20local%20users%2C%20admin%20with%20secret%20Admin123%20and%20helpdesk%20with%20secret%20Help123%2C%20and%20VTY%20lines%200%20to%204%20with%20login%20local%20and%20transport%20input%20telnet.%20PC1%20opens%20R1%20over%20the%20console%20cable%20and%20PC2%20opens%20R1%20by%20Telnet.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=40-local-passwords-enable-secret-bottom).
