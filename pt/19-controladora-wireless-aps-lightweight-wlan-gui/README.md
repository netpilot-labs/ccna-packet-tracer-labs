# 19. Uma controladora wireless, APs lightweight e a GUI de WLAN: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/) · [Español](../../es/19-controlador-inalambrico-aps-ligeros-wlan-gui/) · Português

![Área de trabalho do Packet Tracer do laboratório: MLS1, SRV1, PC-ADMIN, LAP1, LAP2, WLC1, LAPTOP-GUEST, LAPTOP-STAFF](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/topology.png)

Uma WLC-2504 controla dois access points lightweight com uma WLAN de funcionários em WPA2-Enterprise e uma de visitantes em WPA2-PSK, configuradas pela GUI web.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐⭐⭐ · **Tempo:** uns 50 minutos

**CCNA 200-301 v2.0:** 1.5 (Princípios de wireless), 2.2.b (Portas para access points).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 2.6 (Arquiteturas wireless e modos de AP), 2.7 (Conexões dos componentes WLAN), 2.9 (Configuração WLAN pela GUI).

## O que você aprende

- Associar APs lightweight a uma controladora wireless
- Criar WLANs na GUI da controladora e ligar cada uma a uma VLAN
- Usar WPA2-Enterprise com um servidor RADIUS e WPA2-PSK lado a lado

## Download

| Arquivo | O que é |
|---|---|
| [`wlc-lightweight-aps-wlan-gui-start.pkt`](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/wlc-lightweight-aps-wlan-gui-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`wlc-lightweight-aps-wlan-gui-solution.pkt`](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/wlc-lightweight-aps-wlan-gui-solution.pkt) | O laboratório pronto |
| [`wlc-lightweight-aps-wlan-gui-broken.pkt`](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/wlc-lightweight-aps-wlan-gui-broken.pkt) | O laboratório pronto com 3 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20controller%20lab.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20two%20LAP-PT%20lightweight%20access%20points%20LAP1%20and%20LAP2%2C%20one%20server%20SRV1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20two%20laptops%20LAPTOP-STAFF%20and%20LAPTOP-GUEST.%20VLAN%2010%20MGMT%20%2810.0.10.0%2F24%29%2C%20VLAN%2020%20STAFF%20%2810.0.20.0%2F24%29%20and%20VLAN%2030%20GUEST%20%2810.0.30.0%2F24%29%2C%20MLS1%20routes%20all%20three%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20each%20%2810.0.10.1%20to%20.30%20excluded%29.%20WLC1%20on%20MLS1%20F0%2F1%20%28802.1Q%20trunk%2C%20native%20VLAN%2010%29%20with%20management%20address%2010.0.10.5.%20LAP1%20on%20MLS1%20F0%2F2%20and%20LAP2%20on%20MLS1%20F0%2F3%2C%20both%20802.1Q%20trunks%20with%20native%20VLAN%2010%2C%20get%20addresses%20by%20DHCP%20and%20join%20WLC1.%20SRV1%20on%20MLS1%20F0%2F4%20in%20VLAN%2010%20at%2010.0.10.20%20runs%20RADIUS%20with%20client%20WLC1%2010.0.10.5%2C%20key%20Radius123%20and%20user%20staff1%20password%20Staff123.%20PC-ADMIN%20on%20MLS1%20F0%2F5%20in%20VLAN%2010%20at%2010.0.10.50%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.0.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20On%20WLC1%3A%20WLAN%20STAFF%20on%20VLAN%2020%20with%20WPA2-Enterprise%20against%20RADIUS%20server%2010.0.10.20%2C%20WLAN%20GUEST%20on%20VLAN%2030%20with%20WPA2-PSK%20key%20Guest2026.%20LAPTOP-STAFF%20joins%20STAFF%20as%20staff1%20and%20LAPTOP-GUEST%20joins%20GUEST%2C%20each%20by%20DHCP%2C%20and%20each%20pings%20its%20gateway.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=19-wlc-lightweight-aps-wlan-gui-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-18: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| MLS1 | 3560-24PS | Layer 3 switch |
| SRV1 | Server-PT | Server |
| PC-ADMIN | PC-PT | PC |
| LAP1 | LAP-PT | Lightweight access point |
| LAP2 | LAP-PT | Lightweight access point |
| WLC1 | WLC-2504 | Wireless LAN controller |
| LAPTOP-GUEST | Laptop-PT | Laptop |
| LAPTOP-STAFF | Laptop-PT | Laptop |

