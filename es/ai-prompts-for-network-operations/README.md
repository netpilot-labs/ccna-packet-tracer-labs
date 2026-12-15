# Prompts de IA para operaciones de red: temas 5.1 y 5.2 del CCNA v2.0

[English](../../5-ai-and-network-operations/ai-prompts-for-network-operations/) · Español · [Português](../../pt/ai-prompts-for-network-operations/)

El CCNA 200-301 v2.0 te pide elegir un buen prompt para una tarea de red. Aquí tienes tres prompts para copiar, las respuestas que dieron con salidas reales de laboratorio y cinco preguntas de práctica. No hay que instalar nada.

## Qué pide el examen

- **5.1** Describir el papel de la IA agéntica en las operaciones de red.
- **5.2** Elegir un prompt para un sistema de IA generativa según sus componentes: clasificación de datos, formato de salida, persona e instrucciones.

Los dos están en el dominio 5, que vale el 10 % del examen ([lista de temas de Cisco](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)). La descripción del examen añade que quizá tengas que evaluar lo que recomienda un asistente de IA. El verbo del 5.2 es "select": eliges el mejor prompt de una lista.

## Tema 5.1: qué hace la IA agéntica

La IA generativa responde a una pregunta con texto. La IA agéntica recibe un objetivo, planifica los pasos, usa herramientas para hacerlos, lee los resultados y decide qué sigue.

| | IA generativa | IA agéntica |
|---|---|---|
| Le das | Una pregunta | Un objetivo |
| Devuelve | Texto: una explicación, una configuración, un resumen | Acciones y sus resultados |
| Ejemplo | "Explica esta salida de `show interfaces trunk`" | "Averigua por qué no funciona la VLAN 30": ejecuta los comandos show, encuentra la falla y propone un arreglo |
| Tu trabajo | Revisar el texto | Poner límites, aprobar cambios, revisar el resultado |

En las operaciones de red, un agente vigila alertas, reúne salidas de `show`, busca la causa probable, abre un ticket o propone un cambio. Una persona decide qué puede tocar y aprueba el cambio.

## Tema 5.2: las cuatro partes de un prompt

| Parte | La pregunta que responde | Bien | Mal |
|---|---|---|---|
| Clasificación de datos | ¿Estos datos pueden ir a este sistema de IA? | "Salida de laboratorio, limpia. Sin contraseñas ni claves." | Una configuración completa con secretos, pegada en un chatbot público |
| Persona | ¿Como quién debe responder? | "Eres un ingeniero de operaciones de red que lee salidas de Cisco IOS." | Sin rol, o uno que no encaja con la tarea |
| Instrucciones | ¿Qué debe hacer exactamente, y qué no? | "Encuentra la causa. Usa solo esta salida. No sugieras un reload." | "Arregla mi red." |
| Formato de salida | ¿Cómo debe verse la respuesta? | "Una tabla: causa, prueba, comando." | Nada, y recibes un ensayo |

La clasificación de datos va primero. Un prompt que filtra una comunidad SNMP, una clave de VPN o el nombre de un cliente es la respuesta equivocada, por bien escrito que esté el resto. Antes de pegar una configuración, quita contraseñas, secretos, claves, comunidades, direcciones públicas y nombres.

## Prompt 1: encontrar una falla

La salida viene del archivo con fallas del [laboratorio 12, router-on-a-stick](../12-enrutamiento-inter-vlan-router-on-a-stick/). Los prompts están en inglés, y puedes pedir la respuesta en español.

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

**Qué respondió:** falta la VLAN 30 en la lista permitida del troncal G0/1, lo prueba la línea `Gig0/1 10,20`, se corrige con `switchport trunk allowed vlan add 30` y se verifica con `show interfaces trunk`. Es la falla plantada en el archivo.

**Por qué funciona:** "Use only this output" evita que invente una causa. "Say which show command you need next" le da una salida cuando faltan datos. La tercera columna te da un comando que puedes revisar antes de escribirlo.

