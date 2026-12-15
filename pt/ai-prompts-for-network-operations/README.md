# Prompts de IA para operações de rede: tópicos 5.1 e 5.2 do CCNA v2.0

[English](../../5-ai-and-network-operations/ai-prompts-for-network-operations/) · [Español](../../es/ai-prompts-for-network-operations/) · Português

O CCNA 200-301 v2.0 pede que você escolha um bom prompt para uma tarefa de rede. Aqui estão três prompts para copiar, as respostas que eles deram com saídas reais de laboratório e cinco questões para treinar. Nada para instalar.

## O que a prova pede

- **5.1** Descrever o papel da IA agêntica nas operações de rede.
- **5.2** Escolher um prompt para um sistema de IA generativa pelos seus componentes: classificação de dados, formato de saída, persona e instruções.

Os dois ficam no domínio 5, que vale 10% da prova ([lista de tópicos da Cisco](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)). A descrição da prova acrescenta que você pode ter que avaliar o que um assistente de IA recomenda. O verbo do 5.2 é "select": você escolhe o melhor prompt de uma lista.

## Tópico 5.1: o que a IA agêntica faz

A IA generativa responde a uma pergunta com texto. A IA agêntica recebe um objetivo, planeja os passos, usa ferramentas para executá-los, lê os resultados e decide o próximo.

| | IA generativa | IA agêntica |
|---|---|---|
| Você dá | Uma pergunta | Um objetivo |
| Ela devolve | Texto: uma explicação, uma configuração, um resumo | Ações e os resultados delas |
| Exemplo | "Explique esta saída de `show interfaces trunk`" | "Descubra por que a VLAN 30 não funciona": ela roda os comandos show, acha a falha e propõe a correção |
| Seu trabalho | Conferir o texto | Definir limites, aprovar mudanças, conferir o resultado |

Nas operações de rede, um agente acompanha alertas, coleta saídas de `show`, procura a causa provável, abre um chamado ou propõe uma mudança. Uma pessoa decide no que ele pode mexer e aprova a mudança.

## Tópico 5.2: as quatro partes de um prompt

| Parte | A pergunta que ela responde | Bom | Ruim |
|---|---|---|---|
| Classificação de dados | Estes dados podem ir para este sistema de IA? | "Saída de laboratório, limpa. Sem senhas nem chaves." | Uma configuração inteira com segredos, colada em um chatbot público |
| Persona | Como quem ela deve responder? | "Você é um engenheiro de operações de rede que lê saídas do Cisco IOS." | Sem papel, ou um que não combina com a tarefa |
| Instruções | O que exatamente ela deve fazer, e não fazer? | "Ache a causa. Use só esta saída. Não sugira reload." | "Conserte minha rede." |
| Formato de saída | Como a resposta deve ser? | "Uma tabela: causa, prova, comando." | Nada, e você recebe uma redação |

A classificação de dados vem primeiro. Um prompt que vaza uma community SNMP, uma chave de VPN ou o nome de um cliente é a resposta errada, por melhor que esteja o resto. Antes de colar uma configuração, tire senhas, segredos, chaves, communities, endereços públicos e nomes.

## Prompt 1: achar uma falha

A saída vem do arquivo com falhas do [laboratório 12, router-on-a-stick](../12-roteamento-entre-vlans-router-on-a-stick/). Os prompts estão em inglês, e você pode pedir a resposta em português.

```text
You are a network operations engineer who reads Cisco IOS output.

Data: lab output, sanitized. No passwords, keys, public addresses or customer names are included.

Task: PCs in VLAN 30 cannot reach their gateway. VLANs 10 and 20 work. The router is on SW1 G0/1 and serves VLANs 10, 20 and 30. Find the most likely cause from the output below. Use only this output. If it is not enough, say which show command you need next. Do not suggest a reload or any command that interrupts VLANs 10 and 20.

Output format: a table with three columns: cause, the line that proves it, the command that fixes it. Then one show command that verifies the fix.

SW1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      10,20

Port        Vlans allowed and active in management domain
Gig0/1      10,20

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      10,20
```

**O que ela respondeu:** falta a VLAN 30 na lista permitida do trunk G0/1, a prova é a linha `Gig0/1 10,20`, a correção é `switchport trunk allowed vlan add 30` e a verificação é `show interfaces trunk`. É a falha plantada no arquivo.

**Por que funciona:** "Use only this output" impede que ela invente uma causa. "Say which show command you need next" dá uma saída quando faltam dados. A terceira coluna traz um comando que você confere antes de digitar.

