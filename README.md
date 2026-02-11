# Credit Score - Naive Bayes

Este projeto aplica o algoritmo **Naive Bayes (GaussianNB)** para classificar o **score de crédito** a partir de uma base previamente preparada.  
A ideia principal é treinar o modelo, gerar previsões e avaliar o desempenho com métricas de classificação e **matriz de confusão** (incluindo visualizações).

---

## Estrutura do Projeto
- `Project - Naive Bayes.ipynb` → Notebook principal com todo o fluxo de modelagem e avaliação.
- `DATA/` → Pasta com os arquivos `.csv` usados no projeto:
  - `X_train_balanced.csv`
  - `X_test.csv`
  - `y_train_balanced.csv`
  - `y_test.csv`
- `requirements.txt` → Lista de dependências para rodar o projeto.

---

## Instalação e Setup

1. Clone este repositório:
   ```
   git clone https://github.com/SEU_USUARIO/projeto_credit_score-naive_bayes.git
   cd projeto_credit_score-naive_bayes
   ```

2. Crie e ative um ambiente virtual:
   ```
   python -m venv .venv
   source .venv/bin/activate
   ```
3. Instale as dependências:
   ```
   pip install -r requirements.txt
   ```

## Observações

Este notebook parte do pressuposto de que os dados já passaram por etapas anteriores como:
tratamento, balanceamento de classes, conversão de variáveis categóricas e separação em treino/teste.

Garanta que os arquivos estejam presentes na pasta DATA/ com os mesmos nomes esperados no notebook.
