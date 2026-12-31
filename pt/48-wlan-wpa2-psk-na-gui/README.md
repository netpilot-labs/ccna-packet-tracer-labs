# 48. Uma WLAN com WPA2 PSK na GUI do controlador: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/) · [Español](../../es/48-wlan-wpa2-psk-en-la-gui/) · Português

![Área de trabalho do Packet Tracer do laboratório: MLS1, PC-ADMIN, LAP1, WLC1, LAPTOP1, PHONE1](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/topology.png)

Na GUI web de um WLC-2504 você cria uma WLAN com WPA2-PSK, liga essa WLAN à VLAN da equipe e conecta um notebook e um celular.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐ · **Tempo:** uns 25 minutos

**CCNA 200-301 v2.0:** 1.5 (Princípios de wireless), 1.6 (Conectividade de clientes com e sem fio), 2.2.b (Portas para access points).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.9 (Configuração WLAN pela GUI), 5.9 (Protocolos de segurança wireless), 5.10 (WLAN com WPA2 PSK).

## O que você aprende

- Criar no controlador uma interface dinâmica para a VLAN dos clientes
- Criar na GUI uma WLAN com WPA2 e chave compartilhada
- Conferir em qual VLAN um cliente sem fio cai

## Download

| Arquivo | O que é |
|---|---|
| [`wlan-wpa2-psk-gui-start.pkt`](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/wlan-wpa2-psk-gui-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`wlan-wpa2-psk-gui-solution.pkt`](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/wlan-wpa2-psk-gui-solution.pkt) | O laboratório pronto |
| [`wlan-wpa2-psk-gui-broken.pkt`](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/wlan-wpa2-psk-gui-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20with%20WPA2-PSK%20on%20a%20controller.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20one%20LAP-PT%20lightweight%20access%20point%20LAP1%2C%20one%20admin%20PC%20PC-ADMIN%2C%20one%20laptop%20LAPTOP1%20and%20one%20smartphone%20PHONE1.%20WLC1%20port%201%20to%20MLS1%20F0%2F1%2C%20LAP1%20to%20MLS1%20F0%2F2%20and%20PC-ADMIN%20to%20MLS1%20F0%2F3.%20VLAN%2010%20MGMT%20is%2010.10.10.0%2F24%20and%20VLAN%2040%20STAFF%20is%2010.10.40.0%2F24.%20MLS1%20routes%20both%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20both%2C%20with%20.1%20to%20.30%20excluded%20in%20each.%20MLS1%20F0%2F1%20and%20F0%2F2%20are%20802.1Q%20trunks%20with%20native%20VLAN%2010%20that%20allow%20VLANs%2010%20and%2040%2C%20and%20F0%2F3%20is%20an%20access%20port%20in%20VLAN%2010.%20WLC1%20has%20the%20management%20address%2010.10.10.5%20with%20the%20gateway%2010.10.10.1%2C%20and%20a%20dynamic%20interface%20staff%20in%20VLAN%2040%20at%2010.10.40.5%20with%20the%20gateway%2010.10.40.1.%20LAP1%20gets%20its%20address%20by%20DHCP%20in%20VLAN%2010%20and%20joins%20WLC1.%20PC-ADMIN%20is%2010.10.10.10%20with%20the%20gateway%2010.10.10.1%20and%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.10.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20WLAN%20CORP%20on%20WLC1%20uses%20the%20interface%20staff%20and%20WPA2-PSK%20with%20the%20key%20NetLab2026.%20LAPTOP1%20and%20PHONE1%20join%20CORP%20with%20that%20key%2C%20get%20addresses%20by%20DHCP%20in%20VLAN%2040%20and%20ping%2010.10.40.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=48-wlan-wpa2-psk-gui-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| MLS1 | 3560-24PS | Layer 3 switch |
| PC-ADMIN | PC-PT | PC |
| LAP1 | LAP-PT | Lightweight access point |
| WLC1 | WLC-2504 | Wireless LAN controller |
| LAPTOP1 | Laptop-PT | Laptop |
| PHONE1 | SMARTPHONE-PT | Smartphone |

## Tarefas

Abra o arquivo inicial e:

1. No MLS1: `ip routing`, VLANs 10 MGMT e 40 STAFF, `interface vlan 10` 10.10.10.1/24 e `interface vlan 40` 10.10.40.1/24.
2. No MLS1, um pool DHCP por VLAN com o seu .1 como gateway, e .1 a .30 excluídos nas duas.
3. No MLS1, F0/1 (WLC1) e F0/2 (LAP1) como trunks 802.1Q com VLAN nativa 10 e as VLANs 10 e 40 permitidas. F0/3 como porta de acesso na VLAN 10.
4. Dê ao WLC1 o endereço de gerência 10.10.10.5/24 com o gateway 10.10.10.1 (Config > Management), e ao PC-ADMIN 10.10.10.10/24 com o mesmo gateway. Deixe o LAP1 pegar o endereço por DHCP e se juntar ao WLC1.
5. No PC-ADMIN, Desktop > Web Browser, abra http://10.10.10.5 e crie a conta de administrador (a solução usa admin e Cisco123). Depois entre em https://10.10.10.5. Em Controller > Interfaces, adicione a interface staff: VLAN 40, porta 1, 10.10.40.5/24, gateway e servidor DHCP primário 10.10.40.1.
6. Em WLANs, crie CORP: ativada, interface staff, e na aba Security WPA2 com PSK e a chave NetLab2026. Conecte o LAPTOP1 e o PHONE1 à CORP com essa chave, os dois por DHCP.

## Confira seu trabalho

1. No PC-ADMIN, Desktop > Web Browser: `https://10.10.10.5`. A página de login Wireless LAN Controller abre. Nos arquivos da solução e com falhas, entre como admin com a senha Cisco123.

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/check-1.png)

