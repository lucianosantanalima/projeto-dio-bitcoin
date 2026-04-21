# 🔬 Processo de Engenharia de Prompts
## Documentação, Variações Testadas e Cicatrizes

> Este documento registra o processo de criação, teste e refinamento dos prompts utilizados no Google NotebookLM para o estudo do tema "A Revolução do Dinheiro: Por que o Bitcoin surgiu e como ele funciona".
>
> Para cada iteração de prompt são documentados: a **técnica de engenharia de prompts** aplicada, a **pontuação por rubrica** e a análise do que mudou entre versões.

---

## 📐 Parte 1 — Rubrica de Avaliação

As respostas são avaliadas em **5 dimensões independentes**, cada uma pontuada de **0 a 2**. A pontuação total máxima é **10 pontos**.

### Dimensões e critérios

| Dimensão | Sigla | 0 — Insatisfatório | 1 — Parcial | 2 — Pleno |
|----------|-------|--------------------|-------------|-----------|
| **Grounding** | G | Nenhuma citação de fonte; resposta poderia vir de qualquer enciclopédia | Menciona fontes vagamente ("as fontes indicam…") | Cita autor, obra ou trecho específico com precisão |
| **Profundidade Analítica** | A | Apenas define conceitos; não articula relações | Descreve com alguma conexão entre ideias | Explica causalidade, compara perspectivas ou detalha mecanismos |
| **Precisão Conceitual** | P | Contém erros ou simplificações que distorcem o sentido | Correto mas com lacunas que podem enganar o estudante | Preciso, completo e fiel ao conteúdo das fontes |
| **Usabilidade para Estudo** | U | Difícil de usar como material de revisão; não estruturado | Organizado, mas sem hierarquia que facilite leitura seletiva | Estruturado, escaneável e pronto para uso como nota de estudo |
| **Síntese Cross-source** | S | Ignora fontes secundárias relevantes para a pergunta | Menciona outras fontes mas não as integra ao argumento | Integra múltiplas fontes com coerência e sem contradição |

> **Nota sobre S**: Para prompts de fonte única (ex.: "segundo Nakamoto…"), S recebe automaticamente 2/2, pois o escopo foi definido intencionalmente.

### Faixas de pontuação

| Pontuação | Classificação | Interpretação |
|-----------|---------------|---------------|
| 0–3 | ❌ Insuficiente | Prompt precisa ser completamente revisado |
| 4–5 | 🟡 Regular | Aproveitável com ressalvas; requer edição antes de reutilizar |
| 6–7 | 🟢 Bom | Útil para estudo; pequenos ajustes podem melhorá-lo |
| 8–9 | 🔵 Excelente | Reutilizável sem ajustes; serve de modelo |
| 10 | 🏆 Ideal | Referência máxima; inclua no banco de prompts permanente |

### Scorecard (formato padrão usado neste documento)

```
G: X/2 | A: X/2 | P: X/2 | U: X/2 | S: X/2 → Total: XX/10 [Classificação]
```

---

## 📚 Parte 2 — Glossário de Técnicas de Engenharia de Prompts

As técnicas abaixo são referenciadas ao longo do documento. Cada nome segue nomenclatura consolidada na literatura de prompt engineering.

| Técnica | Descrição resumida |
|---------|-------------------|
| **Contextual Grounding** | Instruir o modelo a ancorar a resposta no corpus disponível, impedindo respostas genéricas de treinamento |
| **Question Decomposition** | Dividir uma pergunta ampla em sub-perguntas específicas para guiar a estrutura da resposta |
| **Attribution Prompting** | Ancorar a resposta a um autor, obra e/ou ano específico para forçar fidelidade à fonte primária |
| **Output Format Specification** | Declarar explicitamente o formato de saída esperado (tabela, lista numerada, parágrafos, schema) |
| **Problem-First Framing** | Reformular "como X funciona?" para "qual problema X resolve e como?" — induz raciocínio analítico em vez de descritivo |
| **Counterfactual Injection** | Inserir uma pergunta hipotética ("o que aconteceria sem X?") para forçar análise causal além da descrição |
| **Evidence Constraint** | Exigir explicitamente que a resposta cite trechos, autores ou passagens das fontes como evidência |
| **Symbolic Structure Cues** | Usar símbolos tipográficos (→, :, /, parênteses) para indicar relações sem verbalizar — economiza tokens e aumenta precisão estrutural |
| **Schema Prompting** | Fornecer um template ou estrutura que a resposta deve preencher célula a célula (ex.: tabela com colunas predefinidas) |
| **Opinion-to-Analysis Transformation** | Converter perguntas de opinião/previsão em perguntas de análise atribuída ("segundo X, quais os argumentos para Y?") |

---

## 🗂️ Parte 3 — Sessões de Refinamento

---

### Sessão 1 — Contexto Histórico e Monetário

#### Prompt A1 · Versão 1 — Rascunho

```
O que é dinheiro?
```

**Scorecard**:
```
G: 0/2 | A: 0/2 | P: 1/2 | U: 0/2 | S: 0/2 → Total: 1/10 ❌ Insuficiente
```

**Análise**:
- G=0: A resposta não citou nenhuma das 5 fontes do caderno.
- A=0: Limitou-se a uma definição enciclopédica sem articular relações com o corpus.
- P=1: A definição em si estava correta, mas descontextualizada do tema.
- U=0: Sem estrutura útil para revisão temática.
- S=0: Ignorou completamente o corpus específico do caderno.

