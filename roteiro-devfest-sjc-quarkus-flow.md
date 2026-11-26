# Quarkus Flow: a espinha dorsal para orquestração de agentes modernos

**DevFest SJC 2026 · Trilha Expert · 05/12, 14:00 · 40 min (com perguntas)**

**Fio condutor:** *"Agentes são os músculos. Sem esqueleto, eles não ficam de pé em produção."*
**Frase-síntese:** *"O LLM sugere, o workflow decide."*

---

**Tom:** o palestrante contribui e mantém o Quarkus Flow e o SDK Java do Serverless Workflow. Ele fala de quem constrói a camada de orquestração, sem histórias próprias de agentes em produção.

## 0–3 min · Abertura: a Ana

- Persona **declaradamente fictícia**: *"Imagine a Ana, do financeiro de uma empresa de 500 pessoas. Toda semana chegam 200 recibos de reembolso."*
- **O trabalho manual**: para cada recibo ela confere valor, data e estabelecimento, compara com a política, olha o orçamento do time e procura duplicados. *"Se cada recibo levar uns 3 minutos, são 10 horas por semana só nisso."*
- **A evolução**: OCR e Machine Learning já ajudavam a extrair dados e apontar fraude. Os LLMs agora leem o recibo e raciocinam sobre a política escrita.
- *"Um desses recibos é um jantar de R$ 380. Quem decide se ele é reembolsado?"*
- Pergunta ao público: *"Quem aqui já colocou um agente em produção? E quem teve que tirar?"*
- Apresentação honesta: *"Eu não vim contar como coloquei agentes em produção. Eu contribuo e mantenho o Quarkus Flow e o SDK Java do Serverless Workflow, e o que eu vejo de perto é a peça que fica em volta dos agentes. É essa peça que eu quero mostrar hoje."*

## 3–8 min · Ato 1: o que é um agente?

