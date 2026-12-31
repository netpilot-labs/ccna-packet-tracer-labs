# 54. Backup da configuração com SCP: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/54-scp-config-backup-ios/) · [Español](../../es/54-respaldo-de-configuracion-con-scp/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, SW1, PC-ADMIN](../../4-network-services-and-security/54-scp-config-backup-ios/images/topology.png)

Um roteador guarda uma cópia da configuração de outro por SCP, o substituto criptografado dos backups por TFTP e FTP.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 4.1 (Usuários locais e AAA (TACACS+ e RADIUS)), 4.2 (Transferência segura de arquivos (SFTP e SCP)).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.8 (Acesso remoto SSH).

## O que você aprende

- Transformar um roteador em servidor SCP: SSH, um usuário local com privilégio 15 e `ip scp server enable`
- Enviar uma configuração com `copy running-config scp:`
- Separar um problema de SSH de um problema de SCP

## Download

| Arquivo | O que é |
|---|---|
| [`scp-config-backup-ios-start.pkt`](../../4-network-services-and-security/54-scp-config-backup-ios/scp-config-backup-ios-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`scp-config-backup-ios-solution.pkt`](../../4-network-services-and-security/54-scp-config-backup-ios/scp-config-backup-ios-solution.pkt) | O laboratório pronto |
| [`scp-config-backup-ios-broken.pkt`](../../4-network-services-and-security/54-scp-config-backup-ios/scp-config-backup-ios-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20a%20router%20configuration%20with%20SCP.%20Two%202911%20routers%2C%20one%202960%20switch%20and%20one%20PC%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC-ADMIN%20on%20SW1%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20the%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20with%20R1%20on%20.1%20and%20R2%20on%20.2%2C%20and%20PC-ADMIN%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1.%20R2%20has%20a%20static%20route%20to%20192.168.1.0%2F24%20through%2010.0.12.1.%20R2%20is%20the%20SCP%20server%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20aaa%20new-model%20with%20aaa%20authentication%20login%20default%20local%20and%20aaa%20authorization%20exec%20default%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20with%20login%20authentication%20CONSOLE%20on%20the%20console%20line%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20backup%20with%20privilege%2015%20and%20secret%20Backup123%2C%20ip%20scp%20server%20enable%2C%20and%20VTY%20lines%200%20to%204%20with%20transport%20input%20ssh.%20R1%20copies%20its%20running%20configuration%20to%20R2%20with%20copy%20running-config%20scp%3A.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=54-scp-config-backup-ios-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-16: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| PC-ADMIN | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. No R1, G0/0 192.168.1.1/24 e G0/1 10.0.12.1/30, as duas ativas. No R2, G0/1 10.0.12.2/30, ativa, com uma rota estática para 192.168.1.0/24 por 10.0.12.1.
2. Dê ao PC-ADMIN 192.168.1.10/24 com o gateway 192.168.1.1.
3. No R2, defina o domínio netlab.local, crie chaves RSA de 1024 bits e use SSH versão 2.
4. No R2, ative `aaa new-model` com autenticação de login local e autorização de exec local, e adicione o usuário backup com privilégio 15 e o secret Backup123. Dê ao console a própria lista, `aaa authentication login CONSOLE none` com `login authentication CONSOLE` em `line console 0`, para nunca ficar trancado fora do R2.
5. No R2, permita só SSH nas linhas VTY 0 a 4 e ative `ip scp server enable`.
6. No R1, `copy running-config scp:` para 10.0.12.2 com o usuário backup e o nome de arquivo R1-config. Depois procure o arquivo no R2 com `dir flash:`.

## Confira seu trabalho

1. No R2: `show ip ssh`. SSH Enabled, version 2.0.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/54-scp-config-backup-ios/images/check-1.png)

2. No R2: `show running-config | include scp`. A linha `ip scp server enable`.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/54-scp-config-backup-ios/images/check-2.png)

3. No R1: `copy running-config scp:`. Responda com o endereço 10.0.12.2, o usuário backup e o nome de arquivo R1-config (o Packet Tracer sugere R1-confg). O R2 responde e pede a senha.

   ![No Packet Tracer: Confira seu trabalho 3](../../4-network-services-and-security/54-scp-config-backup-ios/images/check-3.png)

## Pegadinhas comuns da prova

- O TFTP envia uma configuração sem login e sem criptografia. O FTP tem login, mas envia em texto claro. O SCP criptografa os dois.
- SFTP e SCP rodam sobre SSH na porta TCP 22, e são dois protocolos diferentes.

<details>
<summary>Dicas</summary>

- O SCP roda dentro do SSH: primeiro faça `ssh -l backup 10.0.12.2` funcionar a partir do R1.
- O usuário do SCP precisa de privilégio 15, ou a cópia é recusada depois de uma senha correta.
- `ip scp server enable` vai no roteador que recebe o arquivo, não no que envia.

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
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
ip domain-name netlab.local
ip ssh version 2
ip scp server enable
!
aaa new-model
aaa authentication login default local
aaa authentication login CONSOLE none
aaa authorization exec default local
!
username backup privilege 15 secret Backup123
!
interface GigabitEthernet0/1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
ip route 192.168.1.0 255.255.255.0 10.0.12.1
!
line con 0
 login authentication CONSOLE
!
line vty 0 4
 transport input ssh
!
end
```

**SW1**

```
hostname SW1
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** No R1, `ssh -l backup 10.0.12.2` é fechado na hora, e a cópia por SCP falha antes de pedir a senha. **Correção:** No R2, `line vty 0 4` e depois `transport input ssh`.

   ![Sintoma 1](../../4-network-services-and-security/54-scp-config-backup-ios/images/fault-1.png)

2. **Sintoma:** Depois dessa correção o R2 volta a pedir a senha, mas ainda não é servidor SCP: no R2, `show running-config | include scp` não mostra nada. **Correção:** No R2, `ip scp server enable`.

   ![Sintoma 2](../../4-network-services-and-security/54-scp-config-backup-ios/images/fault-2.png)

   ![Sintoma 2](../../4-network-services-and-security/54-scp-config-backup-ios/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../46-aaa-login-servidor-radius/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../30-nat-estatico-e-pool-nat/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20a%20router%20configuration%20with%20SCP.%20Two%202911%20routers%2C%20one%202960%20switch%20and%20one%20PC%3A%20R1%20G0%2F1%20to%20R2%20G0%2F1%2C%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20PC-ADMIN%20on%20SW1%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20the%20R1%20to%20R2%20link%20is%2010.0.12.0%2F30%20with%20R1%20on%20.1%20and%20R2%20on%20.2%2C%20and%20PC-ADMIN%20is%20192.168.1.10%20with%20the%20gateway%20192.168.1.1.%20R2%20has%20a%20static%20route%20to%20192.168.1.0%2F24%20through%2010.0.12.1.%20R2%20is%20the%20SCP%20server%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20aaa%20new-model%20with%20aaa%20authentication%20login%20default%20local%20and%20aaa%20authorization%20exec%20default%20local%2C%20aaa%20authentication%20login%20CONSOLE%20none%20with%20login%20authentication%20CONSOLE%20on%20the%20console%20line%20so%20the%20console%20asks%20for%20no%20login%2C%20the%20local%20user%20backup%20with%20privilege%2015%20and%20secret%20Backup123%2C%20ip%20scp%20server%20enable%2C%20and%20VTY%20lines%200%20to%204%20with%20transport%20input%20ssh.%20R1%20copies%20its%20running%20configuration%20to%20R2%20with%20copy%20running-config%20scp%3A.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=54-scp-config-backup-ios-bottom).