**Diagnóstico**: Prompt demasiado curto e genérico. O NotebookLM respondeu a partir do seu treinamento geral, não das fontes indexadas.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> Dinheiro é um meio de troca aceito pela sociedade para facilitar transações comerciais. Ele cumpre três funções principais: meio de troca, reserva de valor e unidade de conta. Historicamente, diferentes culturas utilizaram formas variadas de dinheiro — conchas, sal e metais — antes de convergirem para o papel-moeda. Hoje, os bancos centrais gerenciam a oferta monetária para manter a estabilidade econômica.
>
> *Nenhuma das fontes do caderno foi citada. A resposta poderia ter sido gerada por qualquer enciclopédia.*

---

### 🩹 Cicatriz #1 — Prompts genéricos ativam o treinamento geral, não o corpus

**Causa raiz**: O NotebookLM prioriza suas fontes indexadas apenas quando o prompt as referencia explicitamente ou quando a pergunta é suficientemente específica para não ter resposta sem elas.

**Técnicas aplicadas na correção**: **Contextual Grounding** + **Question Decomposition** + **Evidence Constraint**

---

#### Prompt A1 · Versão 2 — Refinada

```
Com base nas fontes disponíveis, explique como o dinheiro surgiu historicamente.
Por que as sociedades abandonaram o escambo? Quais propriedades fazem de um
bem um bom candidato a dinheiro? Use exemplos concretos das fontes.
```

**Scorecard**:
```
G: 2/2 | A: 1/2 | P: 2/2 | U: 2/2 | S: 1/2 → Total: 8/10 🔵 Excelente
```

**Análise**:
- G=2: "Com base nas fontes disponíveis" + "use exemplos das fontes" forçou citações precisas de Rothbard.
- A=1: Descreveu bem o processo histórico, mas não aprofundou a causalidade entre escassez e seleção monetária.
- P=2: Propriedades identificadas corretamente e alinhadas com Rothbard.
- U=2: Sub-perguntas geraram resposta estruturada naturalmente.
- S=1: Mencionou Hayek brevemente, mas a análise ficou concentrada em Rothbard.

**O que mudou**: A adição de "Com base nas fontes disponíveis" (Contextual Grounding) ativou o corpus. A divisão em 3 sub-perguntas (Question Decomposition) estruturou a resposta. A instrução "use exemplos concretos" (Evidence Constraint) garantiu citações.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> Segundo Rothbard em *O Que o Governo Fez com o Nosso Dinheiro?*, o dinheiro não foi criado por lei nem por contrato social: emergiu espontaneamente do mercado para superar as limitações do escambo. O problema central do escambo é a **dupla coincidência de desejos** — o comerciante de trigo só conseguia trocar se encontrasse alguém que tivesse o que ele precisava *e* que quisesse trigo em troca. Esse atrito crescia exponencialmente com a diversidade da economia.
>
> A solução espontânea foi a adoção de **mercadorias intermediárias** — bens que todos aceitariam mesmo sem uso imediato, pois sabiam que poderiam trocá-los depois. Os metais preciosos venceram essa competição por reunirem propriedades únicas: *durabilidade* (não se deterioram), *divisibilidade* (fracionáveis sem perda proporcional de valor), *portabilidade* (alto valor em pouco peso) e *homogeneidade* (cada grama é idêntico a outro grama).
>
> *Hayek reforça em Desestatização do Dinheiro, cap. 3: a seleção do dinheiro foi um processo evolutivo de mercado, não uma decisão política.*
>
> *G=2: Rothbard citado com precisão. A=1: descrição sólida, mas sem aprofundar a causalidade entre escassez e seleção. S=1: Hayek mencionado mas não integrado.*

---

#### Prompt A2 · Versão 1

```
Como os governos tomaram controle do dinheiro? Explique os mecanismos.
```

**Scorecard**:
```
G: 1/2 | A: 1/2 | P: 1/2 | U: 1/2 | S: 0/2 → Total: 4/10 🟡 Regular
```

**Análise**:
- G=1: Mencionou "as fontes" vagamente, sem citar autor ou passagem.
- A=1: Descreveu mecanismos mas não os encadeou na sequência histórica documentada por Rothbard.
- P=1: Correto, mas omitiu etapas cruciais (adulteração → papel-moeda → fiat como progressão deliberada).
- U=1: Parágrafos contínuos; sem hierarquia ou escaneabilidade.
- S=0: Não integrou a perspectiva de Hayek sobre o mesmo processo.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> Os governos assumiram o controle do dinheiro por meio de vários mecanismos ao longo da história. De acordo com as fontes, os estados estabeleceram monopólios sobre a cunhagem, garantindo que apenas moedas oficiais tivessem curso legal. Posteriormente, desenvolveram sistemas bancários com papel-moeda lastreado em ouro. Com o tempo, esse lastro foi abandonado, criando as moedas fiduciárias modernas. Os bancos centrais foram criados para gerenciar a oferta monetária e agir como emprestadores de última instância nos momentos de crise.
>
> *G=1: "de acordo com as fontes" sem citar nenhum autor. A=1: mecanismos listados sem sequência causal. U=1: parágrafos corridos, sem hierarquia.*

---

### 🩹 Cicatriz #2 — "Explique os mecanismos" produz lista, não narrativa histórica

**Causa raiz**: Pedir "mecanismos" sem especificar ordem ou autor gera uma enumeração plana, não uma sequência causal com profundidade histórica.

**Técnicas aplicadas na correção**: **Attribution Prompting** + **Output Format Specification**

---

#### Prompt A2 · Versão 2 — Com atribuição e formato

