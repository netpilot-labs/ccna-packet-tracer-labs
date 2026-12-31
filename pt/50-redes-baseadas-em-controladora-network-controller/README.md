# 50. Redes baseadas em controladora com o Network Controller do Packet Tracer: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../5-ai-and-network-operations/50-network-controller-sdn/) · [Español](../../es/50-redes-basadas-en-controlador-network-controller/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SW2, PC-ADMIN, PC1, NC1](../../5-ai-and-network-operations/50-network-controller-sdn/images/topology.png)

Um roteador e dois switches, gerenciados de um só lugar. Você dá um usuário a eles, aponta o Network Controller do Packet Tracer para o primeiro, e ele encontra o resto.

**Seção:** 5. IA, operações e gerência de rede · **Nível:** ⭐⭐ · **Tempo:** uns 35 minutos

**CCNA 200-301 v2.0:** 5.3 (Abordagens de gerência de rede).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 6.2 (Redes baseadas em controladora), 6.3 (Arquitetura definida por software).

## O que você aprende

- Preparar um roteador e um switch para que uma controladora os gerencie
- Configurar o Network Controller e rodar uma descoberta CDP pela página web dele
- Separar o trabalho da controladora (uma visão só, um lugar só para mudar) do trabalho dos equipamentos (mover pacotes)

## Download

