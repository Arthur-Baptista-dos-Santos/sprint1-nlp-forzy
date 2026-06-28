# `sprint1-nlp-forzy: Corpus Linguistico de Ativos Industriais`

> Sprint 1 do projeto Forzy · Processamento de Linguagem Natural: construcao do corpus de 30 ativos industriais com NLTK, tokenizacao, stemming (RSLP), lematizacao (spaCy pt_core_news_sm) e glossario tecnico de 200+ termos. Fundacao linguistica do Digital Twin de manutencao preditiva. FIAP 2026.

---

## `Tecnologias`

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![NLTK](https://img.shields.io/badge/NLTK-tokenizacao-green)
![spaCy](https://img.shields.io/badge/spaCy-pt--core--news--sm-9cf)
![Pandas](https://img.shields.io/badge/pandas-DataFrame-purple)
![Colab](https://img.shields.io/badge/Google%20Colab-notebook-F9AB00)
![License](https://img.shields.io/badge/license-MIT-green)

---

## `O que faz`

Constroi a base linguistica do projeto Forzy para processamento de ordens de servico e fichas tecnicas de motores eletricos industriais:

- **Corpus multilayer**: 30 ativos em 10 classes com descricoes em portugues tecnico industrial
- **Tokenizacao**: NLTK `word_tokenize` com tratamento de abreviacoes tecnicas (kW, V, Hz, RPM)
- **Stemming**: RSLP (Removedor de Sufixos da Lingua Portuguesa) otimizado para PT-BR
- **Lematizacao**: spaCy `pt_core_news_sm` com customizacoes para vocabulario industrial
- **Glossario tecnico**: 200+ termos mapeados (PT informal → PT tecnico normalizado)

---

## `Notebooks`

| Arquivo | Descricao |
|---------|---------|
| `sprint1_pln_corpus_1.1.ipynb` | Construcao do corpus: tokenizacao, stemming, lematizacao |
| `sprint1_pln_corpus_1.2.ipynb` | Analise comparativa stemming vs lematizacao + visualizacoes |
| `decisoes_padronizacao.md` | Criterios de normalizacao linguistica adotados |

---

## `Glossario tecnico (amostra)`

| Termo informal | Termo tecnico normalizado |
|---------------|--------------------------|
| "motor quente" | `temperatura_elevada` |
| "barulho estranho" | `ruido_anomalo` |
| "parou de funcionar" | `falha_operacional` |
| "consumindo muito" | `sobrecarga_eletrica` |
| "vibrando muito" | `vibracao_excessiva` |

---

## `Relacao com o projeto Forzy`

```
Sprint 1 NLP (este repo)
    Corpus + Glossario
        |
Sprint 2 NLP (sprint2-nlp-forzy)
    FAISS + Embeddings → MAP=0.954
        |
Digital Twin (digital-twin-assets)
    Interface + Dashboard de sensores
```

---

## `Como executar`

```bash
git clone https://github.com/Arthur-Baptista-dos-Santos/sprint1-nlp-forzy.git
cd sprint1-nlp-forzy
pip install nltk spacy pandas
python -m spacy download pt_core_news_sm
# Abra os notebooks no Colab ou Jupyter
```

---

## `Licenca`

Distribuido sob a licenca MIT.

---

## `Autor`

**Arthur Baptista dos Santos**
RM 565346 · Inteligencia Artificial · FIAP 2025-2026

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Arthur%20Baptista-0077B5?logo=linkedin)](https://linkedin.com/in/arthur-baptista-dos-santos)
[![GitHub](https://img.shields.io/badge/GitHub-Arthur--Baptista--dos--Santos-181717?logo=github)](https://github.com/Arthur-Baptista-dos-Santos)