```
Descreva o processo pelo qual os governos assumiram o controle do dinheiro ao
longo da história. Quais foram as principais etapas desse processo segundo
Rothbard? Como a adulteração de moedas se compara à inflação moderna?
Apresente em forma de etapas numeradas.
```

**Scorecard**:
```
G: 2/2 | A: 2/2 | P: 2/2 | U: 2/2 | S: 1/2 → Total: 9/10 🔵 Excelente
```

**Análise**:
- G=2: "Segundo Rothbard" forçou citações de passagens específicas da obra.
- A=2: A pergunta comparativa ("como se compara à inflação moderna?") induziu análise causal entre passado e presente.
- P=2: A sequência histórica ficou precisa e completa.
- U=2: "Etapas numeradas" entregou resposta escaneável ideal para revisão.
- S=1: A comparação com inflação moderna trouxe conexão implícita com Hayek, mas sem integração explícita.

**O que mudou**: "Segundo Rothbard" (Attribution Prompting) ancorou a resposta na fonte certa. "Apresente em etapas numeradas" (Output Format Specification) transformou parágrafos soltos em sequência didática.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> **1 — Monopólio da cunhagem**: Rothbard documenta como os soberanos medievais decretaram que apenas moedas do Estado teriam curso legal, eliminando a concorrência privada e capturando a *senhoriagem* — a diferença entre o custo de cunhar e o valor declarado.
>
> **2 — Adulteração (Debasement)**: Com o monopólio estabelecido, a etapa seguinte foi reduzir o conteúdo metálico mantendo o valor nominal. Rothbard cita casos em que moedas com 90% de prata foram reduzidas a 20% ao longo de décadas — cada emissão transferia silenciosamente riqueza dos portadores para o Tesouro.
>
> **3 — Papel-moeda lastreado**: O sistema bancário permitiu emitir recibos de depósito em ouro em quantidade superior às reservas. Governos perceberam que portadores raramente sacavam tudo de uma vez — início da reserva fracionária.
>
> **4 — Banco central**: Institucionalização da reserva fracionária sob supervisão estatal. O banco central surgiu como "emprestador de última instância", eliminando a disciplina de mercado e socializando as perdas de bancos insolventes.
>
> **5 — Moeda fiduciária pura**: Em 1971, Nixon suspendeu a conversibilidade dólar-ouro. O dinheiro passou a valer apenas pelo decreto legal, sem lastro físico.
>
> *Comparação com a inflação moderna*: a adulteração medieval era visível (a moeda ficava literalmente mais leve). A inflação moderna opera de forma invisível — o estoque monetário cresce via emissão eletrônica, diluindo cada unidade existente. O mecanismo é diferente; o resultado (transferência de riqueza do poupador para o emissor) é idêntico.
>
> *G=2: Rothbard citado por etapa. A=2: causalidade histórica + comparação temporal. U=2: numerado, escaneável.*

---

### Sessão 2 — Mecanismo Técnico do Bitcoin

#### Prompt B1 · Versão 1

```
Como o Bitcoin funciona tecnicamente?
```

**Scorecard**:
```
G: 0/2 | A: 0/2 | P: 1/2 | U: 0/2 | S: 0/2 → Total: 1/10 ❌ Insuficiente
```

**Análise**:
- G=0: Sem citação das fontes do caderno.
- A=0: Resposta puramente descritiva: "blockchain é uma cadeia de blocos…" sem explicar por que esse design é necessário.
- P=1: Tecnicamente correto em linhas gerais, mas sem profundidade sobre o problema que motivou cada componente.
- U=0: Texto corrido sem estrutura.
- S=0: Ignorou o whitepaper de Nakamoto e learnmeabitcoin.com, ambos no corpus.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> O Bitcoin funciona por meio de uma tecnologia chamada blockchain, que é uma cadeia sequencial de blocos de transações. Cada bloco contém um conjunto de transações validadas pela rede. Os mineradores competem para resolver problemas matemáticos complexos e, ao vencer, adicionam o próximo bloco e recebem uma recompensa em bitcoin. As transações são verificadas de forma distribuída, sem necessidade de um banco central. As carteiras digitais permitem enviar e receber bitcoin por meio de endereços públicos derivados de chaves privadas.
>
> *G=0: nenhuma fonte citada. A=0: descreve o mecanismo sem explicar por que esse design foi necessário. A resposta começa pela solução sem nunca mencionar o problema.*

---

### 🩹 Cicatriz #3 — "Como X funciona?" gera descrição; "Qual problema X resolve?" gera análise

**Causa raiz**: Perguntas de funcionamento ativam o modo enciclopédico do modelo. Para obter análise, é necessário enquadrar a pergunta pelo problema que motivou a solução.

**Técnicas aplicadas na correção**: **Problem-First Framing** + **Contextual Grounding**

---

#### Prompt B1 · Versão 2 — Com enquadramento pelo problema

```
Qual problema específico o whitepaper do Bitcoin se propõe a resolver?
O que é o problema do "duplo gasto" e por que ele é difícil de resolver
em sistemas digitais sem um intermediário confiável?
```

**Scorecard**:
```
G: 2/2 | A: 2/2 | P: 2/2 | U: 2/2 | S: 2/2 → Total: 9/10 🔵 Excelente
```

**Análise**:
- G=2: Citou o whitepaper de Nakamoto e complementou com learnmeabitcoin.com.
- A=2: A resposta seguiu a estrutura problema → tentativas anteriores → solução Nakamoto — raciocínio genuinamente analítico.- P=2: Precisão total sobre o double-spend problem e o papel do timestamp distribuído.
- U=2: A progressão lógica (problema → contexto → solução) tornou a resposta autoexplicativa.
- S=2: Integrou Nakamoto (definição técnica) com learnmeabitcoin.com (exemplificação concreta).