## Tarefas

Abra o arquivo inicial e:

1. No MLS1, crie as VLANs 10 MGMT, 20 STAFF e 30 GUEST com SVIs em .1, `ip routing` e um pool DHCP por VLAN (10.0.10.1 a .30 excluídos).
2. Configure MLS1 F0/1 a F0/3 (WLC1, LAP1 e LAP2) como trunks 802.1Q com VLAN nativa 10, e F0/4 e F0/5 como portas de acesso na VLAN 10.
3. Dê à WLC1 o endereço de gerência 10.0.10.5 e deixe o LAP1 e o LAP2 receberem endereço por DHCP e se associarem a ela.
4. Dê ao SRV1 o endereço 10.0.10.20/24 e ao PC-ADMIN o 10.0.10.50/24, os dois com gateway 10.0.10.1. No SRV1, ligue o AAA com o cliente WLC1 10.0.10.5, a chave Radius123 e o usuário staff1 com senha Staff123.
5. No PC-ADMIN, abra http://10.0.10.5 e crie a conta de administrador (a solução usa admin e Cisco123). Depois entre em https://10.0.10.5 e crie a WLAN STAFF (VLAN 20, WPA2-Enterprise, RADIUS 10.0.10.20) e a WLAN GUEST (VLAN 30, WPA2-PSK Guest2026).
6. Conecte o LAPTOP-STAFF à STAFF como staff1 e o LAPTOP-GUEST à GUEST, e pingue cada gateway.

## Confira seu trabalho

1. No PC-ADMIN, Desktop > Web Browser: `https://10.0.10.5`. Abre a página de login do Wireless LAN Controller. Nos arquivos da solução e com falhas, entre como admin com a senha Cisco123.

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/check-1.png)

2. Olhe a área de trabalho. Há linhas sem fio dos access points até o LAPTOP-STAFF e o LAPTOP-GUEST. Os dois laptops podem escolher o mesmo access point.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/check-2.png)

3. No LAPTOP-STAFF, Desktop > Command Prompt: `ipconfig` e `ping 10.0.20.1`. No LAPTOP-GUEST: `ping 10.0.30.1`. O LAPTOP-STAFF tem um endereço 10.0.20.x e os dois laptops recebem resposta do gateway.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/check-3b.png)

## Pegadinhas comuns da prova

- WPA2-Enterprise pede a cada usuário um nome e uma senha conferidos pelo RADIUS. WPA2-PSK divide uma só chave.
- A porta de um AP na VLAN errada dá endereço ao AP mas nenhuma controladora para se associar. Um trunk com a VLAN de gerência como nativa ou uma porta de acesso nela funcionam.

<details>
<summary>Dicas</summary>

- Um AP lightweight não tem configuração própria: ele acha a controladora na sua VLAN e recebe dela as WLANs.
- A porta da controladora leva as VLANs das WLANs com tag, então a porta do switch é trunk.
- A chave RADIUS precisa ser igual na controladora e no servidor.
- No arquivo inicial, o PC-ADMIN pode mostrar um endereço 192.168.1.x: uma controladora sem configuração tem o próprio servidor DHCP. O endereço que você coloca à mão o substitui.

</details>

<details>
<summary>Configurações completas da solução</summary>

**MLS1**