- **Definição prática** (slide com diagrama do loop): um agente é um LLM que **decide o próximo passo**, **usa ferramentas** (APIs, bancos, serviços) e **trabalha em loop**: decide, age, observa o resultado e decide de novo, até atingir o objetivo.
- **O loop funciona: gancho do Andrew Ng** [[1]](#referências). No HumanEval, o GPT-3.5 sozinho acertou 48,1% e o GPT-4 sozinho, 67%. O GPT-3.5 **dentro de um loop** (escreve, testa, revisa, tenta de novo) chegou a 95,1%.
  - Fala: *"Um modelo mais fraco dentro de um bom loop superou um modelo melhor sozinho. O diferencial não está só no modelo, está no que vai em volta dele."*
  - Ressalva no slide: *"Ng, 2024, modelos da época"*.
- **"Isso é um agente?"** (dois slides, mesmo código Java; o segundo com o carimbo "NÃO."):
  - Código: um `@RegisterAiService` (`ReceiptExtractor`) chamado por um endpoint REST (`ReceiptResource`) que recebe o recibo e devolve os dados extraídos.
  - Fala: *"Recebo um prompt, chamo o LLM, devolvo o resultado. Levanta a mão quem acha que isso é um agente."*
  - Revelação: **"NÃO. Mas também não é zero."** Quem decide o próximo passo é o código: uma chamada, passo fixo, sem loop. O nome no framework não ajuda (no Agents SDK da OpenAI, até um extrator seria um objeto `Agent`). Mas tem um LLM interpretando o recibo, então não é zero, e isso leva à citação do Ng.
- **Citação do Ng** [[2]](#referências), num slide só:
  > *"Em vez de discutir se algo é ou não um agente, reconheça que há diferentes graus em que um sistema pode ser agêntico."*
  >
  > Original: *"(...) we can acknowledge that there are different degrees to which systems can be agentic."*
- **A régua de autonomia** (slide em diagrama, degraus de 1 a 5), que fecha a definição:

  | Nível | O que é | Quem decide o próximo passo |
  |---|---|---|
  | 1 · Determinístico | Código, regras, APIs | Você |
  | 2 · LLM como função | Extrair, classificar ou resumir num passo fixo | Você |
  | 3 · LLM que roteia | O modelo escolhe entre caminhos definidos | O modelo, entre opções suas |
  | 4 · Agente com ferramentas | Resolve uma subtarefa delimitada | O agente, dentro de uma caixa |
  | 5 · Agente autônomo | Planeja os próprios passos | O agente |

  Mais à direita: mais flexível e autônomo, porém mais custo, latência e imprevisibilidade. Mais à esquerda: mais previsível e auditável. O agente com loop mora nos níveis 4 e 5, mas os níveis 2 e 3 também usam LLM e muitas vezes bastam. O `ReceiptExtractor` do slide anterior fica no nível 2.

## 8–11 min · Ato 2: o agente sozinho

- A solução direta: um agente recebe o recibo e responde APROVAR ou REJEITAR. Funciona na demo.
- Os 3 problemas ao rodar de verdade:
  1. **Não determinismo**: o mesmo recibo pode receber respostas diferentes, e não há como auditar.
  2. **Ninguém no circuito**: num caso duvidoso, a decisão sobre dinheiro fica só com o modelo.
  3. **Falha no meio**: a API do LLM cai e ninguém sabe em que passo o processo parou.
- **A virada**: *"O grau de autonomia não é uma escolha do sistema inteiro. Você escolhe em cada passo. É isso que um workflow permite."*
- Ponte para a demo: *"O Quarkus Flow é um motor de workflows que se integra ao LangChain4j para os agentes. Vamos ver o recibo da Ana passar por ele."* [[5]](#referências) [[6]](#referências) [[7]](#referências)
- Crédito no rodapé: a distinção entre workflows e agentes também foi popularizada pelo artigo *Building effective agents*, da Anthropic [[3]](#referências).

## 11–26 min · Ato 3: demo do expenses-flow (Gemini)

**1. Diagrama colorido pela régua de autonomia (2 min)**

```
[persist] → [emit] ─evento─▶ ┌──────────────── Planner (@SequenceAgent) ────────────────┐ → [switch] ─┬─▶ [atualiza]
                             │ [ReceiptAgent] → [ParallelAnalyzer] → [DecisionAgent]    │             │
                             │                  Policy | Fraud | Budget                  │             └─▶ [⏸ espera humano] → [registra]
                             └──────────────────────────────────────────────────────────┘
  nível 1    nível 1             nível 2           nível 4 (paralelo)       nível 3          nível 1         ponto de controle
```

*"O sistema anda pela régua e volta ao determinístico nos pontos que importam: dinheiro, auditoria e o humano. O LLM sugere, o workflow decide."*

**2. Ao vivo (10 min)**

- ① **Recibo limpo** → o Gemini lê a imagem → os agentes analisam em paralelo → APPROVE automático.
- ② **O jantar da Ana (R$ 380)** → REVIEW → o workflow **pausa** em `waitHuman`.
- ③ **Momento-chave**: *"E se o servidor cair agora?"* Derrubar a aplicação, subir de novo, mostrar que a instância continua esperando, aprovar na tela do revisor e ver o evento retomar o fluxo.
  - **Cronometrar o restart no ensaio.** Se passar de ~20 s, usar a fala-tampão: *"Enquanto sobe: o estado dessa instância está no banco, não na memória. O processo morreu, o workflow não."*

**3. Código (3 min)**

- Lado a lado com o diagrama, os mesmos nomes:
  - **Agentes (LangChain4j)**: o `Planner` é um `@SequenceAgent` que encadeia `ReceiptAgent` → `ParallelAnalyzer` → `DecisionAgent`. O `ParallelAnalyzer` é um `@ParallelAgent` com `PolicyAgent`, `FraudAgent` e `BudgetAgent`.
  - **Espinha dorsal (Flow)**: o `AnalyzeExpenseFlow` (`listen` → `function` → `switchWhenOrElse` → `listen("waitHuman")`).
- Fala: *"Os agentes ficam no LangChain4j. A espinha dorsal, com evento, decisão, espera e retomada, fica no Flow."*

*Plano B: vídeo de backup, se a rede ou o Gemini falharem.*

**Preparação da demo:** [issue #1 do expenses-flow](https://github.com/mathecruz/expenses-flow/issues/1) (Gemini, persistência do Flow, sem S3 real, recibos de exemplo incluindo o jantar de R$ 380, vídeo de backup).

## 26–31 min · Ato 4: o que faz ser espinha dorsal

- **Durabilidade**: persistência com JPA, Redis ou MVStore. *"Vocês viram: derrubei e continuou."*
- **Eventos**: CloudEvents e Kafka, ligando workflows e serviços.
- **Observabilidade**: OpenTelemetry, para ver cada passo no trace.
- **Padrão aberto, sem lock-in**: o Quarkus Flow implementa a especificação CNCF Serverless Workflow [[4]](#referências), com YAML ou Java DSL. Mostrar um trecho curto em YAML do mesmo fluxo: *"Isso aqui quem usa Go, Python ou JS também lê."*
- *Opcional (30 s)*: *"E quando faz sentido ir até o nível 5 da régua? O incident-response-sre usa um agente supervisor. Para aprovar dinheiro, eu escolhi parar no nível 4."* [[11]](#referências)

## 31–33 min · Fechamento

- Volta para a Ana: *"O jantar de R$ 380 não foi aprovado pelo modelo. O modelo sugeriu revisão, o workflow esperou, sobreviveu a uma queda, e quem decidiu foi a Ana. E ela não precisou abrir os outros 199 recibos."*

**3 takeaways:**

1. **Agente sem workflow não fica de pé**: durabilidade, humano no circuito e retomada vêm do workflow.
2. **Autonomia é uma régua, não um interruptor**: escolha o grau de autonomia em cada passo.
3. **Padrão aberto**: a especificação CNCF Serverless Workflow, com o Quarkus Flow como implementação.

QR codes para o [awesome-quarkus-flow](https://github.com/mathecruz/awesome-quarkus-flow) e o [expenses-flow](https://github.com/mathecruz/expenses-flow), mais os seus contatos.

## 33–40 min · Perguntas

**Perguntas prováveis, com respostas para ensaiar:**

- **"Por que não usar Temporal, LangGraph ou Step Functions?"**
  Todos resolvem parte do problema. O Step Functions prende você à AWS. O LangGraph é centrado em Python e no grafo do agente, não no processo de negócio em volta dele. O Temporal é ótimo em execução durável, mas o workflow é código no SDK dele e exige o servidor dele. O Quarkus Flow segue uma especificação aberta da CNCF, roda dentro da sua aplicação Quarkus e conversa nativamente com o LangChain4j. Se você já está no ecossistema Java, é o caminho de menor atrito.
- **"Funciona fora do Java?"**
  A especificação é YAML e independente de linguagem. Existe SDK em Go [[13]](#referências), e o `cloud2ows` converte definições do AWS Step Functions para a especificação [[12]](#referências).
- **"Como testar algo que não é determinístico?"**
  Separando as duas coisas. O workflow é determinístico: dado o que os agentes respondem, o caminho é sempre o mesmo, então dá para testar com os agentes mockados (eles são interfaces). Os agentes se avaliam à parte, com um conjunto de recibos de referência e as respostas esperadas, como uma suíte de regressão.
- **"E o custo de tantos agentes em paralelo?"**
  O paralelismo reduz a latência, não o custo. O custo se controla com a própria régua: só sobe de nível onde precisa, usa modelos menores nos agentes mais simples e deixa regras determinísticas (nível 1) filtrarem os casos óbvios antes de chamar qualquer LLM.

---

**Se atrasar:** corte primeiro o opcional do Ato 4. Depois, reduza o Ato 4 para uma linha, porque os takeaways já cobrem esse conteúdo. Não corte a demo.

---

## Referências

### Andrew Ng e conceitos de agentes

1. Andrew Ng. **Agentic Design Patterns Part 1: Four AI agent strategies that improve GPT-4 and GPT-3.5 performance.** *The Batch*, DeepLearning.AI, 2024. Fonte dos números do HumanEval (48,1% / 67,0% / 95,1%) e dos 4 padrões (reflection, tool use, planning, multi-agent collaboration).
   https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/
2. Andrew Ng. **Welcoming Diverse Approaches Keeps Machine Learning Strong.** *The Batch*, DeepLearning.AI, 2024. Fonte da citação sobre *"different degrees to which systems can be agentic"*.
   https://www.deeplearning.ai/the-batch/welcoming-diverse-approaches-keeps-machine-learning-strong
3. Anthropic. **Building effective agents.** Dezembro de 2024. Distinção entre *workflows* e *agents*.
   https://www.anthropic.com/engineering/building-effective-agents

### Especificação e tecnologias

4. **CNCF Serverless Workflow Specification.**
   https://github.com/serverlessworkflow/specification
5. **Quarkus Flow** (repositório).
   https://github.com/quarkiverse/quarkus-flow
6. **Quarkus Flow** (documentação).
   https://docs.quarkiverse.io/quarkus-flow/dev/index.html
7. **Quarkus LangChain4j** (documentação).
   https://docs.quarkiverse.io/quarkus-langchain4j/dev/index.html

### Demo e projetos citados

8. **expenses-flow**: demo principal.
   https://github.com/mathecruz/expenses-flow
9. **Issue de preparação da demo.**
   https://github.com/mathecruz/expenses-flow/issues/1
10. **awesome-quarkus-flow**: lista de demos, labs e talks.
    https://github.com/mathecruz/awesome-quarkus-flow
11. **incident-response-sre**: exemplo com `@SupervisorAgent` (nível 5).
    https://github.com/mathecruz/incident-response-sre
12. **cloud2ows**: conversor de AWS Step Functions para Open Workflow Specification.
    https://github.com/mathecruz/cloud2ows
13. **Serverless Workflow Go SDK.**
    https://github.com/serverlessworkflow/sdk-go

### Evento

14. **DevFest SJC 2026, Trilha Expert** (grade divulgada pelo GDG São José dos Campos).
    https://lnkd.in/p/dUJGPxyB