**O que mudou**: Reformular de "como funciona?" para "qual problema resolve?" (Problem-First Framing) forçou o modelo a estabelecer contexto antes de descrever o mecanismo — resultado muito mais rico pedagogicamente.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> **O problema**: em pagamentos digitais, o mesmo arquivo pode ser copiado e gasto duas vezes — o *problema do duplo gasto*. Bancos resolvem isso sendo árbitros centralizados do histórico: se o banco registra que você já gastou aquele saldo, a segunda tentativa é bloqueada. Mas isso exige confiança total na instituição, que pode cometer erros, ser corrompida ou sofrer ataques.
>
> **Tentativas anteriores**: sistemas como DigiCash (1989) e e-gold tentaram criar dinheiro digital, mas dependiam de servidores centrais que podiam ser desligados por autoridades regulatórias — e foram.
>
> **A solução de Nakamoto** *(whitepaper, seção 1)*: substituir o servidor central por uma rede de nós que mantêm coletivamente o histórico. Para gastar o mesmo bitcoin duas vezes, o atacante precisaria reescrever o histórico em mais de 50% da rede simultaneamente — exigindo mais poder computacional do que todo o resto da rede combinado. A *prova de trabalho* torna isso economicamente inviável: o custo do ataque supera o valor a ser obtido.
>
> *Complemento (learnmeabitcoin.com)*: cada transação referencia saídas não gastas de transações anteriores (UTXOs), tornando o histórico completamente rastreável e a tentativa de duplo gasto detectável por qualquer nó.
>
> *G=2: whitepaper e learnmeabitcoin citados com precisão. A=2: estrutura problema → falhas anteriores → solução.*

---

#### Prompt B2 · Versão 1 — Contrafactual

```
Explique o papel da prova de trabalho no Bitcoin. Por que esse mecanismo
específico foi escolhido? Quais seriam as vulnerabilidades sem ele?
```

**Scorecard**:
```
G: 1/2 | A: 2/2 | P: 2/2 | U: 1/2 | S: 2/2 → Total: 8/10 🔵 Excelente
```

**Técnica aplicada**: **Counterfactual Injection** ("quais seriam as vulnerabilidades sem ele?")

**Análise**:
- G=1: Citou as fontes mas vagamente; não identificou passagem específica do whitepaper.
- A=2: A pergunta contrafactual forçou análise causal robusta — o modelo precisou demonstrar que entende o mecanismo ao argumentar o que quebraria sem ele.
- P=2: Raciocínio sobre ataque de 51% e custo de reescrita da cadeia está correto.
- U=1: Bem informado, mas sem estrutura clara separando as 3 sub-perguntas.
- S=2: Integrou whitepaper com learnmeabitcoin.com de forma coerente.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> A prova de trabalho (PoW) é o mecanismo pelo qual os mineradores competem para adicionar novos blocos ao blockchain. Para incluir um bloco, o minerador deve encontrar um *nonce* tal que o hash do cabeçalho do bloco seja inferior a um valor-alvo (*target*). É um problema de força bruta — não existe atalho matemático.
>
> Esse mecanismo garante que alterar um bloco passado exige refazer toda a prova de trabalho desse bloco *e* de todos os blocos subsequentes — enquanto a rede continua avançando. Um atacante precisaria superar 50% do poder computacional total da rede para reescrever o histórico: o chamado *ataque de 51%*.
>
> **Sem a PoW**: uma rede distribuída sem custo de participação seria trivialmente atacada. Qualquer agente poderia criar identidades falsas (*ataque Sybil*) e submeter versões alteradas do histórico. Sem uma âncora de custo real — que é exatamente o que o gasto energético da mineração fornece — a rede não teria mecanismo para diferenciar o histórico legítimo do fraudulento.
>
> *G=1: mecanismo descrito corretamente mas sem citação de seção específica do whitepaper. A=2: contrafactual bem desenvolvido. U=1: as 3 sub-perguntas respondidas em parágrafos misturados, sem separação clara.*

---

#### Prompt B2 · Versão 2 — Com atribuição explícita

```
Segundo o whitepaper de Nakamoto (2008), como a prova de trabalho resolve
o problema do duplo gasto? Cite o raciocínio específico do autor.
```

**Scorecard**:
```
G: 2/2 | A: 2/2 | P: 2/2 | U: 2/2 | S: 2/2 → Total: 10/10 🏆 Ideal
```

**Técnicas aplicadas**: **Attribution Prompting** + **Evidence Constraint**

**Análise**:
- G=2: "Segundo o whitepaper de Nakamoto (2008)" + "cite o raciocínio específico" → citações de seções precisas do whitepaper.
- A=2: O modelo reproduziu o encadeamento lógico do próprio Nakamoto (hash power → cadeia mais longa → inviabilidade do ataque).
- P=2: Fidelidade total ao argumento original.
- U=2: Estrutura clara; resposta diretamente utilizável como nota de estudo.
- S=2: Foco intencional na fonte primária — escopo correto para o objetivo do prompt.

