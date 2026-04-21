# 🪙 A Revolução do Dinheiro: Por que o Bitcoin surgiu e como ele funciona

> **Desafio de Projeto — Bootcamp DIO**  
> Criação de caderno de estudos temático no Google NotebookLM com engenharia de prompts documentada.

---

## 📌 Tema

**A Revolução do Dinheiro: Por que o Bitcoin surgiu e como ele funciona**

Este projeto investiga a trajetória que conecta a teoria econômica austríaca, as falhas do sistema monetário estatal e o surgimento do Bitcoin como resposta tecnológica e filosófica. O objetivo é compreender não apenas *o que* é o Bitcoin, mas *por que* ele precisava existir.

---

## 🎯 Objetivos de Estudo

Ao final deste caderno de estudos, o estudante será capaz de:

1. **Explicar a origem histórica do dinheiro** — do escambo às moedas-mercadoria, do padrão-ouro ao papel-moeda fiduciário.
2. **Identificar os mecanismos pelos quais governos degradam o dinheiro** — adulteração, inflação, senhoriagem, monopólio de emissão.
3. **Compreender a proposta de Hayek** de moedas privadas competitivas como alternativa ao monopólio estatal (1976).
4. **Descrever o funcionamento técnico do Bitcoin** — transações peer-to-peer, prova de trabalho, blockchain, mineração, chaves criptográficas.
5. **Analisar Bitcoin como reserva de valor** — escassez programada, propriedades monetárias, ciclos de adoção (Gartner), comparação com ouro e moeda fiduciária.
6. **Articular os argumentos favoráveis** ao Bitcoin como evolução monetária e suas implicações para o sistema financeiro global.

---

## 📚 Fontes Curadas

| # | Título | Autor | Ano | Idioma | Formato |
|---|--------|-------|-----|--------|---------|
| 1 | O Que o Governo Fez com o Nosso Dinheiro? | Murray N. Rothbard | 1963 | Português | PDF |
| 2 | Desestatização do Dinheiro | Friedrich A. Hayek | 1976 | Português | PDF |
| 3 | Bitcoin: A Peer-to-Peer Electronic Cash System | Satoshi Nakamoto | 2008 | Inglês | PDF |
| 4 | The Bullish Case for Bitcoin | Vijay Boyapati | 2018 | Inglês | PDF |
| 5 | Learn Me A Bitcoin — Guia de Iniciantes *(compilação)* | Greg Walker | 2015– | Inglês | PDF |

