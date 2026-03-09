# ⚽ Premier League 2024/25 — Análise de Dados com Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Concluído-green)

## 📌 Sobre o Projeto

Projeto de Data Science desenvolvido do zero com dados reais da **Premier League 2024/25**. O objetivo foi explorar estatísticas de jogos, identificar padrões e construir um modelo de Machine Learning capaz de prever o resultado de uma partida com base em dados do primeiro tempo.

Este projeto foi desenvolvido como parte do meu aprendizado em Data Science, com foco em construir um portfólio real e prático.

---

## 🎯 Objetivos

- Coletar e tratar dados reais de futebol
- Realizar análise exploratória (EDA) com visualizações
- Treinar um modelo de classificação para prever resultados
- Simular previsões com dados de jogos hipotéticos

---

## 📊 Principais Insights

- Times da **casa vencem 40.8%** dos jogos — o fator casa é real e significativo
- **Man City e Liverpool** lideram a média de gols marcados em casa
- A maioria dos jogos termina com **2 a 4 gols** no total
- Empates são os resultados mais difíceis de prever (problema clássico do futebol)

---

## 🤖 Modelo de Machine Learning

| Parâmetro | Valor |
|---|---|
| Algoritmo | Random Forest Classifier |
| Acurácia | **64.5%** |
| Features | Gols e chutes do 1º tempo |
| Target | Resultado final (H / D / A) |

> Prever "sempre casa ganha" daria ~40% de acurácia — o modelo supera essa baseline com folga.

---

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- **Pandas** — manipulação e limpeza de dados
- **Matplotlib / Seaborn** — visualizações
- **Scikit-learn** — modelo de Machine Learning

---

## 📁 Estrutura do Projeto

```
premier-league-analysis/
│
├── analise_premier_league.ipynb   # Notebook principal com todo o projeto
├── E0.csv                         # Dataset da Premier League 2024/25
└── README.md                      # Este arquivo
```

---

## 🚀 Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/premier-league-analysis.git
cd premier-league-analysis
```

2. Instale as dependências:
```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
```

3. Abra o notebook:
```bash
jupyter notebook analise_premier_league.ipynb
```

---

## 📥 Fonte dos Dados

Os dados foram obtidos gratuitamente em [football-data.co.uk](https://www.football-data.co.uk/englandm.php), que disponibiliza estatísticas detalhadas de partidas de diversas ligas europeias.

---

## 👤 Autor

Feito com ⚽ e 🐍 como primeiro projeto de Data Science.

> *"Dados não mentem — e o fator casa também não."*