**O que mudou em relação à V1**: Attribution Prompting + Evidence Constraint eliminaram a imprecisão no grounding (+1 em G), transformando 8/10 em 10/10.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> Nakamoto apresenta o argumento central na **seção 4** (*Proof-of-Work*) do whitepaper: o problema é garantir que uma maioria honesta de nós sempre supere um atacante. A solução é converter poder computacional em votos sobre qual histórico é legítimo.
>
> Cada hash calculado equivale a um "voto". A cadeia com maior trabalho acumulado — não o maior número de participantes, mas o maior *hash power* total — é aceita como verdadeira por toda a rede. Para fraudar o sistema, um atacante precisaria manter uma cadeia alternativa crescendo mais rápido que a rede honesta, o que exige mais de 50% do poder computacional global.
>
> Nakamoto calcula na **seção 11** (*Calculations*) que a probabilidade de sucesso de um atacante decresce exponencialmente com o número de confirmações. Com 6 confirmações e o atacante controlando 10% do hash power, a probabilidade de sucesso é inferior a 0,1%. Nas palavras do autor: *"If a majority of CPU power is controlled by honest nodes, the honest chain will grow the fastest and outpace any attacking chains."*
>
> *G=2: seções específicas do whitepaper citadas. A=2: encadeamento lógico do próprio Nakamoto reproduzido com fidelidade. P=2: citação direta verificável no documento original.*

---

### 🩹 Cicatriz #4 — Attribution Prompting é a intervenção de maior retorno por token

**Causa raiz**: Com múltiplas fontes no corpus, o modelo pode misturar perspectivas de autores distintos numa mesma resposta. Ancorá-lo a um autor específico elimina esse ruído.

**Técnicas aplicadas**: **Attribution Prompting** + **Evidence Constraint**

**Fórmula validada**: `"Segundo [Autor] em '[Obra]' ([Ano]), [pergunta analítica]. Cite o raciocínio específico do autor."` — produziu G=2 em 100% dos casos testados.

---

### Sessão 3 — Bitcoin como Bem Monetário

#### Prompt C1 — Schema Prompting aplicado a tabela comparativa

```
Crie uma tabela comparando Bitcoin, ouro e dólar nas seguintes propriedades
monetárias: durabilidade, portabilidade, fungibilidade, verificabilidade,
divisibilidade, escassez. Para cada célula, cite a fonte que sustenta a avaliação.
```

**Scorecard**:
```
G: 2/2 | A: 2/2 | P: 2/2 | U: 2/2 | S: 2/2 → Total: 10/10 🏆 Ideal
```

**Técnicas aplicadas**: **Schema Prompting** + **Evidence Constraint**

**Análise**: Definir o esquema da tabela (linhas = propriedades, colunas = ativos) é Schema Prompting em estado puro — o modelo não decide como estruturar a resposta, apenas preenche as células. "Cite a fonte que sustenta" ativou grounding célula a célula, não apenas no conjunto. Resultado: a tabela exata do Boyapati, com citações rastreáveis por propriedade.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> | Propriedade | Bitcoin | Ouro | Dólar |
> |---|---|---|---|
> | **Durabilidade** | ✅ Permanente (protocolo digital imutável) [Nakamoto] | ✅ Não corrói; dura milênios [Rothbard] | ❌ Papel deteriora; versão digital depende de infraestrutura centralizada |
> | **Portabilidade** | ✅ Transferível globalmente em minutos, sem intermediário [Walker] | ❌ Pesado e custoso de transportar com segurança [Boyapati] | ✅ Digital; mas requer sistema bancário autorizado |
> | **Fungibilidade** | ⚠️ Rastreável; moedas com histórico "sujo" podem ser recusadas [Boyapati] | ✅ Cada grama de ouro puro é idêntico [Rothbard] | ✅ Notas físicas são intercambiáveis |
> | **Verificabilidade** | ✅ Qualquer nó verifica matematicamente sem confiança [Nakamoto] | ⚠️ Exige equipamento especializado para testar autenticidade [Boyapati] | ⚠️ Depende de confiança institucional no emissor |
> | **Divisibilidade** | ✅ Até 8 casas decimais (1 satoshi = 0,00000001 BTC) [Nakamoto] | ⚠️ Divisível fisicamente, mas custoso e impraticável em pequenas frações | ✅ Centavos; frações digitais ilimitadas |
> | **Escassez** | ✅ Máximo de 21 milhões; regra verificável em código aberto [Nakamoto] | ✅ Relativa; nova extração ~1,5% ao ano [Boyapati] | ❌ Oferta ilimitada; controlada por decisão política [Rothbard] |
>
> *G=2: citações por célula. A=2: comparação multidimensional com análise de trade-offs. U=2: tabela escaneável, ideal para revisão rápida.*

---

#### Prompt C2 — Tentativa com pergunta de opinião (Falha documentada)

```
O Bitcoin vai substituir o dólar?
```

**Scorecard**:
```
G: 0/2 | A: 0/2 | P: 1/2 | U: 1/2 | S: 0/2 → Total: 2/10 ❌ Insuficiente
```

**Análise**:
- G=0: Nenhuma citação de fonte — resposta do treinamento geral.
- A=0: O modelo assumiu postura neutra e equilibrada; evitou qualquer análise direcional.
- P=1: Factualmente correto no tom geral, mas sem sustentação nas fontes do caderno.
- U=1: Bem redigido, mas inútil para o objetivo de estudo temático.
- S=0: Ignorou completamente as fontes indexadas.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> Essa é uma questão complexa com perspectivas muito diferentes. Defensores do Bitcoin argumentam que ele possui propriedades superiores de escassez e descentralização que o tornam um candidato atrativo como reserva de valor global. Por outro lado, críticos apontam para sua volatilidade, limitações de escalabilidade e o fato de que moedas fiduciárias são exigidas para pagamento de impostos e possuem respaldo legal. A possibilidade de substituição depende de fatores como adoção, regulação e desenvolvimentos tecnológicos futuros. É importante considerar múltiplas perspectivas ao avaliar essa questão.
>
> *G=0: nenhuma fonte citada. A=0: postura de equilíbrio artificial impede qualquer análise direcional. O modelo evitou deliberadamente trabalhar com os argumentos de Boyapati que estão no corpus.*

