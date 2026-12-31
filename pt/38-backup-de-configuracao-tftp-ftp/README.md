# 38. TFTP e FTP: salvar e restaurar uma configuração: laboratório do Cisco Packet Tracer (.pkt)

[English](../../foundations/38-tftp-ftp-config-backup/) · [Español](../../es/38-copia-de-configuracion-tftp-ftp/) · Português

![Área de trabalho do Packet Tracer do laboratório: R1, SW1, SRV1, PC1](../../foundations/38-tftp-ftp-config-backup/images/topology.png)

Copie a configuração de um roteador e de um switch para um servidor com TFTP e FTP, e depois traga uma de volta.

**Seção:** Fundamentos · **Nível:** ⭐ · **Tempo:** uns 25 minutos

**CCNA 200-301 v2.0:** Não aparece nos tópicos da v2.0: continua sendo a base.

**v1.1, último dia de prova 2 de fevereiro de 2027:** 4.9 (TFTP e FTP).

## O que você aprende

- Salvar uma configuração ativa com TFTP
- Fazer o mesmo com FTP, que pede usuário e senha
- Restaurar uma configuração e saber com o que ela se mistura

## Download

| Arquivo | O que é |
|---|---|
| [`tftp-ftp-config-backup-start.pkt`](../../foundations/38-tftp-ftp-config-backup/tftp-ftp-config-backup-start.pkt) | Dispositivos posicionados, nomeados e cabeados, nada mais configurado: faça as tarefas aqui |
| [`tftp-ftp-config-backup-solution.pkt`](../../foundations/38-tftp-ftp-config-backup/tftp-ftp-config-backup-solution.pkt) | O laboratório pronto |
| [`tftp-ftp-config-backup-broken.pkt`](../../foundations/38-tftp-ftp-config-backup/tftp-ftp-config-backup-broken.pkt) | O laboratório pronto com 2 falhas plantadas para achar e corrigir |

**Quer este laboratório com os seus próprios endereços, ou uma nova versão com falhas?** [Monte a partir deste prompt](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20configurations%20with%20TFTP%20and%20FTP.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%2C%20up%2C%20with%20the%20default%20gateway%20192.168.1.1.%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV1%20runs%20the%20TFTP%20service%20and%20the%20FTP%20service%20with%20the%20FTP%20user%20backup%2C%20password%20Backup123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20backup%20and%20ip%20ftp%20password%20Backup123.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=38-tftp-ftp-config-backup-top).

Packet Tracer 9.0 ou mais recente. Testado no Cisco Packet Tracer 9.0.1 em 2026-12-15: todos os testes abaixo passaram lá e cada falha plantada mostrou o seu sintoma.

## Dispositivos

| Dispositivo | Modelo | Tipo |
|---|---|---|
| R1 | 2911 | Router |
| SW1 | 2960-24TT | Switch |
| SRV1 | Server-PT | Server |
| PC1 | PC-PT | PC |

## Tarefas

Abra o arquivo inicial e:

1. Enderece a LAN 192.168.1.0/24: R1 G0/0 .1, a interface Vlan1 do SW1 .2, ativa, com `ip default-gateway 192.168.1.1`, SRV1 .10 e PC1 .11, os dois hosts com o gateway 192.168.1.1.
2. No SRV1, Services > TFTP, confira se o serviço está em On. Services > FTP: On, e adicione o usuário backup com a senha Backup123 e as cinco permissões.
3. No R1, `ip ftp username backup` e `ip ftp password Backup123`.
4. Salve o R1 e o SW1 no servidor com `copy running-config tftp:`.
5. Salve o R1 de novo com `copy running-config ftp:`, com outro nome de arquivo.

## Confira seu trabalho

1. No R1: `copy running-config tftp:`, host 192.168.1.10, nome de arquivo R1-confg. No SRV1, Services > TFTP. O R1 diz OK com o número de bytes, e R1-confg está na lista de arquivos do SRV1.

   ![No Packet Tracer: Confira seu trabalho 1](../../foundations/38-tftp-ftp-config-backup/images/check-1.png)