| Arquivo | O que é |
|---|---|
| [`network-controller-sdn-start.pkt`](../../5-ai-and-network-operations/50-network-controller-sdn/network-controller-sdn-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`network-controller-sdn-solution.pkt`](../../5-ai-and-network-operations/50-network-controller-sdn/network-controller-sdn-solution.pkt) | O laboratório pronto |
| [`network-controller-sdn-broken.pkt`](../../5-ai-and-network-operations/50-network-controller-sdn/network-controller-sdn-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20controller-based%20networking%20with%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20Network%20Controller%20NC1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%2C%20PC-ADMIN%20to%20SW1%20F0%2F2%20and%20PC1%20to%20SW2%20F0%2F1.%20Everything%20is%20in%20VLAN%201%20on%20192.168.50.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.50.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.50.2%2C%20SW2%20interface%20Vlan1%20is%20192.168.50.3%2C%20NC1%20is%20192.168.50.10%2C%20PC-ADMIN%20is%20192.168.50.20%20and%20PC1%20is%20192.168.50.21%2C%20all%20with%20the%20gateway%20192.168.50.1.%20R1%2C%20SW1%20and%20SW2%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC-ADMIN%20has%20two%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.50.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Arows%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29.json%28%29%5B%22response%22%5D%0Aprint%28str%28len%28rows%29%29%20%2B%20%22%20devices%22%29%0Afor%20d%20in%20rows%3A%0A%20%20%20%20print%28str%28d.get%28%22managementIpAddress%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22hostname%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22collectionStatus%22%29%29%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=50-network-controller-sdn-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | ISR4331 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| PC-ADMIN | PC-PT | PC |
| PC1 | PC-PT | PC |
| NC1 | NetworkController | NetworkController |

## Tarefas

Abra o arquivo inicial e:

1. No R1, G0/0/0 192.168.50.1/24, ativa. No SW1 e no SW2, interface Vlan1 192.168.50.2/24 e 192.168.50.3/24, ativas, com o gateway padrão 192.168.50.1.
2. No R1, SW1 e SW2: o enable secret Cisco123, o domínio lab.local, chaves RSA de 1024 bits e o usuário local netops com privilégio 15 e o secret Cisco123. Em `line vty 0 4`, `login local` e `transport input ssh telnet`.
3. Dê ao NC1 192.168.50.10/24, ao PC-ADMIN 192.168.50.20/24 e ao PC1 192.168.50.21/24, todos com o gateway 192.168.50.1.
4. No PC-ADMIN, abra http://192.168.50.10 no Web Browser e crie a conta de administrador (a solução usa admin e Cisco123). Depois faça login.
5. Abra Provisioning. Em CREDENTIALS, adicione o usuário netops, Cisco123, com a senha de enable Cisco123.
6. Em DISCOVERY, adicione uma descoberta CDP a partir de 192.168.50.1 com esse usuário. Quando aparecer Complete, abra NETWORK DEVICE: R1, SW1 e SW2 aparecem como Managed.
7. Abra Assurance e veja a topologia que a controladora desenhou.

## Confira seu trabalho

1. No arquivo da solução, no PC-ADMIN, Programming: rode `Discover devices`, espere dois minutos e rode `List devices`. `Discover devices` mostra o usuário que adicionou e um `discoveryId`. Depois `List devices`: `3 devices`, e `192.168.50.1 R1 Managed`, `192.168.50.2 SW1 Managed` e `192.168.50.3 SW2 Managed`. A sua própria controladora mostra os mesmos três em NETWORK DEVICE.

   ![No Packet Tracer: Confira seu trabalho 1](../../5-ai-and-network-operations/50-network-controller-sdn/images/check-1.png)

2. No SW1: `show cdp neighbors`. R1 na Gig 0/1 e SW2 na Gig 0/2, os vizinhos que uma descoberta CDP segue em equipamentos reais.

   ![No Packet Tracer: Confira seu trabalho 2](../../5-ai-and-network-operations/50-network-controller-sdn/images/check-2.png)

3. No PC-ADMIN, Desktop > Web Browser: `http://192.168.50.10`. A página User Login do Network Controller. Na solução, o login é admin com a senha Cisco123.

   ![No Packet Tracer: Confira seu trabalho 3](../../5-ai-and-network-operations/50-network-controller-sdn/images/check-3.png)

## Pegadinhas comuns da prova

- A controladora é o ponto de gerência e controle. Os switches e roteadores continuam encaminhando cada pacote: desligue o NC1 e o PC1 continua pingando o PC-ADMIN.
- Northbound é a API entre a controladora e os seus scripts ou aplicativos. Southbound é como a controladora fala com os equipamentos (SSH, Telnet, SNMP, NETCONF, OpenFlow).
- Em equipamentos reais uma descoberta CDP só chega aonde o CDP roda, e a controladora precisa de um login SSH ou Telnet que funcione. A controladora do Packet Tracer é mais tolerante: ela encontra e gerencia um equipamento com o CDP desligado ou as linhas VTY fechadas, desde que ele responda no seu endereço.

<details>
<summary>Dicas</summary>

- Ao abrir, o Packet Tracer pergunta se a controladora pode usar a rede externa. Responda No: nada aqui precisa dela.
- A página web da controladora pode levar dois minutos para responder depois de abrir o arquivo. Se o navegador mostrar uma página vazia, clique em Go de novo.
- Estes arquivos não guardam uma descoberta pronta. Na solução, os dois scripts salvos no PC-ADMIN adicionam o usuário, iniciam a descoberta e mostram o resultado.
- A controladora do Packet Tracer gerencia os modelos ISR4321, ISR4331, 2960-24TT e 3650-24PS. Qualquer outro aparece como Unsupported.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
hostname R1
enable secret Cisco123
ip domain-name lab.local
username netops privilege 15 secret Cisco123
cdp run
ip ssh version 2
interface GigabitEthernet0/0/0
 ip address 192.168.50.1 255.255.255.0
 no shutdown
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

**SW1**

```
hostname SW1
enable secret Cisco123
ip domain-name lab.local
username netops privilege 15 secret Cisco123
cdp run
ip ssh version 2
interface Vlan1
 ip address 192.168.50.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.50.1
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

**SW2**

```
hostname SW2
enable secret Cisco123
ip domain-name lab.local
username netops privilege 15 secret Cisco123
cdp run
ip ssh version 2
interface Vlan1
 ip address 192.168.50.3 255.255.255.0
 no shutdown
ip default-gateway 192.168.50.1
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** `Discover devices` para na primeira chamada com `TypeError: 'NoneType' does not support indexing on line 8`, e os pings do PC-ADMIN para 192.168.50.10 não recebem resposta. Corrija esta primeiro. **Correção:** No NC1, Config, volte o endereço para 192.168.50.10/24. Espere dois minutos pela controladora e rode `Discover devices` de novo.

   ![Sintoma 1](../../5-ai-and-network-operations/50-network-controller-sdn/images/fault-1.png)

2. **Sintoma:** Com o NC1 corrigido e uma descoberta nova, `List devices` mostra `192.168.50.3 None Unreachable` para o SW2, e os pings do PC-ADMIN para 192.168.50.3 não recebem resposta. **Correção:** No SW2 (o `enable` pede o secret Cisco123), `interface vlan 1`, `no shutdown`. Espere um minuto, rode `Discover devices` de novo, espere dois minutos e rode `List devices`: o SW2 volta como `Managed`.

   ![Sintoma 2](../../5-ai-and-network-operations/50-network-controller-sdn/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../36-snmp-e-syslog/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../03-switch-tabela-de-enderecos-mac/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20controller-based%20networking%20with%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20Network%20Controller%20NC1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20SW1%20G0%2F2%20to%20SW2%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%2C%20PC-ADMIN%20to%20SW1%20F0%2F2%20and%20PC1%20to%20SW2%20F0%2F1.%20Everything%20is%20in%20VLAN%201%20on%20192.168.50.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.50.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.50.2%2C%20SW2%20interface%20Vlan1%20is%20192.168.50.3%2C%20NC1%20is%20192.168.50.10%2C%20PC-ADMIN%20is%20192.168.50.20%20and%20PC1%20is%20192.168.50.21%2C%20all%20with%20the%20gateway%20192.168.50.1.%20R1%2C%20SW1%20and%20SW2%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC-ADMIN%20has%20two%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.50.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.50.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Arows%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29.json%28%29%5B%22response%22%5D%0Aprint%28str%28len%28rows%29%29%20%2B%20%22%20devices%22%29%0Afor%20d%20in%20rows%3A%0A%20%20%20%20print%28str%28d.get%28%22managementIpAddress%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22hostname%22%29%29%20%2B%20%22%20%22%20%2B%20str%28d.get%28%22collectionStatus%22%29%29%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=50-network-controller-sdn-bottom).
