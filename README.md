# Detecção de Fraudes em Cartões de Crédito

## Sobre o projeto

Projeto desenvolvido como desafio prático da DIO,
com o objetivo de detectar transações fraudulentas
em cartões de crédito utilizando Machine Learning.

O principal desafio é o desbalanceamento dos dados:
apenas 0,17% das transações são fraudulentas.
Por esse motivo, a avaliação priorizou precisão,
recall e F1-score em vez da acurácia isolada.

## Dataset

- 284.807 transações originais
- 31 colunas
- 492 transações fraudulentas
- 284.315 transações normais

A base de dados é carregada diretamente pela URL:

https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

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

## Metodologia

1. Análise exploratória dos dados.
2. Verificação de valores ausentes e duplicados.
3. Remoção de 1.081 registros exatamente iguais.
4. Transformação logarítmica da variável Amount.
5. Separação estratificada em treino, validação e teste.
6. Padronização dos dados com StandardScaler e Pipeline.
7. Treinamento e comparação dos modelos.
8. Avaliação pelas curvas ROC e Precision-Recall.
9. Otimização de hiperparâmetros com GridSearchCV.
10. Ajuste do limiar de decisão.
11. Avaliação final e explicabilidade com SHAP.

## Comparação dos modelos

Resultados no conjunto de validação, utilizando
o limiar padrão de 0,5:

| Modelo | Precisão | Recall | F1-score |
|---|---:|---:|---:|
| Regressão Logística | 87,84% | 69,15% | 77,38% |
| Regressão Logística Balanceada | 5,29% | 90,43% | 10,00% |
| Random Forest | 95,00% | 80,85% | 87,36% |
| XGBoost | 43,52% | 89,36% | 58,54% |

## Modelo selecionado

O Random Forest foi selecionado com limiar de
decisão de 0,3, atingindo F1-score de 90,00%
no conjunto de validação.

O ajuste do limiar aumentou o recall de 80,85%
para 86,17%, mantendo a precisão em 94,19%.

As configurações testadas com GridSearchCV
não apresentaram melhor equilíbrio entre as métricas.

## Resultados finais

Avaliação no conjunto de teste:

| Métrica | Resultado |
|---|---:|
| Acurácia | 99,95% |
| Precisão | 93,33% |
| Recall | 73,68% |
| F1-score | 82,35% |

Das 95 fraudes presentes no conjunto de teste,
70 foram identificadas corretamente. O modelo
gerou cinco falsos positivos e 25 falsos negativos.

## Explicabilidade

A importância das variáveis do Random Forest
destacou V14, V10, V12, V4 e V17.

O SHAP foi utilizado para interpretar uma previsão
individual, identificando V14 e V12 como as maiores
contribuições positivas naquela transação.

Como as variáveis foram transformadas por PCA,
não é possível identificar diretamente suas
características originais.

## Diferenciais em relação ao roteiro do desafio

- Análise exploratória complementar.
- Tratamento de registros duplicados.
- Comparação da Regressão Logística com e sem balanceamento.
- Separação de um conjunto exclusivo de validação.
- Comparação dos limiares de decisão no Random Forest.
- Avaliação final em um conjunto de teste independente.

## Limitações e melhorias futuras

A remoção de registros exatamente iguais foi adotada
para reduzir o risco de vazamento de dados, embora
a ausência de identificadores únicos impeça confirmar
se representavam operações distintas.

Como melhorias futuras, poderão ser exploradas técnicas
de undersampling, oversampling e novos hiperparâmetros.

## Notebook

[[Visualizar notebook completo](https://colab.research.google.com/drive/1Upr8rpnSyfZeWYu_ZvuabUlSFaXoiGgW?usp=sharing)](credit_card_fraud_detection.ipynb)

## Autora

Bruna Luiza Ximenes da Silva

GitHub: https://github.com/blximenes
