# Predição de Hipotireoidismo com Machine Learning

Projeto de Ciência de Dados voltado à construção de um modelo preditivo para auxiliar na triagem de registros associados a risco de hipotireoidismo.

> **Aviso:** este projeto tem finalidade educacional e analítica. O modelo não deve ser utilizado como ferramenta diagnóstica sem validação clínica especializada.

## Objetivo

Desenvolver um fluxo completo de Ciência de Dados, passando por:

- entendimento do problema;
- análise exploratória dos dados;
- limpeza e tratamento de inconsistências;
- preparação dos dados com pipeline;
- treino de modelos de classificação;
- avaliação com métricas adequadas para dados desbalanceados;
- validação cruzada;
- interpretação do modelo final.

## Problema de negócio

A proposta é simular um cenário de triagem inicial, em que um modelo de Machine Learning classifica registros em duas classes (`P` e `N`) com base em variáveis clínicas, laboratoriais e históricas.

Como a base apresenta forte desbalanceamento entre as classes, a avaliação não foi baseada apenas em acurácia. Foram analisadas métricas como **precision**, **recall**, **F1-score** e **matriz de confusão**, com atenção especial à classe minoritária `N`.

## Estrutura do projeto

```text
hypothyroid-classification-github/
├── data/
│   └── README.md
├── models/
│   └── README.md
├── notebooks/
│   ├── projeto_hypothyroid.ipynb
│   └── projeto_hypothyroid_executado.ipynb
├── src/
│   └── README.md
├── .gitignore
├── README.md
└── requirements.txt
```

## Dados

A base utilizada contém 3.772 registros e variáveis como:

- idade;
- sexo;
- uso de medicamentos;
- histórico relacionado à tireoide;
- exames laboratoriais, como `TSH`, `T3`, `TT4`, `T4U` e `FTI`;
- variável alvo `binaryClass`.

Por segurança de licença e boas práticas de portfólio, o arquivo `.csv` não é versionado neste repositório. Para executar o projeto localmente, coloque o arquivo `Hypothyroid.csv` dentro da pasta `data/`.

## Principais etapas

### 1. Limpeza e qualidade dos dados

Foram tratados valores ausentes representados por `?`, convertendo-os para `NaN`. Também foram removidas colunas sem utilidade para a modelagem:

- `TBG`, por estar 100% vazia;
- `TBG measured`, por possuir apenas um único valor.

Também foi identificada uma idade inconsistente (`455`) e tratada como valor ausente.

### 2. Análise exploratória

A análise exploratória mostrou:

- forte desbalanceamento da variável alvo;
- assimetria em variáveis laboratoriais;
- presença de valores extremos;
- diferenças visuais entre as classes em variáveis como `TSH`, `TT4` e `FTI`.

### 3. Pré-processamento

Foi criado um pipeline com tratamentos diferentes para variáveis numéricas e categóricas:

- variáveis numéricas: imputação pela mediana e padronização;
- variáveis categóricas: imputação pela moda e One-Hot Encoding.

O pré-processamento foi ajustado apenas no conjunto de treino para evitar vazamento de informação.

### 4. Modelagem

Foram avaliados os seguintes modelos:

- DummyClassifier como baseline;
- Regressão Logística;
- Árvore de Decisão;
- Random Forest.

Os modelos reais utilizaram `class_weight="balanced"` para lidar com o desbalanceamento das classes.

## Resultados

Na comparação no conjunto de teste, a Árvore de Decisão apresentou o melhor equilíbrio entre desempenho e interpretabilidade.

| Modelo | Accuracy | Precision N | Recall N | F1 N |
|---|---:|---:|---:|---:|
| Baseline | 0.923 | 0.000 | 0.000 | 0.000 |
| Regressão Logística | 0.979 | 0.800 | 0.966 | 0.875 |
| Árvore de Decisão | 0.997 | 0.967 | 1.000 | 0.983 |
| Random Forest | 0.996 | 0.951 | 1.000 | 0.975 |

A validação cruzada estratificada também indicou melhor desempenho médio para a Árvore de Decisão na classe minoritária `N`.

## Interpretabilidade

A análise de importância das variáveis mostrou que `TSH` foi a variável mais relevante para o modelo final, seguida por `FTI` e `TT4`. Esse resultado é coerente com o contexto do problema, pois essas variáveis estão relacionadas à função tireoidiana.

## Como executar

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/hypothyroid-classification.git
cd hypothyroid-classification
```

Crie e ative um ambiente virtual:

```bash
python -m venv .venv
```

No Windows:

```bash
.venv\Scripts\activate
```

No Linux/Mac:

```bash
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Coloque o arquivo `Hypothyroid.csv` dentro da pasta `data/`.

Abra o notebook:

```bash
jupyter notebook notebooks/projeto_hypothyroid.ipynb
```

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Conclusão

O projeto demonstrou um fluxo completo de Ciência de Dados aplicado a um problema de classificação binária com dados desbalanceados. O modelo final escolhido foi uma Árvore de Decisão, por apresentar bom desempenho, estabilidade na validação cruzada e maior interpretabilidade em relação a modelos mais complexos.
