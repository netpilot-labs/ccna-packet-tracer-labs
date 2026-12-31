# 17. Gerência de equipamentos: console, Telnet e SSH: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/) · [Español](../../es/17-gestion-de-equipos-consola-telnet-ssh/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, S1, PC-ADMIN](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/topology.png)

Um roteador 1941 e um switch 2960 gerenciados a partir de um PC de administração: senha no console, só SSH no roteador, Telnet e SSH no switch.

**Seção:** 4. Serviços de rede e segurança · **Nível:** ⭐ · **Tempo:** uns 30 minutos

**CCNA 200-301 v2.0:** 4.1 (Usuários locais e AAA (TACACS+ e RADIUS)).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.8 (Acesso de gerência), 4.8 (Acesso remoto SSH).

## O que você aprende

- Proteger a linha de console com senha e tempo limite
- Configurar SSH versão 2 com um usuário local e chaves RSA
- Escolher quais protocolos remotos cada equipamento aceita com `transport input`

## Download

| Arquivo | O que é |
|---|---|
| [`device-management-console-telnet-ssh-https-start.pkt`](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/device-management-console-telnet-ssh-https-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`device-management-console-telnet-ssh-https-solution.pkt`](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/device-management-console-telnet-ssh-https-solution.pkt) | O laboratório pronto |
| [`device-management-console-telnet-ssh-https-broken.pkt`](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/device-management-console-telnet-ssh-https-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20device%20management%20lab%20with%20console%2C%20Telnet%20and%20SSH.%20One%201941%20router%20R1%2C%20one%202960%20switch%20S1%20and%20one%20admin%20PC%20PC-ADMIN.%20R1%20G0%2F0%20%28192.168.99.1%2F24%29%20to%20S1%20G0%2F1%2C%20PC-ADMIN%20%28192.168.99.10%2C%20gateway%20192.168.99.1%29%20on%20S1%20F0%2F1%2C%20S1%20G0%2F1%20and%20F0%2F1%20in%20VLAN%2099%20MGMT%2C%20S1%20interface%20Vlan99%20192.168.99.2%20with%20ip%20default-gateway%20192.168.99.1.%20On%20both%20devices%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20local%20user%20admin%20secret%20Admin123%2C%20enable%20secret%20Enable123%2C%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20R1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20ssh%20only.%20S1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20telnet%20ssh.%20PC-ADMIN%20reaches%20R1%20by%20SSH%20and%20S1%20by%20Telnet%20and%20SSH.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=17-device-management-console-telnet-ssh-https-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| S1 | 2960-24TT | Switch |
| PC-ADMIN | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Coloque S1 G0/1 e F0/1 na VLAN 99 MGMT. Dê à interface Vlan99 do S1 192.168.99.2 e `ip default-gateway 192.168.99.1`, ao R1 G0/0 192.168.99.1 e ao PC-ADMIN 192.168.99.10/24 com gateway 192.168.99.1.
2. Nos dois equipamentos: `ip domain-name netlab.local`, `crypto key generate rsa` com 1024 bits e `ip ssh version 2`.
3. Nos dois equipamentos: `username admin secret Admin123` e `enable secret Enable123`.
4. Na linha de console: `password Console123`, `login` e `exec-timeout 5 0`.
5. Nas linhas VTY do R1: `login local` e `transport input ssh`. Nas do S1: `login local` e `transport input telnet ssh`.
6. Do PC-ADMIN, entre no R1 por SSH e no S1 por Telnet e por SSH.

## Confira seu trabalho

1. No PC-ADMIN, Desktop > Command Prompt: `telnet 192.168.99.1` e depois `telnet 192.168.99.2`. O R1 fecha a conexão Telnet. O S1 pede um usuário.

   ![No Packet Tracer: Confira seu trabalho 1](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/check-1.png)

2. No PC-ADMIN: `ssh -l admin 192.168.99.1`. O R1 responde por SSH e pede a senha.

   ![No Packet Tracer: Confira seu trabalho 2](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/check-2.png)

## Pegadinhas comuns da prova

- `login` usa a senha da linha, `login local` usa os usuários. Uma linha VTY com `login` e sem senha recusa todo mundo.
- SSH versão 2 precisa de uma chave de pelo menos 768 bits.

<details>
<summary>Dicas</summary>

- `crypto key generate rsa` precisa antes de um hostname e de um nome de domínio.
- SSH a partir de um PC no Packet Tracer é `ssh -l <usuário> <endereço>`.
- O switch precisa da interface Vlan99 ativa e na mesma VLAN do PC para ser alcançado.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c1900 technology-package securityk9
!
hostname R1
enable secret Enable123
ip domain-name netlab.local
username admin secret Admin123
ip ssh version 2
interface GigabitEthernet0/0
 ip address 192.168.99.1 255.255.255.0
 no shutdown
line con 0
 password Console123
 login
 exec-timeout 5 0
line vty 0 4
 login local
 transport input ssh
```

**S1**

```
hostname S1
enable secret Enable123
ip domain-name netlab.local
username admin secret Admin123
ip ssh version 2
vlan 99
 name MGMT
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 99
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 99
interface Vlan99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.99.1
line con 0
 password Console123
 login
 exec-timeout 5 0
line vty 0 4
 login local
 transport input telnet ssh
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** `ssh -l admin 192.168.99.1` do PC-ADMIN é recusado, enquanto `telnet 192.168.99.1` pede um usuário. **Correção:** No R1 `line vty 0 4`, `transport input ssh` (estava telnet).

   ![Sintoma 1](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/fault-1.png)

2. **Sintoma:** O PC-ADMIN não pinga 192.168.99.2 nem entra no S1, mas pinga o R1. **Correção:** No S1 interface Vlan99, `no shutdown`.

   ![Sintoma 2](../../4-network-services-and-security/17-device-management-console-telnet-ssh-https/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../29-projeto-tres-sites-ospf-nat-acl-ssh/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../40-senhas-locais-enable-secret/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20device%20management%20lab%20with%20console%2C%20Telnet%20and%20SSH.%20One%201941%20router%20R1%2C%20one%202960%20switch%20S1%20and%20one%20admin%20PC%20PC-ADMIN.%20R1%20G0%2F0%20%28192.168.99.1%2F24%29%20to%20S1%20G0%2F1%2C%20PC-ADMIN%20%28192.168.99.10%2C%20gateway%20192.168.99.1%29%20on%20S1%20F0%2F1%2C%20S1%20G0%2F1%20and%20F0%2F1%20in%20VLAN%2099%20MGMT%2C%20S1%20interface%20Vlan99%20192.168.99.2%20with%20ip%20default-gateway%20192.168.99.1.%20On%20both%20devices%3A%20domain%20netlab.local%2C%20RSA%20keys%201024%20bits%2C%20ip%20ssh%20version%202%2C%20local%20user%20admin%20secret%20Admin123%2C%20enable%20secret%20Enable123%2C%20console%20line%20with%20password%20Console123%2C%20login%20and%20exec-timeout%205%200.%20R1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20ssh%20only.%20S1%20VTY%20lines%200%20to%204%3A%20login%20local%20and%20transport%20input%20telnet%20ssh.%20PC-ADMIN%20reaches%20R1%20by%20SSH%20and%20S1%20by%20Telnet%20and%20SSH.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=17-device-management-console-telnet-ssh-https-bottom).
