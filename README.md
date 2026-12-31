# Desafio-bootcamp-detec-o-anomalias
Detecção de Fraudes em Transações Financeiras

1. Sobre o projeto

Este projeto tem como objetivo desenvolver modelos de Machine Learning para identificar possíveis fraudes em transações financeiras, utilizando uma base de dados de cartões de crédito.

O principal desafio é o desbalanceamento das classes, pois a quantidade de transações legítimas é muito superior à quantidade de transações fraudulentas.

Esse desbalanceamento influencia diretamente o treinamento e a avaliação dos modelos. Um modelo pode apresentar uma acurácia elevada simplesmente por classificar a maioria das transações como legítimas, mas ainda assim não conseguir identificar adequadamente as fraudes.

Por esse motivo, foram utilizadas métricas como Recall, Precisão e F1-score, dando maior atenção ao Recall da classe de fraude.

2. Preparação dos dados

Na preparação dos dados, foram realizadas as seguintes etapas:

Importação da base de dados utilizando Pandas.

Análise inicial da distribuição das classes.

Aplicação de Feature Engineering na variável Amount, criando a variável Amount_log por meio de np.log1p().

Separação das variáveis independentes e da variável alvo.

A separação foi realizada da seguinte maneira:

x = df.drop(['Time', 'Amount', 'Class'], axis=1)
y = df['Class']

Posteriormente, os dados foram separados em treinamento e teste, utilizando 80% para treinamento e 20% para teste.

Foi utilizado stratify=y para preservar a proporção das classes nos dois conjuntos.

Um cuidado importante foi realizar o balanceamento somente nos dados de treinamento, mantendo o conjunto de teste com sua distribuição original. Dessa forma, os modelos são avaliados em condições mais próximas das encontradas em situações reais.

3. Técnicas de balanceamento

Foram utilizadas três abordagens para comparar o desempenho dos modelos.

Base original

Treinamento utilizando os dados sem aplicação de técnicas de balanceamento.

Undersampling

Redução da quantidade de registros da classe majoritária (transações legítimas), igualando a quantidade de registros das duas classes no conjunto de treinamento.

Oversampling

Aplicação do SMOTE (Synthetic Minority Over-sampling Technique), que gera exemplos sintéticos da classe minoritária para equilibrar a distribuição dos dados de treinamento.

4. Comparação dos modelos

Para realizar a comparação, foi utilizado o XGBoost nos três cenários, mantendo os mesmos parâmetros e o mesmo conjunto de teste.

As métricas utilizadas foram:

Recall: percentual de fraudes reais identificadas corretamente pelo modelo.

Precisão: percentual das transações classificadas como fraude que realmente eram fraudulentas.

F1-score: média harmônica entre Precisão e Recall.

Resultados

Modelo

Recall

Precisão

F1-score

Original

A preencher

A preencher

A preencher

Undersampling

A preencher

A preencher

A preencher

Oversampling (SMOTE)

A preencher

A preencher

A preencher

A comparação permite avaliar qual técnica apresenta o melhor equilíbrio entre a identificação de fraudes e a quantidade de falsos positivos.

O Recall recebe atenção especial porque, nesse problema, deixar de identificar uma transação fraudulenta pode representar um prejuízo financeiro.

Melhor modelo: A preencher após a execução dos experimentos.

5. Limiar de decisão (Threshold)

O limiar de decisão determina a partir de qual probabilidade uma transação será classificada como fraude.

O valor padrão utilizado pelos classificadores é geralmente 0.5.

Entretanto, esse valor pode ser ajustado conforme a necessidade do problema.

Em um cenário de detecção de fraudes, reduzir o limiar pode aumentar o Recall, permitindo identificar mais transações fraudulentas. Porém, essa alteração também pode aumentar a quantidade de falsos positivos.

O limiar escolhido neste projeto deve ser definido com base na avaliação dos resultados em um conjunto de validação, considerando o equilíbrio entre Recall e Precisão.

Limiar escolhido: A preencher após a avaliação.

6. Importância das variáveis e explicabilidade com SHAP

Para compreender melhor o comportamento do modelo, foi utilizada a biblioteca SHAP (SHapley Additive exPlanations).

A importância das variáveis foi analisada utilizando o atributo feature_importances_ do XGBoost.

Também foi utilizado o SHAP para identificar quais variáveis mais contribuíram para as previsões do modelo.

O gráfico SHAP permite observar a importância global das variáveis, ajudando a compreender quais características possuem maior influência nas classificações.

Essa etapa é importante porque, além de desenvolver um modelo capaz de identificar fraudes, também buscamos compreender os fatores que influenciam suas decisões.

Principais variáveis identificadas: A preencher conforme os gráficos gerados pelo SHAP.

7. O que mudou em relação à primeira versão?

Em relação à primeira versão do projeto, foram realizadas algumas melhorias:

Organização e limpeza das bibliotecas importadas.

Reorganização das etapas de importância das variáveis e explicabilidade.

Separação correta dos dados de treinamento e teste antes da aplicação das técnicas de balanceamento.

Aplicação do undersampling somente nos dados de treinamento.

Aplicação do oversampling com SMOTE somente nos dados de treinamento.

Padronização do algoritmo utilizado nos três cenários de comparação.

Utilização do mesmo conjunto de teste para avaliar todos os modelos.

Comparação dos resultados utilizando Recall, Precisão e F1-score.

Inclusão de um gráfico para facilitar a visualização dos resultados.

Análise da importância das variáveis e explicabilidade utilizando SHAP.

Com essas alterações, o projeto passou a permitir uma comparação mais justa entre as técnicas de balanceamento, evitando vazamento de dados e possibilitando uma análise mais consistente do desempenho dos modelos.

8. Tecnologias utilizadas

Python

Pandas

NumPy

Matplotlib

Scikit-learn

XGBoost

Imbalanced-learn (SMOTE)

SHAP

Jupyter Notebook / Google Colab

9. Conclusão

O projeto demonstra a importância de considerar o desbalanceamento das classes durante o desenvolvimento de modelos de classificação.

A utilização de diferentes estratégias de balanceamento permite investigar como cada abordagem influencia a capacidade de identificação de transações fraudulentas.

Mais do que buscar uma alta acurácia, o objetivo é desenvolver um modelo que consiga identificar fraudes com um Recall adequado, mantendo também uma Precisão satisfatória e considerando os custos associados aos falsos positivos.

A escolha da melhor estratégia deve ser baseada nos resultados obtidos nos experimentos.
