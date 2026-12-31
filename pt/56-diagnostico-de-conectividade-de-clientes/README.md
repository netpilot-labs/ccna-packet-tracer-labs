# 56. Diagnóstico da conectividade de clientes: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/) · [Español](../../es/56-diagnostico-de-conectividad-de-clientes/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SW2, SRV1, PC1, PC2, AP1, LAPTOP1](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/topology.png)

Três clientes que devem abrir a mesma página web pelo nome: um PC com DHCP, um PC com endereço estático e um notebook no Wi-Fi. O arquivo com falhas para cada um por um motivo diferente.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐⭐ · **Tempo:** uns 40 minutos

**CCNA 200-301 v2.0:** 1.6 (Conectividade de clientes com e sem fio), 1.7 (DHCPv4: cliente, servidor e relay).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.10 (Configuração IP do cliente), 4.6 (Cliente e relay DHCP).

## O que você aprende

- Verificar o problema de um cliente em ordem: link, endereço, gateway, nome, página
- Ler `ipconfig /all` e saber qual linha está errada
- Separar uma chave de Wi-Fi errada de um problema de DHCP

## Download

| Arquivo | O que é |
|---|---|
| [`client-connectivity-troubleshooting-start.pkt`](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/client-connectivity-troubleshooting-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`client-connectivity-troubleshooting-solution.pkt`](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/client-connectivity-troubleshooting-solution.pkt) | O laboratório pronto |
| [`client-connectivity-troubleshooting-broken.pkt`](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/client-connectivity-troubleshooting-broken.pkt) | O laboratório pronto com 4 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20client%20connectivity%20lab%20with%20wired%20and%20wireless%20clients.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20AccessPoint-PT%20AP1%2C%20one%20server%20SRV1%2C%20two%20PCs%20and%20one%20laptop.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20AP1%20on%20SW1%20F0%2F3%2C%20SRV1%20on%20SW2%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.2.1%2F24.%20R1%20is%20the%20DHCP%20server%20for%20192.168.1.0%2F24%3A%20pool%20CLIENTS%20with%20the%20default%20router%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10%2C%20with%20192.168.1.1%20to%20192.168.1.50%20excluded.%20SRV1%20is%20192.168.2.10%20with%20the%20gateway%20192.168.2.1%2C%20runs%20DNS%20with%20the%20A%20record%20intranet.netlab.com%20for%20192.168.2.10%2C%20and%20serves%20the%20web%20page%20Welcome%20to%20the%20intranet.%20PC1%20uses%20DHCP.%20PC2%20has%20the%20static%20address%20192.168.1.20%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10.%20AP1%20has%20the%20SSID%20OFFICE%20with%20WPA2-PSK%20and%20the%20key%20Client2026.%20LAPTOP1%20is%20wireless%20on%20the%20SSID%20OFFICE%20with%20the%20same%20key%20and%20uses%20DHCP.%20Every%20client%20opens%20intranet.netlab.com%20in%20its%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=56-client-connectivity-troubleshooting-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SW2 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Access point |
| LAPTOP1 | Laptop-PT | Laptop |

## Tarefas

Abra o arquivo inicial e:

1. No R1, G0/0 192.168.1.1/24 e G0/1 192.168.2.1/24, as duas ativas.
2. No R1, exclua de 192.168.1.1 a 192.168.1.50 e crie o pool DHCP CLIENTS para 192.168.1.0/24 com o roteador padrão 192.168.1.1 e o servidor DNS 192.168.2.10.
3. Dê ao SRV1 192.168.2.10/24 com o gateway 192.168.2.1. Ative o DNS com o registro A intranet.netlab.com para 192.168.2.10, e edite a página web para dizer Welcome to the intranet.
4. Configure o PC1 com DHCP. Dê ao PC2 192.168.1.20/24, o gateway 192.168.1.1 e o servidor DNS 192.168.2.10.
5. No AP1, configure o SSID OFFICE com WPA2-PSK e a chave Client2026. Conecte o LAPTOP1 a essa rede e configure DHCP nele.
6. Abra intranet.netlab.com no navegador de cada cliente.

## Confira seu trabalho

1. No PC1, Desktop > Command Prompt: `ipconfig /all`. Um endereço a partir de 192.168.1.51, o gateway 192.168.1.1 e o servidor DNS 192.168.2.10.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/check-1.png)

2. No LAPTOP1, Desktop > Web Browser: `intranet.netlab.com`. A página Welcome to the intranet.

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/check-2.png)