## Prompt 2: revisar un cambio antes de hacerlo

```text
You are a senior network engineer who reviews changes before a maintenance window.

Data: lab configuration, no secrets.

Task: review this change. SW1 G0/1 is a trunk that carries VLANs 10 and 20 today. The goal is to add VLAN 30 and keep 10 and 20 up. Say if the command is safe, what it does to VLANs 10 and 20, and give a safer command if there is one. Do not add steps I did not ask for.

Command:
interface g0/1
 switchport trunk allowed vlan 30

Output format: one line with SAFE or NOT SAFE, then at most three bullet points, then the command to use.
```

**Qué respondió:** NOT SAFE. El comando reemplaza la lista, así que las VLANs 10 y 20 pierden el troncal. El comando seguro es `switchport trunk allowed vlan add 30`.

**Por qué funciona:** el prompt dice qué debe seguir funcionando, y la respuesta se mide contra eso. Prueba los dos comandos en el laboratorio 12 y mira los pings.

## Prompt 3: ordenar mensajes de syslog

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

**Qué respondió:** primero la pérdida del vecino OSPF, aunque es severidad 5, después el enlace caído de severidad 3, luego el cambio de configuración y al final el puerto que subió. También dijo que los mensajes no muestran si los dos primeros están relacionados.

**Por qué funciona:** "Do not guess a cause the messages do not show" mantiene honesta la respuesta. También sirve para el tema 5.6: el número tras el primer guion es la severidad, de 0 (emergency) a 7 (debug).

## Revisa la respuesta

Una respuesta de IA es una sugerencia hasta que el dispositivo la confirma. Siempre:

1. Busca la línea de la salida que da como prueba. Si no da ninguna, pídela.
2. Lee cada comando y di qué cambia. `switchport trunk allowed vlan 30` y `switchport trunk allowed vlan add 30` se diferencian en una palabra y un corte de servicio.
3. Pruébalo primero en un archivo de laboratorio y verifica con un comando `show`.

## Preguntas de práctica

**1.** Necesitas ayuda con un vecino OSPF que se queda en EXSTART. ¿Qué prompt es mejor?

- A. "OSPF no funciona, ¿qué hago?"
- B. "Eres un ingeniero de redes. Aquí está mi configuración completa con todas las contraseñas. Arregla OSPF."
- C. "Eres un ingeniero de redes. Con esta salida limpia de `show ip ospf neighbor` y `show ip interface`, haz una tabla de causas probables con la línea que apoya cada una."
- D. "Escribe un artículo largo sobre los estados de OSPF."

**2.** Un prompt dice "Devuelve JSON con las claves interface, status y vlan". ¿Qué componente es?

**3.** Un prompt dice "Confidencial: no incluyas nombres de clientes en la respuesta". ¿Qué componente es?

**4.** Un sistema de IA detecta un enlace caído, ejecuta comandos `show`, abre un ticket y te pide aprobar un arreglo. ¿Generativa o agéntica?

**5.** El asistente sugiere `reload` para arreglar una VLAN. ¿Qué haces?

<details>
<summary>Respuestas</summary>

1. C. Tiene persona, datos seguros, una instrucción clara y un formato de salida. La B filtra secretos.
2. Formato de salida.
3. Clasificación de datos.
4. Agéntica: actúa con herramientas hacia un objetivo y una persona aprueba.
5. No lo ejecutes. Pide la línea que prueba la causa y un arreglo que deje funcionando las otras VLANs.

</details>

## Practica con una falla real

Abre el archivo con fallas de cualquier laboratorio, copia una salida de `show` en el prompt 1 y mira si la respuesta coincide con la lista de fallas al final de la página del laboratorio.

¿Quieres un agente que monte el laboratorio y ejecute los comandos? [Pruébalo en NetPilot](https://app.netpilot.io/sign-in?utm_source=github&utm_medium=lab&utm_campaign=ccna-labs&utm_content=ai-prompts).

---

[Todos los laboratorios CCNA](../README.md)
