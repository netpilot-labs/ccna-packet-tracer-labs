# 18. Telefones IP numa VLAN de voz: laboratório do Cisco Packet Tracer para o CCNA 2.0 (.pkt)

[English](../../2-switching-and-network-access/18-ip-phones-voice-vlan/) · [Español](../../es/18-telefonos-ip-vlan-de-voz/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, PC1, PHONE1, PHONE2](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/topology.png)

Dois telefones IP 7960 num 3560-24PS recebem endereço e ramal de um roteador 2811, numa VLAN de voz ao lado da VLAN de dados.

**Seção:** 2. Switching e acesso à rede · **Nível:** ⭐⭐ · **Tempo:** uns 40 minutos

**CCNA 200-301 v2.0:** 1.7 (DHCPv4: cliente, servidor e relay), 2.2.c (Portas para telefones IP).

**v1.1, último dia de prova 2 de fevereiro de 2027:** 1.1 (Componentes de rede), 2.1 (VLANs).

## O que você aprende

- Colocar telefones e PCs nas mesmas portas de acesso com uma VLAN de dados e uma de voz
- Entregar endereços aos telefones com a opção 150 do DHCP apontando para o servidor de chamadas
- Registrar telefones no serviço de telefonia do roteador e fazer uma ligação

## Download