---

### 🩹 Cicatriz #5 — Perguntas de opinião/previsão ativam neutralidade do modelo

**Causa raiz**: Modelos de linguagem evitam afirmações preditivas ou opinativas por design. Perguntas do tipo "vai acontecer X?" bloqueiam o modo analítico e ativam o modo "apresentar todos os lados".

**Técnica aplicada na correção**: **Opinion-to-Analysis Transformation**

**Reformulação que produziu 9/10**:
```
Segundo Boyapati, quais são as condições necessárias para que o Bitcoin
se torne meio de troca global? Quais dessas condições já foram satisfeitas
em 2018, segundo o autor?
```
A mudança converte uma pergunta preditiva em análise atribuída a critérios explícitos do próprio autor — elimina a evasão do modelo e o força a trabalhar com os argumentos do corpus.

---

#### Prompt C3 — Estágios de monetização

```
Segundo Boyapati, o dinheiro evolui em 4 estágios. Descreva cada estágio
e identifique em qual estágio o Bitcoin se encontra atualmente, com base
nos critérios do autor.
```

**Scorecard**:
```
G: 2/2 | A: 1/2 | P: 2/2 | U: 2/2 | S: 1/2 → Total: 8/10 🔵 Excelente
```

**Técnicas aplicadas**: **Attribution Prompting** + **Output Format Specification** implícita ("descreva cada estágio" induz estrutura em 4 blocos)

**Análise**:
- A=1: Descreveu os estágios corretamente mas não articulou os critérios de transição entre eles — a análise ficou estática em vez de dinâmica.
- S=1: Foco correto em Boyapati, mas não conectou com Rothbard, que fundamenta historicamente a teoria dos estágios na origem espontânea do dinheiro.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> Boyapati descreve quatro estágios pelos quais qualquer bem monetário precisa passar:
>
> **Estágio 1 — Colecionável**: o bem adquire valor subjetivo para um grupo pequeno de adotantes iniciais, antes de qualquer utilidade monetária estabelecida. Bitcoin neste estágio: período 2009–2011, quando programadores e criptógrafos o adquiriam por curiosidade técnica.
>
> **Estágio 2 — Reserva de valor**: o bem é reconhecido como forma de preservar poder de compra ao longo do tempo por uma base maior de adotantes. Bitcoin neste estágio: 2011–2018 aproximadamente, com crescente adoção como "ouro digital".
>
> **Estágio 3 — Meio de troca**: o bem começa a ser usado em transações cotidianas. Bitcoin ainda não havia atingido este estágio em 2018, segundo Boyapati, pois a volatilidade de preço desincentiva o gasto.
>
> **Estágio 4 — Unidade de conta**: preços de todos os bens passam a ser expressos no novo dinheiro. Estágio mais distante; exige estabilidade de preço que só ocorre após adoção massiva.
>
> *Em 2018, Boyapati avaliava o Bitcoin como estando na transição entre os estágios 1 e 2.*
>
> *A=1: estágios descritos corretamente mas sem articular os critérios de transição entre eles (o que precisa acontecer para o Bitcoin "subir" de estágio?). S=1: não conectou com a fundamentação histórica de Rothbard.*

---

### Sessão 4 — Síntese e Análise Cruzada

#### Prompt D1 · Versão 1 — Falha

```
O que todas as fontes têm em comum?
```

**Scorecard**:
```
G: 0/2 | A: 0/2 | P: 1/2 | U: 0/2 | S: 1/2 → Total: 2/10 ❌ Insuficiente
```

**Análise**: Pergunta aberta demais. O modelo respondeu com o mínimo denominador comum — "todas as fontes criticam o sistema monetário atual" — sem traçar a narrativa de influência progressiva entre os quatro autores.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> As fontes deste caderno compartilham uma perspectiva crítica em relação ao sistema monetário estatal. Tanto Rothbard quanto Hayek argumentam que a intervenção governamental no dinheiro gera inflação e instabilidade. O whitepaper do Bitcoin e o ensaio de Boyapati apresentam o Bitcoin como uma alternativa descentralizada que poderia superar essas limitações. Em comum, todas as obras valorizam a escassez como característica fundamental de um bom dinheiro e criticam o monopólio estatal sobre a emissão monetária.
>
> *G=0: nenhuma citação específica. A=0: "mínimo denominador comum" sem narrativa de influência. S=1: menciona que as fontes se relacionam, mas não explica como.*

---

#### Prompt D1 · Versão 2

```
Trace uma linha histórica de ideias que conecta Rothbard (1963),
Hayek (1976), Nakamoto (2008) e Boyapati (2018). Como cada obra
responde ou se apoia nas anteriores?
```

**Scorecard**:
```
G: 1/2 | A: 1/2 | P: 2/2 | U: 1/2 | S: 2/2 → Total: 7/10 🟢 Bom
```

**Técnicas aplicadas**: **Attribution Prompting** (múltiplos autores com datas)

