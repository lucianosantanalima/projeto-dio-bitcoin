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
| 5 | Learn Me A Bitcoin | Greg Walker | 2015– | Inglês | Web |

> Todas as fontes são de acesso aberto e gratuito. Os PDFs estão disponíveis na pasta `/fontes/`.

---

## 📁 Estrutura do Repositório

```
projeto-dio-bitcoin/
│
├── README.md                          ← Este arquivo (visão geral do projeto)
├── miniguia.md                        ← Mini guia de estudos final
│
├── fontes/
│   ├── a-desestatizacao-do-dinheiro.pdf
│   ├── bitcoin-a-peer-to-peer-electronic-cash-system.pdf
│   ├── o-que-o-governo-fez-com-o-nosso-dinheiro.pdf
│   ├── the-bullish-case-for-bitcoin.pdf
│   └── learnmeabitcoin-url.txt        ← URL da fonte web (Greg Walker)
│
├── prompts/
│   ├── prompts-por-objetivo.md        ← Prompts organizados por objetivo de aprendizado
│   └── prompts-avancados.md           ← Prompts de síntese e análise cruzada
│
├── respostas/
│   ├── sessao-01-contexto-historico.md
│   ├── sessao-02-mecanismo-tecnico.md
│   ├── sessao-03-bitcoin-reserva-de-valor.md
│   └── sessao-04-sintese-cruzada.md
│
└── processo/
    └── engenharia-de-prompts.md       ← Documentação do processo + cicatrizes
```

---

## 🔬 Metodologia

### 1. Configuração do NotebookLM

1. Acesse [notebooklm.google.com](https://notebooklm.google.com) e crie um novo notebook
2. Nomeie como: **"A Revolução do Dinheiro — Bitcoin"**
3. Adicione as fontes na seguinte ordem:
   - Upload dos 4 PDFs da pasta `/fontes/`
   - Adicione via URL: `https://learnmeabitcoin.com/beginners/`
4. Aguarde a indexação completa de todas as fontes antes de iniciar os prompts

### 2. Engenharia de Prompts

Os prompts foram organizados em **4 grupos temáticos**, com variações testadas para cada objetivo:

| Grupo | Foco | Arquivos |
|-------|------|----------|
| A | Contexto histórico e monetário | `prompts/prompts-por-objetivo.md` (seção A) |
| B | Mecanismo técnico do Bitcoin | `prompts/prompts-por-objetivo.md` (seção B) |
| C | Bitcoin como bem monetário | `prompts/prompts-por-objetivo.md` (seção C) |
| D | Síntese e análise cruzada | `prompts/prompts-avancados.md` |

### 3. Documentação

Cada sessão de prompts está documentada em `/respostas/`, incluindo:
- Prompt utilizado e variações testadas
- Avaliação da qualidade da resposta (⭐ 1–5)
- Observações e ajustes realizados
- **"Cicatrizes"** — o que não funcionou e por quê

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
