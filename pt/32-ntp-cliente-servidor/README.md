# 32. NTP: um servidor, clientes e a conferência do relógio: laboratório do Cisco Packet Tracer (.pkt)

[English](../../foundations/32-ntp-client-server/) · [Español](../../es/32-ntp-cliente-servidor/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, R2, SW1, SRV1, PC1](../../foundations/32-ntp-client-server/images/topology.png)

Um servidor dá a hora ao R1 e ao SW1, e o R1 a repassa ao R2, um estrato mais longe da fonte.

**Seção:** Fundamentos · **Nível:** ⭐ · **Tempo:** uns 20 minutos

**CCNA 200-301 v2.0:** Não aparece nos tópicos da v2.0: continua sendo a base.

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.2 (NTP).

## O que você aprende

- Apontar roteadores e switches para um servidor NTP
- Ver o estrato subir um a cada salto
- Ler `show ntp status`, `show ntp associations` e `show clock`

## Download

| Arquivo | O que é |
|---|---|
| [`ntp-client-server-start.pkt`](../../foundations/32-ntp-client-server/ntp-client-server-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`ntp-client-server-solution.pkt`](../../foundations/32-ntp-client-server/ntp-client-server-solution.pkt) | O laboratório pronto |
| [`ntp-client-server-broken.pkt`](../../foundations/32-ntp-client-server/ntp-client-server-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20NTP%20with%20a%20time%20server%20and%20three%20clients.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1%2C%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20SRV1%20runs%20the%20NTP%20service.%20R1%20and%20SW1%20use%20SRV1%20%28192.168.1.10%29%20as%20their%20NTP%20server%2C%20and%20R2%20uses%20R1%20%2810.0.12.1%29%20as%20its%20NTP%20server.%20No%20NTP%20authentication.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=32-ntp-client-server-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| R2 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN 192.168.1.0/24: R1 G0/0 .1, a interface Vlan1 do SW1 .2 com `ip default-gateway 192.168.1.1`, SRV1 .10 e PC1 .11, os dois hosts com o gateway 192.168.1.1.
2. Enderece o enlace: R1 G0/1 10.0.12.1/30, R2 G0/0 10.0.12.2/30. No R2, `ip route 0.0.0.0 0.0.0.0 10.0.12.1`.
3. No SRV1, Services > NTP, confira se o serviço está em On.
4. No R1 e no SW1, `ntp server 192.168.1.10`. No R2, `ntp server 10.0.12.1`.
5. Espere alguns minutos, ou aperte Fast Forward Time, e compare os relógios. O R2 é o último: dê a ele uns 10 minutos de tempo simulado.

## Confira seu trabalho

1. No R1: `show ntp status`. Clock is synchronized, e a referência é 192.168.1.10.

   ![No Packet Tracer: Confira seu trabalho 1](../../foundations/32-ntp-client-server/images/check-1.png)

2. No R2: `show ntp associations`. 10.0.12.1 com `*` na frente (o par sincronizado) e 192.168.1.10 como o relógio de referência dele.

   ![No Packet Tracer: Confira seu trabalho 2](../../foundations/32-ntp-client-server/images/check-2.png)

3. No R1, R2 e SW1: `show clock`. A mesma hora nos três, igual à da página Services > NTP do SRV1.

   ![No Packet Tracer: Confira seu trabalho 3](../../foundations/32-ntp-client-server/images/check-3.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../foundations/32-ntp-client-server/images/check-3b.png)

   ![No Packet Tracer: Confira seu trabalho 3](../../foundations/32-ntp-client-server/images/check-3c.png)

## Pegadinhas comuns da prova

- Um estrato menor está mais perto da fonte de hora. Estrato 16 significa não sincronizado.
- `ntp server` torna o equipamento cliente daquele endereço. `ntp master` torna o próprio equipamento uma fonte.

<details>
<summary>Dicas</summary>

- O NTP demora a estabilizar: vários minutos é normal.
- O R2 só recebe a hora depois que o R1 a tem.
- `show ntp associations` mostra a que servidor o equipamento pergunta, mesmo antes da resposta.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
ntp server 192.168.1.10
!
end
```

**R2**

```
license boot module c2900 technology-package securityk9
!
hostname R2
!
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.0.12.1
!
ntp server 10.0.12.1
!
end
```

**SW1**

```
hostname SW1
!
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
ntp server 192.168.1.10
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** O relógio do R1 continua errado. `show ntp status` no R1 diz unsynchronized, e `show ntp associations` lista 192.168.1.100. **Correção:** No R1, `no ntp server 192.168.1.100` e `ntp server 192.168.1.10`.

   ![Sintoma 1](../../foundations/32-ntp-client-server/images/fault-1.png)

2. **Sintoma:** O R2 continua sem sincronizar depois de corrigir o R1. `show ntp associations` no R2 lista 10.0.21.1. **Correção:** No R2, `no ntp server 10.0.21.1` e `ntp server 10.0.12.1`.

   ![Sintoma 2](../../foundations/32-ntp-client-server/images/fault-2.png)

   ![Sintoma 2](../../foundations/32-ntp-client-server/images/fault-2b.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../06-tcp-udp-modo-simulacao-web-dns/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../37-qos-classificacao-e-marcacao/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20NTP%20with%20a%20time%20server%20and%20three%20clients.%20Two%202911%20routers%20R1%20and%20R2%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F1%20to%20R2%20G0%2F0.%20R1%20G0%2F0%20is%20192.168.1.1%2F24%2C%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%20with%20the%20default%20gateway%20192.168.1.1%2C%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20R1%20G0%2F1%20is%2010.0.12.1%2F30%20and%20R2%20G0%2F0%20is%2010.0.12.2%2F30.%20R2%20has%20a%20default%20route%20to%2010.0.12.1.%20SRV1%20runs%20the%20NTP%20service.%20R1%20and%20SW1%20use%20SRV1%20%28192.168.1.10%29%20as%20their%20NTP%20server%2C%20and%20R2%20uses%20R1%20%2810.0.12.1%29%20as%20its%20NTP%20server.%20No%20NTP%20authentication.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=32-ntp-client-server-bottom).
