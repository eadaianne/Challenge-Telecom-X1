# Telecom X — Análise e Previsão de Churn

Projeto desenvolvido no programa **Oracle Next Education (ONE)** com o objetivo de analisar os fatores associados à evasão de clientes (churn) e desenvolver modelos capazes de prever quais clientes possuem maior probabilidade de cancelamento.

A evasão de clientes é um desafio importante para empresas de telecomunicações, pois impacta diretamente a receita e a retenção de clientes.

O projeto foi dividido em **duas etapas principais: análise exploratória e modelagem preditiva.**

---

# Etapa 1 — Análise Exploratória de Dados (EDA)

Nesta etapa foi realizada a preparação e exploração dos dados para identificar padrões associados ao churn.

Principais atividades:

- Importação de dados em JSON a partir de uma API
- Normalização da estrutura dos dados
- Limpeza e tratamento de valores ausentes
- Criação de novas variáveis
- Análise exploratória com visualizações

Principais insights:

- Clientes com **contratos mensais** apresentam maior taxa de evasão
- Clientes com **menor tempo de permanência** cancelam com mais frequência
- **Mensalidades mais altas** estão associadas a maior churn

Notebook:  
`notebooks/telecomX.ipynb`

---

# Etapa 2 — Modelagem Preditiva

Na segunda etapa foram treinados modelos de machine learning para prever a evasão de clientes.

Principais etapas:

- Encoding de variáveis categóricas
- Padronização de dados
- Separação entre treino e teste
- Treinamento de modelos de classificação
- Avaliação de desempenho

Modelos utilizados:

- Regressão Logística
- Random Forest

Os modelos apresentaram **acurácia próxima de 80%**, indicando boa capacidade de identificar padrões de churn.

Notebook:  
`notebooks/telecomX - parte 2.ipynb`

---

# Principais Fatores de Churn

A análise indicou que os fatores mais associados à evasão são:

- Tipo de contrato
- Tempo de permanência do cliente
- Valor da cobrança mensal
- Tipo de serviço de internet

Clientes com **contratos mensais e menor tempo de relacionamento** apresentam maior probabilidade de cancelamento.

---

# Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# Conclusão

A análise de dados e os modelos preditivos permitiram identificar padrões importantes associados à evasão de clientes. Esses resultados podem auxiliar a empresa a desenvolver estratégias de retenção mais eficazes e identificar clientes com maior risco de cancelamento.