| Arquivo | O que é |
|---|---|
| [`ip-phones-voice-vlan-start.pkt`](../../2-switching-and-network-access/18-ip-phones-voice-vlan/ip-phones-voice-vlan-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ip-phones-voice-vlan-solution.pkt`](../../2-switching-and-network-access/18-ip-phones-voice-vlan/ip-phones-voice-vlan-solution.pkt) | O laboratório pronto |
| [`ip-phones-voice-vlan-broken.pkt`](../../2-switching-and-network-access/18-ip-phones-voice-vlan/ip-phones-voice-vlan-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IP%20phones%20on%20a%20voice%20VLAN.%20One%202811%20router%20R1%20running%20the%20IP%20phone%20service%2C%20one%203560-24PS%20switch%20SW1%2C%20two%207960%20IP%20phones%20PHONE1%20and%20PHONE2%20and%20one%20PC%20PC1.%20R1%20Fa0%2F0%20to%20SW1%20G0%2F1%2C%20an%20802.1Q%20trunk%20with%20sub-interfaces%20Fa0%2F0.10%20%28data%20VLAN%2010%2C%2010.1.10.1%2F24%29%20and%20Fa0%2F0.20%20%28voice%20VLAN%2020%2C%2010.1.20.1%2F24%29.%20PHONE1%20on%20SW1%20F0%2F1%2C%20PHONE2%20on%20SW1%20F0%2F2%2C%20PC1%20on%20SW1%20F0%2F3.%20F0%2F1%20to%20F0%2F3%20are%20access%20ports%20in%20VLAN%2010%20with%20switchport%20voice%20vlan%2020.%20R1%20is%20the%20DHCP%20server%3A%20pool%20DATA%20for%2010.1.10.0%2F24%20with%20gateway%2010.1.10.1%2C%20pool%20VOICE%20for%2010.1.20.0%2F24%20with%20gateway%2010.1.20.1%20and%20option%20150%20ip%2010.1.20.1.%20telephony-service%20with%20max-ephones%202%2C%20max-dn%202%2C%20ip%20source-address%2010.1.20.1%20port%202000%20and%20auto%20assign%201%20to%202%2C%20ephone-dn%201%20number%201001%20and%20ephone-dn%202%20number%201002.%20Both%20phones%20register%20and%20call%20each%20other%2C%20PC1%20gets%20a%2010.1.10.x%20address.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=18-ip-phones-voice-vlan-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2811 | Router |
| SW1 | 3560-24PS | Layer 3 switch |
| PC1 | PC-PT | PC |
| PHONE1 | 7960 | IP phone |
| PHONE2 | 7960 | IP phone |

## Tarefas

Abra o arquivo inicial e:

1. No SW1, crie a VLAN 10 e a VLAN 20. Configure F0/1 a F0/3 como portas de acesso na VLAN 10 com `switchport voice vlan 20`, e G0/1 como trunk.
2. No R1, crie Fa0/0.10 (10.1.10.1/24) e Fa0/0.20 (10.1.20.1/24) com `encapsulation dot1Q` e ative a Fa0/0.
3. No R1, crie o pool DHCP DATA para 10.1.10.0/24 e o pool VOICE para 10.1.20.0/24 com `option 150 ip 10.1.20.1`.
4. No R1, `telephony-service` com max-ephones 2, max-dn 2, `ip source-address 10.1.20.1 port 2000` e `auto assign 1 to 2`.
5. Crie `ephone-dn 1` com o número 1001 e `ephone-dn 2` com o número 1002.
6. Espere os dois telefones mostrarem o número e ligue de um para o outro.

## Confira seu trabalho

1. Clique no PHONE1 e depois no PHONE2, aba GUI. Um mostra o ramal 1001 e o outro o 1002 (a ordem segue a ordem em que se registram).

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-1.png)

   ![No Packet Tracer: Confira seu trabalho 1](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-1b.png)

2. Num telefone, tire o fone do gancho e disque o ramal do outro. O outro telefone toca. Atenda e a ligação conecta.

   ![No Packet Tracer: Confira seu trabalho 2](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-2.png)

3. No SW1: `show interfaces f0/1 switchport`. No PC1, Desktop > Command Prompt: `ipconfig`. Access Mode VLAN: 10, Voice VLAN: 20. O PC1 tem um endereço 10.1.10.x com gateway 10.1.10.1.

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/check-3b.png)

## Pegadinhas comuns da prova

- O telefone manda a voz com tag na VLAN de voz e passa o PC atrás dele sem tag na VLAN de acesso.
- `switchport voice vlan` numa porta trunk não faz nada: ele vai em portas de acesso.

<details>
<summary>Dicas</summary>

- Os telefones recebem energia da porta do 3560-24PS. Num switch sem PoE, cada telefone precisa do adaptador.
- A opção 150 diz ao telefone onde está o servidor de chamadas. Sem ela o telefone recebe endereço mas não número.
- Um telefone pode levar um ou dois minutos para registrar depois de uma mudança.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
hostname R1
!
ip dhcp excluded-address 10.1.10.1
ip dhcp excluded-address 10.1.20.1
!
ip dhcp pool DATA
 network 10.1.10.0 255.255.255.0
 default-router 10.1.10.1
!
ip dhcp pool VOICE
 network 10.1.20.0 255.255.255.0
 default-router 10.1.20.1
 option 150 ip 10.1.20.1
!
interface FastEthernet0/0
 no ip address
 no shutdown
!
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.1.10.1 255.255.255.0
!
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.1.20.1 255.255.255.0
!
telephony-service
 max-ephones 2
 max-dn 2
 ip source-address 10.1.20.1 port 2000
 auto assign 1 to 2
!
ephone-dn 1
 number 1001
!
ephone-dn 2
 number 1002
!
end
```

**SW1**

```
hostname SW1
!
no ip routing
mls qos
!
vlan 10
 name DATA
vlan 20
 name VOICE
!
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust device cisco-phone
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust device cisco-phone
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust device cisco-phone
 spanning-tree portfast
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** Nenhum telefone mostra um ramal. O PHONE1 para em Configuring CM List, embora `show ip dhcp binding` no R1 tenha uma concessão 10.1.20.x. **Correção:** No pool VOICE do R1, `option 150 ip 10.1.20.1`.

   ![Sintoma 1](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/fault-1.png)

   ![Sintoma 1](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/fault-1b.png)

2. **Sintoma:** O PHONE2 fica em Configuring Vlan e não mostra ramal. **Correção:** No SW1 F0/2, `switchport voice vlan 20`.

   ![Sintoma 2](../../2-switching-and-network-access/18-ip-phones-voice-vlan/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../16-etherchannel-lacp-camada-2-e-camada-3/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../19-controladora-wireless-aps-lightweight-wlan-gui/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20IP%20phones%20on%20a%20voice%20VLAN.%20One%202811%20router%20R1%20running%20the%20IP%20phone%20service%2C%20one%203560-24PS%20switch%20SW1%2C%20two%207960%20IP%20phones%20PHONE1%20and%20PHONE2%20and%20one%20PC%20PC1.%20R1%20Fa0%2F0%20to%20SW1%20G0%2F1%2C%20an%20802.1Q%20trunk%20with%20sub-interfaces%20Fa0%2F0.10%20%28data%20VLAN%2010%2C%2010.1.10.1%2F24%29%20and%20Fa0%2F0.20%20%28voice%20VLAN%2020%2C%2010.1.20.1%2F24%29.%20PHONE1%20on%20SW1%20F0%2F1%2C%20PHONE2%20on%20SW1%20F0%2F2%2C%20PC1%20on%20SW1%20F0%2F3.%20F0%2F1%20to%20F0%2F3%20are%20access%20ports%20in%20VLAN%2010%20with%20switchport%20voice%20vlan%2020.%20R1%20is%20the%20DHCP%20server%3A%20pool%20DATA%20for%2010.1.10.0%2F24%20with%20gateway%2010.1.10.1%2C%20pool%20VOICE%20for%2010.1.20.0%2F24%20with%20gateway%2010.1.20.1%20and%20option%20150%20ip%2010.1.20.1.%20telephony-service%20with%20max-ephones%202%2C%20max-dn%202%2C%20ip%20source-address%2010.1.20.1%20port%202000%20and%20auto%20assign%201%20to%202%2C%20ephone-dn%201%20number%201001%20and%20ephone-dn%202%20number%201002.%20Both%20phones%20register%20and%20call%20each%20other%2C%20PC1%20gets%20a%2010.1.10.x%20address.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=18-ip-phones-voice-vlan-bottom).
