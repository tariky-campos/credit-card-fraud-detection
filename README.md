# Credit Card Fraud Detection

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático da DIO, com o objetivo de aplicar técnicas de Machine Learning na detecção de fraudes em transações de cartões de crédito.

O principal desafio consiste no desbalanceamento dos dados, pois aproximadamente 0,17% das transações são fraudulentas.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

## Dataset

A base de dados contém transações reais de cartões de crédito, com variáveis anonimizadas por meio de PCA.

[Dataset utilizado](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

O dataset é carregado diretamente pela URL, sem necessidade de armazenamento no repositório.

## Metodologia

- Análise exploratória dos dados.
- Identificação do desbalanceamento.
- Transformação logarítmica do valor das transações.
- Separação estratificada dos dados.
- Padronização utilizando StandardScaler em pipelines.
- Treinamento e comparação de modelos.
- Avaliação com matrizes de confusão e curvas ROC e Precision-Recall.
- Otimização de hiperparâmetros com GridSearchCV.
- Ajuste do limiar de decisão.
- Explicabilidade utilizando SHAP.

## Resultados

| Modelo | Acurácia | Precisão | Recall | F1-score |
|---|---:|---:|---:|---:|
| Regressão Logística | 97,52% | 6,03% | 91,84% | 11,31% |
| Random Forest | 99,95% | 96,05% | 74,49% | 83,91% |
| XGBoost | 99,93% | 78,10% | 83,67% | 80,79% |
| Random Forest Otimizado | 99,86% | 56,13% | 88,78% | 68,77% |

## Otimização do modelo

O GridSearchCV identificou os seguintes hiperparâmetros para o Random Forest:

- n_estimators: 50
- max_depth: 10
- min_samples_split: 2
- Recall médio na validação cruzada: 79,37%

Com a otimização e a utilização do limiar de decisão de 0,3, o modelo apresentou um recall de 88,78% no conjunto de teste.

## Explicabilidade

A biblioteca SHAP foi utilizada para compreender a influência das variáveis nas previsões.

As variáveis V14, V12, V4 e V10 apresentaram destaque na análise global da amostra. Na análise individual, a variável V14 apresentou a maior contribuição para a classificação de uma transação como suspeita de fraude.

## Contribuições adicionais

Além da proposta original do desafio, foi realizada uma comparação entre cinco limiares de decisão: 0,1, 0,2, 0,3, 0,4 e 0,5.

Essa análise permitiu compreender melhor o equilíbrio entre a identificação de fraudes e a geração de alarmes falsos.

## Como executar

1. Abra o arquivo fraud-detection.ipynb no Google Colab.
2. Execute todas as células na ordem apresentada.
3. Acompanhe as métricas, tabelas e gráficos gerados.

## Limitações

O desbalanceamento dos dados exige atenção especial na avaliação dos modelos. As pontuações de fraude não representam necessariamente probabilidades calibradas.

O conjunto de teste foi consultado durante a comparação inicial dos modelos. Uma avaliação independente adicional seria necessária antes de uma eventual aplicação em produção.

## Autor

Tariky Rodrigues

Estudante de Ciência da Computação — UFV Florestal.

Projeto desenvolvido para fins educacionais e construção de portfólio em Ciência de Dados e Inteligência Artificial.
