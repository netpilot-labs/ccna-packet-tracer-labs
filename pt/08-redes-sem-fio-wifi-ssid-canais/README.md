# 8. Noções básicas de redes sem fio: SSID, canais e um roteador doméstico: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/) · [Español](../../es/08-redes-inalambricas-wifi-ssid-canales/) · Português

![Área de trabalho do Packet Tracer do laboratório: PC1, HOME-RTR, Laptop1, Phone1](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/topology.png)

Um roteador doméstico com um SSID e WPA2-PSK, um notebook e um celular no Wi-Fi, e um PC no cabo. O canal 6 é você quem configura.

**Seção:** 1. Infraestrutura de rede e conectividade · **Nível:** ⭐ · **Tempo:** uns 20 minutos

**CCNA 200-301 v2.0:** 1.5 (Princípios de wireless), 1.6 (Conectividade de clientes com e sem fio).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.11 (Princípios de wireless).

## O que você aprende

- Para que servem um SSID, um canal e uma chave pré-compartilhada
- Por que os canais 1, 6 e 11 de 2.4 GHz não se sobrepõem
- Conectar clientes sem fio e conferir se eles receberam um endereço

## Download

| Arquivo | O que é |
|---|---|
| [`wireless-basics-ssid-channels-start.pkt`](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/wireless-basics-ssid-channels-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`wireless-basics-ssid-channels-solution.pkt`](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/wireless-basics-ssid-channels-solution.pkt) | O laboratório pronto |
| [`wireless-basics-ssid-channels-broken.pkt`](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/wireless-basics-ssid-channels-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20basics%20lab.%20One%20HomeRouter-PT-AC%20named%20HOME-RTR%20with%20LAN%20192.168.0.1%2F24%20handing%20out%20addresses%20by%20DHCP%2C%20wireless%20SSID%20HOME-LAB%20on%202.4%20GHz%20channel%206%20with%20WPA2-PSK%20key%20Practice2026.%20Two%20wireless%20clients%2C%20Laptop1%20and%20Phone1%2C%20join%20HOME-LAB%20and%20get%20addresses%20by%20DHCP.%20One%20wired%20PC%2C%20PC1%2C%20on%20the%20home%20router%27s%20Ethernet%201%20port%2C%20also%20by%20DHCP.%20Every%20client%20must%20ping%20192.168.0.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=08-wireless-basics-ssid-channels-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| PC1 | PC-PT | PC |
| HOME-RTR | HomeRouter-PT-AC | WirelessRouterNewGeneration |
| Laptop1 | Laptop-PT | Laptop |
| Phone1 | SMARTPHONE-PT | Smartphone |

## Tarefas

Abra o arquivo inicial e:

1. No HOME-RTR, GUI > Wireless > Basic Wireless Settings: coloque o SSID HOME-LAB de 2.4 GHz e o canal 6 em Standard Channel, e salve.
2. Na segurança sem fio, escolha WPA2 Personal com a chave Practice2026.
3. Confira se a LAN é 192.168.0.1/24 com o servidor DHCP ligado.
4. No Laptop1 e no Phone1, Config > Wireless0: troque o SSID que aparece por HOME-LAB e coloque WPA2-PSK e a chave, com DHCP.
5. Coloque o PC1 em DHCP e faça ping para 192.168.0.1 a partir de cada cliente.

## Confira seu trabalho

1. Olhe a área de trabalho. Linhas de sinal sem fio do HOME-RTR para o Laptop1 e o Phone1.

   ![No Packet Tracer: Confira seu trabalho 1](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-1.png)

2. No Laptop1, Desktop > Command Prompt: `ipconfig` e depois `ping 192.168.0.1`. Um endereço 192.168.0.x e resposta do roteador.

   ![No Packet Tracer: Confira seu trabalho 2](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-2.png)

3. No HOME-RTR, GUI > Status > Wireless Network. Depois Status > Local Network > DHCP Client Table. Em Wireless 2.4G, o SSID HOME-LAB e WPA2 Personal. A tabela de clientes mostra três endereços, sem o nome dos aparelhos. O arquivo da solução abre no canal 1, como nestas imagens. No seu próprio laboratório, Standard Channel é o 6 que você colocou na tarefa 1.

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-3b.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/check-3c.png)

## Pegadinhas comuns da prova

- Esconder o SSID não é segurança. O que protege é WPA2 com uma chave forte.
- Em 2.4 GHz só os canais 1, 6 e 11 não se sobrepõem no plano de 20 MHz.

<details>
<summary>Dicas</summary>

- O SSID e a chave precisam ser iguais no roteador e no cliente, letra por letra.
- No Packet Tracer a linha sem fio só aparece depois que o cliente se conecta.
- Um cliente que se conectou mas mostra 169.254.x não recebeu DHCP.

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O Laptop1 não mostra linha sem fio até o HOME-RTR. **Correção:** No Laptop1, coloque a chave Practice2026 (estava Practice2025).

   ![Sintoma 1](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/fault-1.png)

2. **Sintoma:** O Phone1 não mostra linha sem fio até o HOME-RTR. **Correção:** No Phone1, coloque o SSID HOME-LAB (estava HOME-LAB2).

   ![Sintoma 2](../../1-network-infrastructure-and-connectivity/08-wireless-basics-ssid-channels/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../07-enderecamento-ipv6-link-local-eui-64/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../09-projeto-pequeno-escritorio-wifi-dhcp-dns-web/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20basics%20lab.%20One%20HomeRouter-PT-AC%20named%20HOME-RTR%20with%20LAN%20192.168.0.1%2F24%20handing%20out%20addresses%20by%20DHCP%2C%20wireless%20SSID%20HOME-LAB%20on%202.4%20GHz%20channel%206%20with%20WPA2-PSK%20key%20Practice2026.%20Two%20wireless%20clients%2C%20Laptop1%20and%20Phone1%2C%20join%20HOME-LAB%20and%20get%20addresses%20by%20DHCP.%20One%20wired%20PC%2C%20PC1%2C%20on%20the%20home%20router%27s%20Ethernet%201%20port%2C%20also%20by%20DHCP.%20Every%20client%20must%20ping%20192.168.0.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=08-wireless-basics-ssid-channels-bottom).
