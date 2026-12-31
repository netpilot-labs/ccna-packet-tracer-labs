# 51. Chamadas a uma API REST e JSON de um PC para o Network Controller: laboratório do Cisco Packet Tracer (.pkt)

[English](../../foundations/51-rest-api-json-network-controller/) · [Español](../../es/51-api-rest-y-json-con-network-controller/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, PC1, NC1](../../foundations/51-rest-api-json-network-controller/images/topology.png)

Suas primeiras chamadas a uma API, de um PC para uma controladora. Quatro scripts curtos de Python pedem um ticket, iniciam uma descoberta, listam os equipamentos e tiram um valor do JSON que volta.

**Seção:** Fundamentos · **Nível:** ⭐⭐⭐ · **Tempo:** uns 40 minutos

**CCNA 200-301 v2.0:** Não aparece nos tópicos da v2.0: continua sendo a base.

**v1.1, último dia de prova 2 de fevereiro de 2027:** 6.5 (APIs REST), 6.7 (JSON).

## O que você aprende

- Ligar cada verbo HTTP ao seu trabalho: POST cria, GET lê, PUT atualiza, DELETE apaga
- Pedir um ticket a uma API REST e enviá-lo num cabeçalho
- Ler uma resposta JSON: objetos, arrays, chaves e valores

## Download