```
hostname MLS1
ip routing
vlan 10
 name MGMT
vlan 20
 name STAFF
vlan 30
 name GUEST
ip dhcp excluded-address 10.0.10.1 10.0.10.30
ip dhcp excluded-address 10.0.20.1 10.0.20.30
ip dhcp excluded-address 10.0.30.1 10.0.30.30
ip dhcp pool MGMT
 network 10.0.10.0 255.255.255.0
 default-router 10.0.10.1
ip dhcp pool STAFF
 network 10.0.20.0 255.255.255.0
 default-router 10.0.20.1
ip dhcp pool GUEST
 network 10.0.30.0 255.255.255.0
 default-router 10.0.30.1
interface Vlan10
 ip address 10.0.10.1 255.255.255.0
 no shutdown
interface Vlan20
 ip address 10.0.20.1 255.255.255.0
 no shutdown
interface Vlan30
 ip address 10.0.30.1 255.255.255.0
 no shutdown
interface FastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,20,30
interface FastEthernet0/4
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/5
 switchport mode access
 switchport access vlan 10
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O LAPTOP-GUEST não mostra linha sem fio nem endereço. (O LAPTOP-STAFF também falha até corrigir a falha 2.) **Correção:** No PC-ADMIN, entre em https://10.0.10.5 como admin com Cisco123 e coloque a chave da WLAN GUEST em Guest2026 (era Guest2025).

   ![Sintoma 1](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/fault-1.png)

   ![Sintoma 1](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/fault-1b.png)

2. **Sintoma:** O LAPTOP-STAFF não conecta à STAFF com staff1 e Staff123. **Correção:** No PC-ADMIN, entre em https://10.0.10.5 como admin com Cisco123 e coloque o segredo compartilhado do servidor RADIUS em Radius123 (era Radius321).

   ![Sintoma 2](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/fault-2.png)

3. **Sintoma:** O LAP2 nunca se associa à WLC1 e recebe um endereço 10.0.20.x. **Correção:** No MLS1 F0/3, digite `switchport trunk encapsulation dot1q`, `switchport mode trunk` e `switchport trunk native vlan 10`, como na F0/2 (era uma porta de acesso na VLAN 20). O `show interfaces trunk` então mostra a Fa0/3 com VLAN nativa 10. O LAP2 pode manter o endereço 10.0.20.x antigo, então reinicie a porta: `shutdown`, espere 10 segundos, `no shutdown`. Em cerca de um minuto o LAP2 recebe um endereço 10.0.10.x, e se associa à WLC1.

   ![Sintoma 3](../../2-switching-and-network-access/19-wlc-lightweight-aps-wlan-gui/images/fault-3.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../18-telefones-ip-vlan-de-voz/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../48-wlan-wpa2-psk-na-gui/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20a%20wireless%20LAN%20controller%20lab.%20One%203560-24PS%20multilayer%20switch%20MLS1%2C%20one%20WLC-2504%20controller%20WLC1%2C%20two%20LAP-PT%20lightweight%20access%20points%20LAP1%20and%20LAP2%2C%20one%20server%20SRV1%2C%20one%20admin%20PC%20PC-ADMIN%20and%20two%20laptops%20LAPTOP-STAFF%20and%20LAPTOP-GUEST.%20VLAN%2010%20MGMT%20%2810.0.10.0%2F24%29%2C%20VLAN%2020%20STAFF%20%2810.0.20.0%2F24%29%20and%20VLAN%2030%20GUEST%20%2810.0.30.0%2F24%29%2C%20MLS1%20routes%20all%20three%20with%20SVIs%20at%20.1%20and%20is%20the%20DHCP%20server%20for%20each%20%2810.0.10.1%20to%20.30%20excluded%29.%20WLC1%20on%20MLS1%20F0%2F1%20%28802.1Q%20trunk%2C%20native%20VLAN%2010%29%20with%20management%20address%2010.0.10.5.%20LAP1%20on%20MLS1%20F0%2F2%20and%20LAP2%20on%20MLS1%20F0%2F3%2C%20both%20802.1Q%20trunks%20with%20native%20VLAN%2010%2C%20get%20addresses%20by%20DHCP%20and%20join%20WLC1.%20SRV1%20on%20MLS1%20F0%2F4%20in%20VLAN%2010%20at%2010.0.10.20%20runs%20RADIUS%20with%20client%20WLC1%2010.0.10.5%2C%20key%20Radius123%20and%20user%20staff1%20password%20Staff123.%20PC-ADMIN%20on%20MLS1%20F0%2F5%20in%20VLAN%2010%20at%2010.0.10.50%20opens%20the%20WLC1%20web%20GUI%20at%20https%3A%2F%2F10.0.10.5.%20The%20WLC1%20web%20GUI%20signs%20in%20with%20the%20username%20admin%20and%20the%20password%20Cisco123.%20On%20WLC1%3A%20WLAN%20STAFF%20on%20VLAN%2020%20with%20WPA2-Enterprise%20against%20RADIUS%20server%2010.0.10.20%2C%20WLAN%20GUEST%20on%20VLAN%2030%20with%20WPA2-PSK%20key%20Guest2026.%20LAPTOP-STAFF%20joins%20STAFF%20as%20staff1%20and%20LAPTOP-GUEST%20joins%20GUEST%2C%20each%20by%20DHCP%2C%20and%20each%20pings%20its%20gateway.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=19-wlc-lightweight-aps-wlan-gui-bottom).