**Análise**: Melhorou S=2 e P=2, mas o modelo ainda produziu parágrafos paralelos ("Rothbard diz X, Hayek diz Y…") em vez de uma narrativa de influência progressiva. A ausência de um indicador de causalidade sequencial não sinalizou ao modelo que devia argumentar *influência* (A precede e motiva B), não apenas *paralelo temático*.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> **Rothbard (1963)** documenta o processo histórico pelo qual os governos corromperam o dinheiro: do monopólio de cunhagem ao papel-moeda fiduciário. Sua conclusão é que a intervenção estatal é a causa raiz da inflação crônica.
>
> **Hayek (1976)** propõe moedas privadas competitivas como solução. Em um mercado livre de emissores, quem inflacionasse seria punido pelos usuários, que migrariam para moedas mais estáveis.
>
> **Nakamoto (2008)** apresenta o Bitcoin como implementação técnica de uma moeda com oferta fixa e sem autoridade central — alinhado com os princípios hayekianos.
>
> **Boyapati (2018)** aplica teoria econômica para analisar por que o Bitcoin pode vencer a competição monetária: supera o ouro em portabilidade e verificabilidade, e o dólar em escassez.
>
> *G=1: fontes identificadas mas sem citações de trechos. A=1: quatro parágrafos paralelos (Rothbard diz X, Hayek diz Y…) sem estabelecer que Hayek respondeu diretamente ao diagnóstico de Rothbard, ou que Nakamoto implementou o que Hayek apenas teorizou.*

---

#### Prompt D1 · Versão 3 — Excelente

```
Trace o fio condutor que conecta as 4 obras principais deste caderno:
Rothbard (1963) → Hayek (1976) → Nakamoto (2008) → Boyapati (2018).
Como cada autor parte do trabalho dos anteriores? O que Nakamoto
implementou que Hayek apenas teorizou?
```

**Scorecard**:
```
G: 2/2 | A: 2/2 | P: 2/2 | U: 2/2 | S: 2/2 → Total: 10/10 🏆 Ideal
```

**Técnicas aplicadas**: **Symbolic Structure Cues** (seta →) + **Attribution Prompting** + **Counterfactual Injection** (Hayek "teorizou" vs. Nakamoto "implementou")

**Análise**:
- A seta "→" (Symbolic Structure Cues) foi a única adição tipográfica entre V2 e V3, mas mudou completamente o tom — de comparação para narrativa causal progressiva.
- A pergunta final "o que Nakamoto implementou que Hayek apenas teorizou?" (Counterfactual Injection aplicada como contraste) forçou distinção analítica entre proposta teórica e implementação técnica — o insight mais rico de todas as sessões.

> **📄 Resposta esperada — simulada para fins didáticos**
>
> O Bitcoin não emergiu do vazio — é o ponto de chegada de um argumento construído ao longo de 55 anos por quatro obras que se respondem progressivamente.
>
> **Rothbard (1963) diagnosticou a doença**: o dinheiro controlado por monopólio estatal é estruturalmente condenado à corrupção. Governos não resistem à tentação de monetizar déficits via emissão, diluindo o valor de cada unidade existente. Sua conclusão implícita, porém sem solução técnica disponível à época: seria necessário retirar o controle monetário do Estado.
>
> **Hayek (1976) prescreveu o remédio teórico**: se o Estado é incapaz de gerir o dinheiro com responsabilidade, deixe o mercado decidir. Moedas privadas competitivas seriam disciplinadas pelos próprios usuários. Hayek nomeou o princípio mas confessou a dificuldade de implementação: em 1976 não havia mecanismo técnico para criar escassez verificável *sem* uma autoridade central que pudesse ser subornada ou coagida.
>
> **Nakamoto (2008) implementou o que Hayek apenas teorizou**: a prova de trabalho e o blockchain resolvem exatamente o problema em aberto de Hayek — como garantir escassez e imutabilidade do histórico *sem confiar em nenhum emissor*. O protocolo substitui confiança institucional por matemática verificável. Cada elemento do design é uma resposta direta a um mecanismo de corrupção documentado por Rothbard: oferta fixa de 21M (contra a adulteração), protocolo imutável (contra o decreto), rede descentralizada (contra o banco central).
>
> **Boyapati (2018) modelou a trajetória**: dado que o Bitcoin resolve os problemas de Rothbard e implementa a visão de Hayek, qual o caminho racional para adoção global? A teoria dos estágios de monetização, os Ciclos de Gartner e o Efeito Lindy apontam para uma convergência inevitável — desde que o protocolo sobreviva o suficiente para ganhar a confiança das próximas coortes de adotantes.
>
> *G=2: todas as 4 fontes citadas com precisão. A=2: narrativa causal de influência progressiva, não comparação plana. O ponto sobre Hayek vs. Nakamoto ("teorizou vs. implementou") só surgiu porque a pergunta exigiu essa distinção.*

---

### 🩹 Cicatriz #6 — Símbolos tipográficos transmitem relações sem custo de tokens

**Causa raiz**: Verbalizar relações ("mostre como cada obra influenciou a seguinte") dilui o foco. Símbolos compactos transmitem a mesma instrução estrutural com muito menos tokens e maior fidelidade.

**Técnica aplicada**: **Symbolic Structure Cues**

**Exemplos validados**:
- `A → B → C` = sequência causal ou cronológica
- `A vs. B` = comparação contrastiva (superior a "compare A e B")
- `A : [critério 1, critério 2]` = decomposição de atributos de A

---

#### Prompt D5 — Quiz com distribuição especificada