| Arquivo | O que é |
|---|---|
| [`rest-api-json-network-controller-start.pkt`](../../foundations/51-rest-api-json-network-controller/rest-api-json-network-controller-start.pkt) | Dispositivos posicionados e cabeados, sem configuração: faça as tarefas aqui |
| [`rest-api-json-network-controller-solution.pkt`](../../foundations/51-rest-api-json-network-controller/rest-api-json-network-controller-solution.pkt) | O laboratório pronto |
| [`rest-api-json-network-controller-broken.pkt`](../../foundations/51-rest-api-json-network-controller/rest-api-json-network-controller-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20REST%20API%20calls%20to%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20one%20Network%20Controller%20NC1%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%20and%20PC1%20to%20SW1%20F0%2F2.%20Everything%20is%20in%20VLAN%201%20on%20192.168.51.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.51.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.51.2%2C%20NC1%20is%20192.168.51.10%20and%20PC1%20is%20192.168.51.20%2C%20all%20with%20the%20gateway%20192.168.51.1.%20R1%20and%20SW1%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20version%202%20%28ip%20ssh%20version%202%29%2C%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC1%20has%20four%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Get%20ticket%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Aprint%28reply.status_code%29%0Aprint%28reply.text%29%0Aprint%28requests.get%28base%20%2B%20%22%2Fnetwork-device%22%29.status_code%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.51.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29%0Aprint%28answer.status_code%29%0Aprint%28answer.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Show%20SW1%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%2Fip-address%2F192.168.51.2%22%2C%20headers%3Dkind%29%0Adevice%20%3D%20answer.json%28%29%0Aprint%28device%5B%22hostname%22%5D%29%0Aprint%28device%5B%22managementIpAddress%22%5D%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=51-rest-api-json-network-controller-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | ISR4331 | Router |
| SW1 | 2960-24TT | Switch |
| PC1 | PC-PT | PC |
| NC1 | NetworkController | NetworkController |

## Tarefas

Abra o arquivo inicial e:

1. No R1, G0/0/0 192.168.51.1/24, ativa. No SW1, interface Vlan1 192.168.51.2/24, ativa, com o gateway padrão 192.168.51.1. Dê ao NC1 192.168.51.10/24 e ao PC1 192.168.51.20/24, os dois com o gateway 192.168.51.1.
2. No R1 e no SW1: o enable secret Cisco123, o domínio lab.local, chaves RSA de 1024 bits e o usuário local netops com privilégio 15 e o secret Cisco123. Em `line vty 0 4`, `login local` e `transport input ssh telnet`.
3. No PC1, abra http://192.168.51.10 no Web Browser e crie a conta de administrador admin com a senha Cisco123.
4. No PC1, Programming, crie um projeto Python que envie POST para `http://192.168.51.10/api/v1/ticket` com o usuário e a senha em JSON. Imprima o código de status e o corpo.
5. Envie GET para `/network-device` sem o ticket e depois com ele no cabeçalho `X-Auth-Token`, e compare os dois códigos de status.
6. Adicione o usuário dos equipamentos com POST para `/global-credential/cli` e inicie uma descoberta CDP a partir de 192.168.51.1 com POST para `/discovery`. O script `Discover devices` do arquivo da solução mostra os dois corpos.
7. Depois de dois minutos, envie GET para `/network-device/ip-address/192.168.51.2` e imprima só o hostname do JSON.

## Confira seu trabalho

1. No arquivo da solução, no PC1, Programming: rode `Get ticket`. 201, depois um JSON com um `serviceTicket`, e depois 403 para a chamada que não enviou ticket.

   ![No Packet Tracer: Confira seu trabalho 1](../../foundations/51-rest-api-json-network-controller/images/check-1.png)

2. Rode `Discover devices`, espere dois minutos e rode `List devices`. 200, e depois um JSON em que `response` é um array com um objeto para o R1 e outro para o SW1.

   ![No Packet Tracer: Confira seu trabalho 2](../../foundations/51-rest-api-json-network-controller/images/check-2.png)

   ![No Packet Tracer: Confira seu trabalho 2](../../foundations/51-rest-api-json-network-controller/images/check-2b.png)

3. Rode `Show SW1`. Duas linhas: SW1 e 192.168.51.2, dois valores tirados do JSON pela chave.

   ![No Packet Tracer: Confira seu trabalho 3](../../foundations/51-rest-api-json-network-controller/images/check-3.png)

## Pegadinhas comuns da prova

- Códigos que começam com 2 dizem que funcionou (200 OK, 201 Created). Com 4, o pedido está errado (401 ou 403 sem login válido, 404 endereço que não existe). A controladora do Packet Tracer responde 403 quando falta o ticket. Com 5, o servidor falhou.
- As chaves JSON diferenciam maiúsculas de minúsculas e ficam sempre entre aspas duplas. `{ }` é um objeto, `[ ]` é um array, e não há vírgula depois do último item.
- De CRUD para HTTP: criar é POST, ler é GET, atualizar é PUT ou PATCH, apagar é DELETE.

<details>
<summary>Dicas</summary>

- Ao abrir, o Packet Tracer pergunta se a controladora pode usar a rede externa. Responda No: o PC1 está dentro do laboratório.
- A controladora pode levar dois minutos para responder depois de abrir o arquivo. Rode o script de novo se a primeira chamada falhar.
- A ordem é sempre a mesma: POST para pedir um ticket, guardar o `serviceTicket` e enviá-lo em `X-Auth-Token` em cada chamada seguinte.
- Em Python, `reply.json()` transforma o texto JSON num dicionário, então `reply.json()["response"]["serviceTicket"]` desce por duas chaves.
- Os quatro scripts estão salvos no arquivo da solução, no PC1, Programming.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
hostname R1
enable secret Cisco123
username netops privilege 15 secret Cisco123
ip domain-name lab.local
ip ssh version 2
cdp run
interface GigabitEthernet0/0/0
 ip address 192.168.51.1 255.255.255.0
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
username netops privilege 15 secret Cisco123
ip domain-name lab.local
ip ssh version 2
cdp run
interface Vlan1
 ip address 192.168.51.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.51.1
line con 0
 no login
line vty 0 4
 login local
 transport input ssh telnet
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** `Get ticket` imprime 404 e Not Found em vez de 201, nenhum `serviceTicket`, e depois 403. **Correção:** Em `Get ticket`, o endereço termina em `/ticket`, não em `/tickets`.

   ![Sintoma 1](../../foundations/51-rest-api-json-network-controller/images/fault-1.png)

2. **Sintoma:** `List devices` imprime 403 e "Ticket-based authorization: empty ticket.", embora o mesmo login funcione em `Discover devices`. **Correção:** Em `List devices`, o ticket vai no cabeçalho `X-Auth-Token`, não em `X-Token`.

   ![Sintoma 2](../../foundations/51-rest-api-json-network-controller/images/fault-2.png)

3. **Sintoma:** Depois de uma descoberta, `Show SW1` para com `KeyError: hostName on line 11`. **Correção:** Em `Show SW1`, a chave é `hostname`, toda em minúsculas.

   ![Sintoma 3](../../foundations/51-rest-api-json-network-controller/images/fault-3.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../38-backup-de-configuracao-tftp-ftp/) · [Todos os laboratórios do CCNA](../README.md)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20REST%20API%20calls%20to%20the%20Packet%20Tracer%20Network%20Controller.%20One%20ISR4331%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20one%20Network%20Controller%20NC1%20and%20one%20PC%20PC1.%20R1%20G0%2F0%2F0%20to%20SW1%20G0%2F1%2C%20NC1%20GigabitEthernet0%20to%20SW1%20F0%2F1%20and%20PC1%20to%20SW1%20F0%2F2.%20Everything%20is%20in%20VLAN%201%20on%20192.168.51.0%2F24%3A%20R1%20G0%2F0%2F0%20is%20192.168.51.1%2C%20SW1%20interface%20Vlan1%20is%20192.168.51.2%2C%20NC1%20is%20192.168.51.10%20and%20PC1%20is%20192.168.51.20%2C%20all%20with%20the%20gateway%20192.168.51.1.%20R1%20and%20SW1%20run%20CDP%2C%20have%20the%20enable%20secret%20Cisco123%20and%20the%20local%20user%20netops%20with%20privilege%2015%20and%20the%20secret%20Cisco123%2C%20and%20take%20SSH%20and%20Telnet%20on%20line%20vty%200%204%20with%20login%20local.%20SSH%20uses%20version%202%20%28ip%20ssh%20version%202%29%2C%20the%20domain%20name%20lab.local%20and%201024-bit%20RSA%20keys.%20The%20console%20lines%20have%20no%20login.%20NC1%20has%20the%20administrator%20account%20admin%20with%20the%20password%20Cisco123.%20PC1%20has%20four%20saved%20Python%20scripts%20in%20its%20Programming%20tab%2C%20copied%20exactly%2C%20every%20line%20as%20written%20here.%0A%0A%23%20Script%20%3A%20Get%20ticket%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Aprint%28reply.status_code%29%0Aprint%28reply.text%29%0Aprint%28requests.get%28base%20%2B%20%22%2Fnetwork-device%22%29.status_code%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Discover%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Alogins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aif%20not%20logins%3A%0A%20%20%20%20login%20%3D%20%7B%22username%22%3A%20%22netops%22%2C%20%22password%22%3A%20%22Cisco123%22%2C%20%22enablePassword%22%3A%20%22Cisco123%22%7D%0A%20%20%20%20print%28requests.post%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20data%3Djson.dumps%28login%29%2C%20headers%3Dkind%29.text%29%0A%20%20%20%20logins%20%3D%20requests.get%28base%20%2B%20%22%2Fglobal-credential%2Fcli%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Aruns%20%3D%20requests.get%28base%20%2B%20%22%2Fdiscovery%22%2C%20headers%3Dkind%29.json%28%29.get%28%22response%22%2C%20%5B%5D%29%0Ajob%20%3D%20%7B%22name%22%3A%20%22campus%22%20%2B%20str%28len%28runs%29%29%2C%20%22discoveryType%22%3A%20%22CDP%22%2C%20%22ipAddressList%22%3A%20%22192.168.51.1%22%2C%20%22cdpLevel%22%3A%2016%2C%20%22timeout%22%3A%205%2C%20%22retry%22%3A%203%2C%20%22globalCredentialIdList%22%3A%20%5Blogins%5B0%5D%5B%22id%22%5D%5D%7D%0Aprint%28requests.post%28base%20%2B%20%22%2Fdiscovery%22%2C%20data%3Djson.dumps%28job%29%2C%20headers%3Dkind%29.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20List%20devices%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%22%2C%20headers%3Dkind%29%0Aprint%28answer.status_code%29%0Aprint%28answer.text%29%0A%23%20End%20Script%0A%0A%23%20Script%20%3A%20Show%20SW1%0Aimport%20json%0Aimport%20requests%0A%0Abase%20%3D%20%22http%3A%2F%2F192.168.51.10%2Fapi%2Fv1%22%0Akind%20%3D%20%7B%22content-type%22%3A%20%22application%2Fjson%22%7D%0Auser%20%3D%20%7B%22username%22%3A%20%22admin%22%2C%20%22password%22%3A%20%22Cisco123%22%7D%0Areply%20%3D%20requests.post%28base%20%2B%20%22%2Fticket%22%2C%20data%3Djson.dumps%28user%29%2C%20headers%3Dkind%29%0Akind%5B%22X-Auth-Token%22%5D%20%3D%20reply.json%28%29%5B%22response%22%5D%5B%22serviceTicket%22%5D%0Aanswer%20%3D%20requests.get%28base%20%2B%20%22%2Fnetwork-device%2Fip-address%2F192.168.51.2%22%2C%20headers%3Dkind%29%0Adevice%20%3D%20answer.json%28%29%0Aprint%28device%5B%22hostname%22%5D%29%0Aprint%28device%5B%22managementIpAddress%22%5D%29%0A%23%20End%20Script%0A%0AAdd%20no%20other%20device.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=51-rest-api-json-network-controller-bottom).
