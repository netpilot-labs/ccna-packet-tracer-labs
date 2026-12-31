# 9. Projeto: um pequeno escritório com rede sem fio, DHCP, DNS e servidor web: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/) · [Español](../../es/09-proyecto-oficina-pequena-wifi-dhcp-dns-web/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SRV1, PC1, PC2, AP1, LAP1, LAP2, LAP3, PHONE1](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/topology.png)

O projeto da seção 1: um roteador, um switch, um servidor de DHCP, DNS e web, um access point com WPA2-PSK, três notebooks, um celular e dois PCs no cabo.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐⭐ · **Tempo:** uns 60 minutos

**CCNA 200-301 v2.0:** 1.5 (Princípios de wireless), 1.6 (Conectividade de clientes com e sem fio).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.1 (Componentes de rede), 1.2 (Arquiteturas de topologia), 1.11 (Princípios de wireless), 4.3 (DHCP e DNS), 5.10 (WLAN com WPA2 PSK).

## O que você aprende

- Colocar os serviços DHCP, DNS e web de um servidor para atender um escritório inteiro
- Conectar clientes com fio e sem fio na mesma LAN
- Achar uma falha pelo que o cliente vê: sem endereço, sem gateway, sem Wi-Fi

## Download

| Arquivo | O que é |
|---|---|
| [`project-small-office-wireless-dhcp-dns-web-start.pkt`](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/project-small-office-wireless-dhcp-dns-web-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`project-small-office-wireless-dhcp-dns-web-solution.pkt`](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/project-small-office-wireless-dhcp-dns-web-solution.pkt) | O laboratório pronto |
| [`project-small-office-wireless-dhcp-dns-web-broken.pkt`](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/project-small-office-wireless-dhcp-dns-web-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20small%20office%20network.%20One%201941%20router%20R1%20with%20G0%2F0%20192.168.1.1%2F24%20cabled%20to%202960%20switch%20SW1%20G0%2F1.%20Server%20SRV1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20runs%20DHCP%20for%20192.168.1.100%20to%20192.168.1.150%20with%20gateway%20192.168.1.1%20and%20DNS%20192.168.1.10%2C%20DNS%20with%20an%20A%20record%20for%20www.office.lab%20to%20192.168.1.10%2C%20and%20a%20web%20page.%20An%20AccessPoint-PT%20AP1%20on%20SW1%20F0%2F2%20with%20SSID%20OFFICE%20and%20WPA2-PSK%20key%20Office2026.%20Three%20wireless%20laptops%20LAP1%20to%20LAP3%20and%20one%20smartphone%20PHONE1%20on%20that%20SSID%2C%20and%20two%20wired%20PCs%20PC1%20and%20PC2%20on%20SW1%20F0%2F3%20and%20F0%2F4%2C%20all%20by%20DHCP.%20Every%20client%20gets%20an%20address%20from%20SRV1%20and%20opens%20www.office.lab.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=09-project-small-office-wireless-dhcp-dns-web-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 1941 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |
| PC2 | PC-PT | PC |
| AP1 | AccessPoint-PT | Access point |
| LAP1 | Laptop-PT | Laptop |
| LAP2 | Laptop-PT | Laptop |
| LAP3 | Laptop-PT | Laptop |
| PHONE1 | SMARTPHONE-PT | Smartphone |

## Tarefas

Abra o arquivo inicial e:

1. No R1, coloque 192.168.1.1/24 na G0/0 e ative a interface.
2. No SRV1, coloque 192.168.1.10/24 e depois ative DHCP (192.168.1.100 até .150, gateway .1, DNS .10), DNS (www.office.lab apontando para .10) e HTTP.
3. No AP1, configure o SSID OFFICE com WPA2-PSK e a chave Office2026.
4. Conecte do LAP1 ao LAP3 e o PHONE1 na OFFICE com DHCP, e coloque o PC1 e o PC2 em DHCP.
5. Abra www.office.lab em um cliente sem fio e em um com fio.

## Confira seu trabalho

1. Olhe a área de trabalho. Linhas sem fio do AP1 para o LAP1, LAP2, LAP3 e PHONE1.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/check-1.png)

2. No LAP1, Desktop > Command Prompt: `ipconfig /all`. Um endereço entre 192.168.1.100 e .150, gateway 192.168.1.1, DNS 192.168.1.10.

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/check-2.png)

3. No PC2, Desktop > Web Browser: `www.office.lab`. A página web do SRV1.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/check-3.png)

## Pegadinhas comuns da prova

- O gateway que o cliente recebe vem do pool DHCP, não do roteador.
- Clientes que não conseguem entrar no Wi-Fi nunca pedem endereço. Corrija a chave antes do DHCP.

<details>
<summary>Dicas</summary>

- Os servidores do Packet Tracer vêm com DHCP e DNS desligados. Ative cada um.
- Um pool DHCP precisa dos próprios campos de gateway e DNS preenchidos, não só da faixa.
- Um access point passa os clientes para a LAN cabeada, então o DHCP do servidor chega até eles.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c1900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
end
```

**SW1**

```
hostname SW1
!
interface FastEthernet0/1
 switchport mode access
 spanning-tree portfast
interface FastEthernet0/2
 switchport mode access
 spanning-tree portfast
interface FastEthernet0/3
 switchport mode access
 spanning-tree portfast
interface FastEthernet0/4
 switchport mode access
 spanning-tree portfast
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O PC1 recebe endereço e o `nslookup www.office.lab` responde, mas o `ipconfig` mostra o gateway 192.168.1.254, então nada fora da LAN responde. **Correção:** No pool DHCP do SRV1, coloque o gateway 192.168.1.1.

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/fault-1.png)

2. **Sintoma:** Nenhum cliente sem fio mostra uma linha até o AP1. **Correção:** No AP1, coloque a chave Office2026 (estava Office2025).

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/fault-2.png)

3. **Sintoma:** O PC2 não abre www.office.lab, e o `ipconfig /all` mostra 192.168.1.200 com o servidor DNS 8.8.8.8. **Correção:** Coloque o PC2 de volta em DHCP.

   ![Sintoma 3](../../1-network-infrastructure-and-connectivity/09-project-small-office-wireless-dhcp-dns-web/images/fault-3.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../08-redes-sem-fio-wifi-ssid-canais/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../33-servidor-dhcp-em-um-roteador/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20small%20office%20network.%20One%201941%20router%20R1%20with%20G0%2F0%20192.168.1.1%2F24%20cabled%20to%202960%20switch%20SW1%20G0%2F1.%20Server%20SRV1%20on%20SW1%20F0%2F1%20at%20192.168.1.10%20runs%20DHCP%20for%20192.168.1.100%20to%20192.168.1.150%20with%20gateway%20192.168.1.1%20and%20DNS%20192.168.1.10%2C%20DNS%20with%20an%20A%20record%20for%20www.office.lab%20to%20192.168.1.10%2C%20and%20a%20web%20page.%20An%20AccessPoint-PT%20AP1%20on%20SW1%20F0%2F2%20with%20SSID%20OFFICE%20and%20WPA2-PSK%20key%20Office2026.%20Three%20wireless%20laptops%20LAP1%20to%20LAP3%20and%20one%20smartphone%20PHONE1%20on%20that%20SSID%2C%20and%20two%20wired%20PCs%20PC1%20and%20PC2%20on%20SW1%20F0%2F3%20and%20F0%2F4%2C%20all%20by%20DHCP.%20Every%20client%20gets%20an%20address%20from%20SRV1%20and%20opens%20www.office.lab.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=09-project-small-office-wireless-dhcp-dns-web-bottom).