> Todas as fontes são de acesso aberto e gratuito. Os PDFs estão disponíveis na pasta `/fontes/`.  
> ⚠️ A fonte 5 é uma compilação do site [learnmeabitcoin.com](https://learnmeabitcoin.com) gerada para uso no NotebookLM (o site original cobre apenas uma página por URL na indexação).

---

## 📁 Estrutura do Repositório

```
projeto-dio-bitcoin/
│
├── README.md                                                   ← Este arquivo (visão geral do projeto)
├── miniguia.md                                                 ← Mini guia de estudos final
│
├── fontes/
│   ├── a-desestatizacao-do-dinheiro.pdf
│   ├── bitcoin-a-peer-to-peer-electronic-cash-system.pdf
│   ├── o-que-o-governo-fez-com-o-nosso-dinheiro.pdf
│   ├── the-bullish-case-for-bitcoin.pdf
│   └── learnmeabitcoin-guia-iniciantes.pdf                     ← Compilação do site Greg Walker (para NotebookLM)
│
├── prompts/
│   ├── prompts-por-objetivo.md                                 ← Prompts organizados por objetivo de aprendizado
│   └── prompts-avancados.md                                    ← Prompts de síntese e análise cruzada
│
├── respostas/
│   ├── sessao-01-contexto-historico.md
│   ├── sessao-02-mecanismo-tecnico.md
│   ├── sessao-03-bitcoin-reserva-de-valor.md
│   └── sessao-04-sintese-cruzada.md
│
└── processo/
    └── engenharia-de-prompts.md                                ← Documentação do processo + cicatrizes
```

---

## 🔬 Metodologia

### Fase 0 — Configuração do NotebookLM (fazer uma única vez)

1. Acesse [notebooklm.google.com](https://notebooklm.google.com) e faça login com sua conta Google
2. Clique em **"Novo notebook"** e nomeie como: `A Revolução do Dinheiro — Bitcoin`
3. Adicione as 5 fontes clicando em **"+ Adicionar fonte"**:
   - **"Arquivo"** → upload de `a-desestatizacao-do-dinheiro.pdf`
   - **"Arquivo"** → upload de `o-que-o-governo-fez-com-o-nosso-dinheiro.pdf`
   - **"Arquivo"** → upload de `bitcoin-a-peer-to-peer-electronic-cash-system.pdf`
   - **"Arquivo"** → upload de `the-bullish-case-for-bitcoin.pdf`
   - **"Arquivo"** → upload de `learnmeabitcoin-guia-iniciantes.pdf`
4. Aguarde até que **todas as fontes exibam o ícone de check verde** no painel lateral
5. Clique em cada fonte e confirme que o conteúdo foi carregado corretamente

> ⚠️ Não execute nenhum prompt antes de confirmar a indexação completa das 5 fontes. Respostas antes da indexação vêm do treinamento geral, não do corpus.

### Fase 1 a 4 — Execução das Sessões de Prompts

Os prompts estão organizados em **4 sessões temáticas**. Cada sessão possui um arquivo de registro em `/respostas/` com o texto do prompt embutido para cópia direta, a rubrica de avaliação e campos para documentação.

| Sessão | Foco | Arquivo de execução |
|--------|------|---------------------|
| 1 | Contexto histórico e monetário | [`respostas/sessao-01-contexto-historico.md`](./respostas/sessao-01-contexto-historico.md) |
| 2 | Mecanismo técnico do Bitcoin | [`respostas/sessao-02-mecanismo-tecnico.md`](./respostas/sessao-02-mecanismo-tecnico.md) |
| 3 | Bitcoin como bem monetário | [`respostas/sessao-03-bitcoin-reserva-de-valor.md`](./respostas/sessao-03-bitcoin-reserva-de-valor.md) |
| 4 | Síntese e análise cruzada | [`respostas/sessao-04-sintese-cruzada.md`](./respostas/sessao-04-sintese-cruzada.md) |

**Fluxo por prompt:**
1. Abra o arquivo da sessão correspondente
2. Copie o texto do prompt
3. Cole no campo de chat do NotebookLM e envie
4. Cole a resposta no bloco indicado do arquivo
5. Preencha o scorecard (G / A / P / U / S)
6. Registre observações e cicatrizes
7. Se o score for < 7, teste a variação refinada documentada em [`processo/engenharia-de-prompts.md`](./processo/engenharia-de-prompts.md)

### Fase 5 — Finalização do Portfólio

Após completar as 4 sessões:
1. Revise `miniguia.md` e substitua os resumos pelas sínteses que emergiram das melhores respostas
2. Em `processo/engenharia-de-prompts.md`, substitua os blocos **"Resposta esperada (simulada)"** pelas respostas reais que obteve
3. Faça o commit final no GitHub com mensagem: `feat: adiciona respostas reais e finaliza documentação`

### Rubrica de Avaliação

Cada resposta é pontuada em 5 dimensões (0–2 cada), totalizando 10 pontos:

| Dimensão | O que avalia |
|----------|--------------|
| **G** — Grounding | Citou fontes com precisão (autor, obra, trecho)? |
| **A** — Profundidade Analítica | Foi além da descrição? Explicou causas e mecanismos? |
| **P** — Precisão Conceitual | Conceitos corretos e completos, sem distorções? |
| **U** — Usabilidade | Estruturado para revisão (tabela, etapas, escaneável)? |
| **S** — Síntese Cross-source | Integrou múltiplas fontes de forma coerente? |

| Pontuação | Classificação |
|-----------|---------------|
| 0–3 | ❌ Insuficiente — revisar o prompt |
| 4–5 | 🟡 Regular — usar com ressalvas |
| 6–7 | 🟢 Bom — útil para estudo |
| 8–9 | 🔵 Excelente — reutilizável sem ajustes |
| 10 | 🏆 Ideal — guardar como referência |

---

## 📖 Mini Guia de Estudos

O arquivo [`miniguia.md`](./miniguia.md) contém o produto final consolidado:
- ✅ Resumos estruturados das 5 fontes
- ✅ Glossário com 20 termos-chave
- ✅ Linha do tempo conceitual
- ✅ Prompts reutilizáveis para revisão futura

---

## 🛠️ Ferramentas Utilizadas

- [Google NotebookLM](https://notebooklm.google.com) — plataforma de estudo assistido por IA
- [GitHub](https://github.com) — repositório e portfólio
- Markdown — formatação de documentos

---

## 👤 Autor

Projeto desenvolvido como parte do bootcamp da [DIO (Digital Innovation One)](https://www.dio.me/).

---

## 📄 Licença

As fontes primárias pertencem a seus respectivos autores e estão disponíveis publicamente. Os materiais de análise, prompts e documentação produzidos neste repositório estão disponíveis sob licença MIT.
