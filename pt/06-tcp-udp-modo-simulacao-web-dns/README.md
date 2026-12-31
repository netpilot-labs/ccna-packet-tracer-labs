# 6. TCP e UDP no modo simulação: uma página web e uma consulta DNS: laboratório do Cisco Packet Tracer (.pkt)

[English](../../foundations/06-tcp-udp-web-dns-simulation/) · [Español](../../es/06-tcp-udp-modo-simulacion-web-dns/) · Português

![Área de trabalho do Packet Tracer do laboratório: SW1, SRV1, PC1](../../foundations/06-tcp-udp-web-dns-simulation/images/topology.png)

Um PC e um servidor em um switch: abra uma página web pelo nome e veja no modo simulação a consulta DNS ir por UDP e a página ir por TCP.

**Seção:** Fundamentos · **Nível:** ⭐ · **Tempo:** uns 25 minutos

**CCNA 200-301 v2.0:** Não aparece nos tópicos da v2.0: continua sendo a base.

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.5 (TCP e UDP).

## O que você aprende

- DNS na porta UDP 53 e HTTP na porta TCP 80
- O three-way handshake do TCP antes da requisição HTTP
- Ler as camadas de cada pacote no modo simulação do Packet Tracer

## Download

| Arquivo | O que é |
|---|---|
| [`tcp-udp-web-dns-simulation-start.pkt`](../../foundations/06-tcp-udp-web-dns-simulation/tcp-udp-web-dns-simulation-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`tcp-udp-web-dns-simulation-solution.pkt`](../../foundations/06-tcp-udp-web-dns-simulation/tcp-udp-web-dns-simulation-solution.pkt) | O laboratório pronto |
| [`tcp-udp-web-dns-simulation-broken.pkt`](../../foundations/06-tcp-udp-web-dns-simulation/tcp-udp-web-dns-simulation-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20TCP%20and%20UDP%20with%20a%20web%20page%20and%20a%20DNS%20lookup.%20One%202960%20switch%20SW1.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20server%20SRV1%20on%20SW1%20F0%2F2%20at%20192.168.1.100%2C%20mask%20255.255.255.0.%20SRV1%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Hello%20from%20SRV1%20and%20DNS%20with%20an%20A%20record%20for%20www.lab.local%20pointing%20to%20192.168.1.100.%20PC1%20uses%20192.168.1.100%20as%20its%20DNS%20server.%20PC1%20must%20open%20www.lab.local%20in%20its%20web%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=06-tcp-udp-web-dns-simulation-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Dê ao PC1 192.168.1.10/24 e ao SRV1 192.168.1.100/24, com o SRV1 como servidor DNS do PC1.
2. No SRV1, Services > DNS: ative o serviço e adicione um registro A www.lab.local apontando para 192.168.1.100.
3. No SRV1, Services > HTTP: edite o index.html para mostrar Hello from SRV1.
4. Mude para o modo simulação, filtre por DNS, TCP e HTTP, e abra http://www.lab.local no navegador do PC1.

## Confira seu trabalho

1. No PC1, Desktop > Web Browser: `http://www.lab.local`. A página Hello from SRV1.

   ![No Packet Tracer: Confira seu trabalho 1](../../foundations/06-tcp-udp-web-dns-simulation/images/check-1.png)

2. No PC1, Desktop > Command Prompt: `nslookup www.lab.local`. Address 192.168.1.100 vindo do servidor 192.168.1.100.

   ![No Packet Tracer: Confira seu trabalho 2](../../foundations/06-tcp-udp-web-dns-simulation/images/check-2.png)

3. No modo simulação, abra o primeiro evento DNS e depois leia a lista de eventos. A consulta DNS vai por UDP para a porta 53. Os eventos TCP vão do PC1 ao SRV1 e voltam antes do primeiro evento HTTP.

   ![No Packet Tracer: Confira seu trabalho 3](../../foundations/06-tcp-udp-web-dns-simulation/images/check-3.png)

## Pegadinhas comuns da prova

- As respostas DNS vão por UDP, mas uma resposta grande ou uma transferência de zona usa a porta TCP 53.
- O TCP é orientado a conexão, com números de sequência e confirmações. O UDP não tem nenhum dos dois.

<details>
<summary>Dicas</summary>

- Ative o DNS na aba Services do SRV1: o Packet Tracer traz ele desligado.
- No modo simulação, use Edit Filters para mostrar só DNS, TCP e HTTP.
- Clique no quadrado colorido de um evento para ver as camadas OSI dele.

</details>

<details>
<summary>Configurações completas da solução</summary>

**SW1**

```
hostname SW1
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

1. **Sintoma:** O `nslookup www.lab.local` dá timeout no PC1, e o `ipconfig /all` mostra o servidor DNS 192.168.1.1. **Correção:** Coloque o servidor DNS do PC1 em 192.168.1.100 (estava 192.168.1.1, que não existe).

   ![Sintoma 1](../../foundations/06-tcp-udp-web-dns-simulation/images/fault-1.png)

2. **Sintoma:** No SRV1, Services > DNS mostra www.lab.local como 192.168.1.101, um endereço que nenhum dispositivo tem, então a página continua sem abrir depois da primeira correção. **Correção:** No serviço DNS do SRV1, aponte o registro A para 192.168.1.100.

   ![Sintoma 2](../../foundations/06-tcp-udp-web-dns-simulation/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../03-switch-tabela-de-enderecos-mac/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../32-ntp-cliente-servidor/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20lab%20on%20TCP%20and%20UDP%20with%20a%20web%20page%20and%20a%20DNS%20lookup.%20One%202960%20switch%20SW1.%20PC1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20and%20server%20SRV1%20on%20SW1%20F0%2F2%20at%20192.168.1.100%2C%20mask%20255.255.255.0.%20SRV1%20runs%20HTTP%20with%20a%20home%20page%20that%20says%20Hello%20from%20SRV1%20and%20DNS%20with%20an%20A%20record%20for%20www.lab.local%20pointing%20to%20192.168.1.100.%20PC1%20uses%20192.168.1.100%20as%20its%20DNS%20server.%20PC1%20must%20open%20www.lab.local%20in%20its%20web%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=06-tcp-udp-web-dns-simulation-bottom).