2. No LAPTOP1, Desktop > Command Prompt: `ipconfig`, depois `ping 10.10.40.1`. Um endereço 10.10.40.x a partir de .31, e respostas do MLS1.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/check-2.png)

3. No PHONE1, Desktop > IP Configuration. Depois olhe a área de trabalho. O PHONE1 também tem um endereço 10.10.40.x, e os dois clientes mostram uma linha sem fio até o LAP1.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/check-3.png)

## Pegadinhas comuns da prova

- WPA2-PSK é Personal: uma chave para todos. WPA2-Enterprise usa 802.1X e um servidor RADIUS.
- No controlador, as interfaces são lógicas (management, dinâmicas) e as portas são físicas.

<details>
<summary>Dicas</summary>

- O LAP1 não tem configuração própria: ele pega todas as WLANs do WLC1.
- Uma WLAN é criada desativada. Marque Enabled na aba General.
- A VLAN do cliente vem da interface que a WLAN usa.

</details>

<details>
<summary>Configurações completas da solução</summary>

**MLS1**

```
hostname MLS1
ip routing
vlan 10
 name MGMT
vlan 40
 name STAFF
ip dhcp excluded-address 10.10.10.1 10.10.10.30
ip dhcp excluded-address 10.10.40.1 10.10.40.30
ip dhcp pool MGMT
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
ip dhcp pool STAFF
 network 10.10.40.0 255.255.255.0
 default-router 10.10.40.1
interface Vlan10
 ip address 10.10.10.1 255.255.255.0
 no shutdown
interface Vlan40
 ip address 10.10.40.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,40
interface FastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,40
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 10
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O LAPTOP1 não recebe endereço da rede (169.254.x.x) e não pinga 10.10.40.1, enquanto o PHONE1 está conectado à CORP. **Correção:** No LAPTOP1, coloque a chave WPA2-PSK da CORP em NetLab2026 (era NetLab2025).

   ![Sintoma 1](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/fault-1.png)

   ![Sintoma 1](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/fault-1b.png)

2. **Sintoma:** O PHONE1 recebe um endereço 10.10.10.x em vez de um 10.10.40.x. **Correção:** No PC-ADMIN, abra https://10.10.10.5 e entre como admin com Cisco123. Em WLANs, coloque a interface da WLAN CORP em staff (era management). Depois conecte o PHONE1 de novo.

   ![Sintoma 2](../../2-switching-and-network-access/48-wlan-wpa2-psk-gui/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../19-controladora-wireless-aps-lightweight-wlan-gui/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../20-projeto-campus-vlans-hsrp-etherchannel-dhcp/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20with%20WPA2-PSK%20on%20a%20controller.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20one%20LAP-PT%20lightweight%20access%20point%20LAP1%2C%20one%20admin%20PC%20PC-ADMIN%2C%20one%20laptop%20LAPTOP1%20and%20one%20smartphone%20PHONE1.%20WLC1%20port%201%20to%20MLS1%20F0%2F1%2C%20LAP1%20to%20MLS1%20F0%2F2%20and%20PC-ADMIN%20to%20MLS1%20F0%2F3.%20VLAN%2010%20MGMT%20is%2010.10.10.0%2F24%20and%20VLAN%2040%20STAFF%20is%2010.10.40.0%2F24.%20MLS1%20routes%20both%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20both%2C%20with%20.1%20to%20.30%20excluded%20in%20each.%20MLS1%20F0%2F1%20and%20F0%2F2%20are%20802.1Q%20trunks%20with%20native%20VLAN%2010%20that%20allow%20VLANs%2010%20and%2040%2C%20and%20F0%2F3%20is%20an%20access%20port%20in%20VLAN%2010.%20WLC1%20has%20the%20management%20address%2010.10.10.5%20with%20the%20gateway%2010.10.10.1%2C%20and%20a%20dynamic%20interface%20staff%20in%20VLAN%2040%20at%2010.10.40.5%20with%20the%20gateway%2010.10.40.1.%20LAP1%20gets%20its%20address%20by%20DHCP%20in%20VLAN%2010%20and%20joins%20WLC1.%20PC-ADMIN%20is%2010.10.10.10%20with%20the%20gateway%2010.10.10.1%20and%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.10.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20WLAN%20CORP%20on%20WLC1%20uses%20the%20interface%20staff%20and%20WPA2-PSK%20with%20the%20key%20NetLab2026.%20LAPTOP1%20and%20PHONE1%20join%20CORP%20with%20that%20key%2C%20get%20addresses%20by%20DHCP%20in%20VLAN%2040%20and%20ping%2010.10.40.1.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=48-wlan-wpa2-psk-gui-bottom).