2. No R1: `copy running-config ftp:`, host 192.168.1.10, nome de arquivo R1-ftp. No SRV1, Services > FTP. A cópia termina com OK, e R1-ftp está na lista de arquivos FTP.

   ![No Packet Tracer: Confira seu trabalho 2](../../foundations/38-tftp-ftp-config-backup/images/check-2.png)

3. No R1: `hostname TEST`, e depois `copy tftp: running-config`, host 192.168.1.10, arquivo R1-confg. O prompt passa de TEST de volta para R1.

   ![No Packet Tracer: Confira seu trabalho 3](../../foundations/38-tftp-ftp-config-backup/images/check-3.png)

## Pegadinhas comuns da prova

- O TFTP usa a porta UDP 69. O FTP usa as portas TCP 20 e 21.
- Copiar para running-config mistura com o que já existe. Copiar para startup-config substitui o arquivo.

<details>
<summary>Dicas</summary>

- Pingue o servidor antes de copiar: um timeout é uma falha de alcance, não de TFTP.
- O TFTP não tem login. O FTP precisa do usuário no servidor e do mesmo no roteador.
- Um switch precisa de um endereço na interface Vlan1, e da interface ativa.

</details>

<details>
<summary>Configurações completas da solução</summary>

**R1**

```
license boot module c2900 technology-package securityk9
!
hostname R1
!
ip ftp username backup
ip ftp password Backup123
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
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
!
end
```

</details>

<details>
<summary>As falhas do arquivo com falhas</summary>

1. **Sintoma:** No R1, `copy running-config tftp:` funciona mas `copy running-config ftp:` termina com No such Account. `show running-config` tem `ip ftp password Backup321`. **Correção:** No R1, `ip ftp password Backup123`.

   ![Sintoma 1](../../foundations/38-tftp-ftp-config-backup/images/fault-1.png)

2. **Sintoma:** No SW1, `copy running-config tftp:` para 192.168.1.10 termina em timeout. `show ip interface brief` mostra a Vlan1 administratively down. **Correção:** Na interface Vlan1 do SW1, `no shutdown`.

   ![Sintoma 2](../../foundations/38-tftp-ftp-config-backup/images/fault-2.png)

</details>

Este laboratório ajudou? [Dê uma estrela ao repositório](https://github.com/netpilot-labs/ccna-packet-tracer-labs) para que outros estudantes de CCNA o encontrem.

---

[← Anterior](../37-qos-classificacao-e-marcacao/) · [Todos os laboratórios do CCNA](../README.md) · [Próximo →](../51-api-rest-e-json-com-network-controller/)

Quer com os seus próprios endereços ou dispositivos? Ele foi montado a partir de um único prompt: [monte a sua versão](https://app.netpilot.io/?prompt=Build%20me%20a%20Cisco%20Packet%20Tracer%20file%20for%20backing%20up%20configurations%20with%20TFTP%20and%20FTP.%20One%202911%20router%20R1%2C%20one%202960%20switch%20SW1%2C%20a%20server%20SRV1%20and%20a%20PC%20PC1.%20R1%20G0%2F0%20to%20SW1%20G0%2F1%2C%20SRV1%20on%20SW1%20F0%2F1%20and%20PC1%20on%20SW1%20F0%2F2.%20R1%20G0%2F0%20is%20192.168.1.1%2F24.%20SW1%20interface%20Vlan1%20is%20192.168.1.2%2F24%2C%20up%2C%20with%20the%20default%20gateway%20192.168.1.1.%20SRV1%20is%20192.168.1.10%20and%20PC1%20is%20192.168.1.11%2C%20both%20with%20the%20gateway%20192.168.1.1.%20SRV1%20runs%20the%20TFTP%20service%20and%20the%20FTP%20service%20with%20the%20FTP%20user%20backup%2C%20password%20Backup123%20and%20all%20permissions.%20R1%20has%20ip%20ftp%20username%20backup%20and%20ip%20ftp%20password%20Backup123.%20Do%20not%20ask%20me%20questions%2E&utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=38-tftp-ftp-config-backup-bottom).