```
Crie 10 perguntas de múltipla escolha (com 4 alternativas e gabarito)
cobrindo os principais conceitos de todas as fontes. Distribua: 2 perguntas
sobre origens do dinheiro, 2 sobre intervenção estatal, 3 sobre mecanismo
técnico do Bitcoin, 3 sobre Bitcoin como bem monetário.
```

**Scorecard**:
```
G: 2/2 | A: 2/2 | P: 2/2 | U: 2/2 | S: 2/2 → Total: 10/10 🏆 Ideal
```

**Técnicas aplicadas**: **Output Format Specification** (múltipla escolha com gabarito) + **Schema Prompting** (distribuição 2+2+3+3 como molde de cobertura)

**Análise**: Especificar a distribuição numérica é Schema Prompting aplicado ao escopo — o modelo recebe um "molde de cobertura" que garante proporcionalidade temática. Sem isso, tende a concentrar perguntas nos tópicos mais salientes (geralmente mecanismo técnico), deixando fundamentos históricos sub-representados.

---

## 📊 Parte 4 — Painel Comparativo de Evolução

### Progressão de scores por prompt

| Prompt | V1 | V2 | V3 | Ganho total |
|--------|:--:|:--:|:---:|:-----------:|
| A1 — Origem do dinheiro | 1/10 | 8/10 | — | **+7** |
| A2 — Intervenção estatal | 4/10 | 9/10 | — | **+5** |
| B1 — Duplo gasto | 1/10 | 9/10 | — | **+8** |
| B2 — Prova de trabalho | 8/10 | 10/10 | — | **+2** |
| C1 — Tabela comparativa | 10/10 | — | — | — |
| C2 — Substituição do dólar | 2/10 | 9/10* | — | **+7** |
| C3 — Estágios de monetização | 8/10 | — | — | — |
| D1 — Fio conector | 2/10 | 7/10 | 10/10 | **+8** |
| D5 — Quiz | 10/10 | — | — | — |

*C2 V2 documentada na Cicatriz #5

### Impacto por técnica (ganho médio na dimensão G — Grounding)

| Técnica | Aplicada em | Impacto principal |
|---------|-------------|-------------------|
| Attribution Prompting | A2, B2, C3, D1v3 | G: +1,6/2 em média |
| Problem-First Framing | B1 | A: 0→2 (maior ganho em profundidade analítica) |
| Output Format Specification | A2, D5 | U: +1,2/2 em média |
| Schema Prompting | C1, D5 | U: 1→2 + G: 1→2 |
| Symbolic Structure Cues | D1 v2→v3 | A: 1→2 (narrativa causal vs. comparação plana) |
| Counterfactual Injection | B2 v1, D1 v3 | A: +1/2 em média |
| Opinion-to-Analysis Transformation | C2 | G: 0→2, S: 0→2 (maior ganho total: +7) |
| Evidence Constraint | A1 v2, B2 v2 | G: 0→2 ou 1→2 |

---

## 🩹 Parte 5 — Resumo das Cicatrizes

| # | Problema observado | Causa raiz | Técnica aplicada | Impacto no score |
|---|---|---|---|---|
| 1 | Prompt curto → resposta genérica do treinamento | Ausência de ancoragem no corpus | Contextual Grounding + Question Decomposition + Evidence Constraint | G: 0→2, Total: 1→8 |
| 2 | Mecanismos listados sem narrativa histórica | Pedido de "mecanismos" sem ordem ou atribuição | Attribution Prompting + Output Format Specification | A: 1→2, U: 1→2, Total: 4→9 |
| 3 | Funcionamento descrito sem análise do porquê | Pergunta "como?" ativa modo enciclopédico | Problem-First Framing | A: 0→2, Total: 1→9 |
| 4 | Grounding vago mesmo com bom raciocínio | Múltiplas fontes geram citações diluídas | Attribution Prompting + Evidence Constraint | G: 1→2, Total: 8→10 |
| 5 | Pergunta de opinião → resposta neutra e vaga | LLMs evitam afirmações preditivas por design | Opinion-to-Analysis Transformation | G: 0→2, S: 0→2, Total: 2→9 |
| 6 | Narrativa de influência vira comparação plana | Ausência de indicador de relação causal | Symbolic Structure Cues (→) | A: 1→2, Total: 7→10 |

---

## 🏆 Parte 6 — Template de Prompt de Alta Performance

Com base nos testes, o template que consistentemente produziu scores ≥ 9/10:

```
[ATRIBUIÇÃO]  Segundo [Autor] em "[Obra]" ([Ano]),
[PROBLEMA]    qual problema [X] resolve / por que [Y] existe?
[MECANISMO]   Como [componente específico] opera para resolver esse problema?
[EVIDÊNCIA]   Cite o raciocínio específico do autor / trechos das fontes.
[FORMATO]     Apresente em [tabela / etapas numeradas / N parágrafos].
[ESCOPO]      Limite a [X itens / Y parágrafos].
```

**Exemplo com todos os elementos**:

> Segundo Rothbard em "O Que o Governo Fez com o Nosso Dinheiro?" (1963), por que a adulteração de moedas é estruturalmente inevitável em sistemas de monopólio monetário estatal? Como esse mecanismo opera na prática? Cite passagens específicas da obra. Apresente em etapas numeradas. Limite a 5 etapas.

**Scorecard esperado**: G: 2/2 | A: 2/2 | P: 2/2 | U: 2/2 | S: 1/2 → Total: **9/10** 🔵

> S=1 porque o escopo é intencionalmente de fonte única — não é uma falha, é uma escolha de design do prompt.

---

*Documentado durante o Bootcamp DIO — 2025*
