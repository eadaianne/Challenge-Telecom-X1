# Challenge Telecom X

Desafio da trilha Aprendendo a fazer ETL, programa ONE, turma G9.

## Contexto

Para esse desafio, você foi contratado como assistente de análise de dados na Telecom X e fará parte do projeto **"Churn de Clientes"**. A empresa enfrenta um alto índice de cancelamentos e precisa entender os fatores que levam à perda de clientes.

Seu desafio será coletar, tratar e analisar os dados, utilizando Python e suas principais bibliotecas para extrair insights valiosos. A partir da sua análise, os demais colegas da  equipe de Data Science poderá avançar para modelos preditivos e desenvolver estratégias para reduzir a evasão.

## Passos para a solução

1. **Extração dos dados**
    Importação dos dados em JSON da API da Telecom X.

2. **Exploração inicial**
    Nesta etapa analisamos a estrutura da base de dados para entender:

    - quantidade de registros
    - tipos de variáveis
    - possíveis valores ausentes
    - estrutura das colunas

3. **Normalização dos dados JSON**
    Durante a verificação da qualidade dos dados foi identificado que algumas colunas continham estruturas aninhadas (dicionários), provenientes do formato JSON original da API.

    Para facilitar a análise, os dados foram normalizados utilizando a função `pd.json_normalize()`, que transforma essas estruturas em colunas tabulares.

    Essa etapa é importante para garantir que cada variável esteja representada em uma coluna independente, permitindo análises e manipulações adequadas dos dados.

4. **Verificação e ajuste da qualidade dos dados**
    Antes de iniciar a análise exploratória, é importante verificar a qualidade dos dados disponíveis.

    Nesta etapa são analisados possíveis problemas que possam comprometer a análise, como:

    - valores ausentes
    - registros duplicados
    - inconsistências nos tipos de dados
    - possíveis problemas de formatação
    - categorias inconsistentes

    Esse processo garante que os dados estejam confiáveis para as etapas seguintes da análise.

    **Tratamento de valores ausentes na variável Churn**

    Durante a análise foi identificado que a coluna **Churn** possuía registros com valores vazios.  
    Esses valores não foram detectados inicialmente como nulos, pois estavam representados como strings vazias no dataset.

    Para corrigir esse problema, os espaços em branco foram removidos e os valores vazios foram convertidos para `NaN`.  
    Em seguida, os registros sem informação de churn foram removidos, garantindo maior consistência para a análise.

5. **Criação da variável Contas_Diarias**

    Para enriquecer a análise, foi criada uma nova variável chamada **Contas_Diarias**, que representa o valor médio diário pago pelo cliente.

    Essa variável foi calculada a partir do faturamento mensal (`Charges_Monthly`), dividindo o valor por 30 dias.

    A criação dessa feature permite observar o comportamento de cobrança de forma mais granular e pode ajudar a identificar padrões associados ao churn.

6. **Análise Descritiva dos Dados**

Nesta etapa foi realizada uma análise descritiva das variáveis numéricas do dataset com o objetivo de compreender melhor a distribuição dos dados.

Foram calculadas métricas estatísticas como:

- média
- mediana
- desvio padrão
- valores mínimos e máximos
- quartis

Essas métricas ajudam a identificar padrões gerais no comportamento dos clientes e possíveis valores extremos que possam impactar a análise.

7. **Relatório final**

## Tecnologias utilizadas
- Python
- Pandas
- Seaborn
- Mathplotlib