3. No PC2, Command Prompt: `nslookup intranet.netlab.com`. O servidor 192.168.2.10 responde com 192.168.2.10. A primeira tentativa pode esgotar o tempo.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/check-3.png)

## Pegadinhas comuns da prova

- Um gateway errado nunca aparece dentro da LAN: o cliente continua pingando os vizinhos.
- Quando o endereço funciona e o nome não, a falha é de DNS, não de roteamento.

<details>
<summary>Dicas</summary>

- Um endereço que começa com 169.254 significa que nenhum servidor DHCP respondeu, e um PC com o link caído mostra 0.0.0.0 no Packet Tracer: olhe o link e o Wi-Fi antes do pool.
- Faça ping para o gateway, depois para o endereço do servidor e depois para o nome dele. O primeiro que falha mostra a camada.
- Depois de corrigir um pool, um cliente guarda a resposta antiga até pedir de novo: `ipconfig /renew`.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip dhcp excluded-address 192.168.1.1 192.168.1.50
!
ip dhcp pool CLIENTS
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.2.10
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

1. **Sintoma:** A luz do link do PC1 está vermelha, e o `ipconfig` dele mostra o endereço 0.0.0.0. **Correção:** No SW1 F0/1, `no shutdown`.

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-1.png)

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-1b.png)

2. **Sintoma:** O PC2 pinga 192.168.1.1, mas não 192.168.2.10. O `ipconfig` dele mostra o gateway 192.168.1.254. **Correção:** No PC2, coloque o gateway 192.168.1.1.

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-2.png)

3. **Sintoma:** O LAPTOP1 não tem linha sem fio até o AP1 e tem um endereço 169.254. **Correção:** No LAPTOP1, coloque a chave WPA2 Client2026.

   ![Sintoma 3](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-3.png)

4. **Sintoma:** Com o link do PC1 corrigido e depois de `ipconfig /renew`, o PC1 pinga 192.168.2.10, mas não abre intranet.netlab.com. O `ipconfig /all` dele mostra o servidor DNS 192.168.2.100. O LAPTOP1 recebe o servidor DNS do mesmo pool. **Correção:** No R1, no pool CLIENTS, `dns-server 192.168.2.10`, e depois `ipconfig /renew` no PC1 e no LAPTOP1.

   ![Sintoma 4](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-4.png)

   ![Sintoma 4](../../1-network-infrastructure-and-connectivity/56-client-connectivity-troubleshooting/images/fault-4b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../34-relay-dhcp-ip-helper-address/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../10-vlans-portas-de-acesso-dados-e-voz/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20client%20connectivity%20lab%20with%20wired%20and%20wireless%20clients.%20One%202911%20router%20R1%2C%20two%202960%20switches%20SW1%20and%20SW2%2C%20one%20AccessPoint-PT%20AP1%2C%20one%20server%20SRV1%2C%20two%20PCs%20and%20one%20laptop.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%20and%20R1%20G0%2F1%20to%20SW2%20G0%2F1.%20PC1%20on%20SW1%20F0%2F1%2C%20PC2%20on%20SW1%20F0%2F2%2C%20AP1%20on%20SW1%20F0%2F3%2C%20SRV1%20on%20SW2%20F0%2F1.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%20and%20R1%20G0%2F1%20is%20192.168.2.1%2F24.%20R1%20is%20the%20DHCP%20server%20for%20192.168.1.0%2F24%3A%20pool%20CLIENTS%20with%20the%20default%20router%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10%2C%20with%20192.168.1.1%20to%20192.168.1.50%20excluded.%20SRV1%20is%20192.168.2.10%20with%20the%20gateway%20192.168.2.1%2C%20runs%20DNS%20with%20the%20A%20record%20intranet.netlab.com%20for%20192.168.2.10%2C%20and%20serves%20the%20web%20page%20Welcome%20to%20the%20intranet.%20PC1%20uses%20DHCP.%20PC2%20has%20the%20static%20address%20192.168.1.20%20with%20the%20gateway%20192.168.1.1%20and%20the%20DNS%20server%20192.168.2.10.%20AP1%20has%20the%20SSID%20OFFICE%20with%20WPA2-PSK%20and%20the%20key%20Client2026.%20LAPTOP1%20is%20wireless%20on%20the%20SSID%20OFFICE%20with%20the%20same%20key%20and%20uses%20DHCP.%20Every%20client%20opens%20intranet.netlab.com%20in%20its%20browser.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=56-client-connectivity-troubleshooting-bottom).