## Prompt 2: revisar uma mudança antes de fazer

```text
You are a senior network engineer who reviews changes before a maintenance window.

Data: lab configuration, no secrets.

Task: review this change. SW1 G0/1 is a trunk that carries VLANs 10 and 20 today. The goal is to add VLAN 30 and keep 10 and 20 up. Say if the command is safe, what it does to VLANs 10 and 20, and give a safer command if there is one. Do not add steps I did not ask for.

Command:
interface g0/1
 switchport trunk allowed vlan 30

Output format: one line with SAFE or NOT SAFE, then at most three bullet points, then the command to use.
```

**O que ela respondeu:** NOT SAFE. O comando substitui a lista, então as VLANs 10 e 20 perdem o trunk. O comando seguro é `switchport trunk allowed vlan add 30`.

**Por que funciona:** o prompt diz o que precisa continuar no ar, e a resposta é medida por isso. Teste os dois comandos no laboratório 12 e acompanhe os pings.

## Prompt 3: ordenar mensagens de syslog

```text
You are a network operations engineer on a night shift.

Data: lab messages, sanitized. The addresses are from a lab.

Task: sort these syslog messages by what needs action first. Explain each severity number. Do not guess a cause the messages do not show.

Output format: a table with the columns order, message, severity, meaning, next show command.

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/3, changed state to up
%LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down
%SYS-5-CONFIG_I: Configured from console by console
%OSPF-5-ADJCHG: Process 1, Nbr 10.0.12.2 on GigabitEthernet0/0 from FULL to DOWN, Neighbor Down: Dead timer expired
```

**O que ela respondeu:** primeiro a perda do vizinho OSPF, mesmo com severidade 5, depois o link caído de severidade 3, depois a mudança de configuração e por último a porta que subiu. Ela também disse que as mensagens não mostram se os dois primeiros têm relação.

**Por que funciona:** "Do not guess a cause the messages do not show" mantém a resposta honesta. Também serve para o tópico 5.6: o número depois do primeiro hífen é a severidade, de 0 (emergency) a 7 (debug).

## Confira a resposta

Uma resposta de IA é uma sugestão até o equipamento confirmar. Sempre:

1. Ache a linha da saída que ela dá como prova. Se não der nenhuma, peça.
2. Leia cada comando e diga o que ele muda. `switchport trunk allowed vlan 30` e `switchport trunk allowed vlan add 30` diferem em uma palavra e uma queda de rede.
3. Teste primeiro em um arquivo de laboratório e verifique com um comando `show`.

## Questões para treinar

**1.** Você precisa de ajuda com um vizinho OSPF que fica em EXSTART. Qual prompt é melhor?

- A. "O OSPF quebrou, o que eu faço?"
- B. "Você é um engenheiro de redes. Aqui está minha configuração inteira com todas as senhas. Conserte o OSPF."
- C. "Você é um engenheiro de redes. Com esta saída limpa de `show ip ospf neighbor` e `show ip interface`, faça uma tabela das causas prováveis com a linha que apoia cada uma."
- D. "Escreva um artigo longo sobre os estados do OSPF."

**2.** Um prompt diz "Devolva JSON com as chaves interface, status e vlan". Qual componente é esse?

**3.** Um prompt diz "Confidencial: não inclua nomes de clientes na resposta". Qual componente é esse?

**4.** Um sistema de IA percebe um link caído, roda comandos `show`, abre um chamado e pede sua aprovação para corrigir. Generativa ou agêntica?

**5.** O assistente sugere `reload` para corrigir uma VLAN. O que você faz?

<details>
<summary>Respostas</summary>

1. C. Tem persona, dados seguros, uma instrução clara e um formato de saída. A B vaza segredos.
2. Formato de saída.
3. Classificação de dados.
4. Agêntica: ela age com ferramentas em direção a um objetivo, e uma pessoa aprova.
5. Não execute. Peça a linha que prova a causa e uma correção que deixe as outras VLANs no ar.

</details>

## Treine com uma falha real

Abra o arquivo com falhas de qualquer laboratório, copie uma saída de `show` para o prompt 1 e veja se a resposta bate com a lista de falhas no fim da página do laboratório.

Quer um agente que monte o laboratório e rode os comandos? [Teste no NetPilot](https://app.netpilot.io/sign-in?utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=ai-prompts).

---

[Todos os laboratórios do CCNA](../README.md)
