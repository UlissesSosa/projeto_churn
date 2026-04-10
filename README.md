# Projeto de Análise de Churn - Classificação de Cancelamento de Clientes

## Descrição
Este projeto utiliza técnicas de Machine Learning para prever se um cliente de banco irá cancelar seus serviços (churn) com base em características demográficas, comportamentais e financeiras.

## Base de Dados
- **churn.csv**: Contém informações de 10.000+ clientes
- **Variáveis**: score de crédito, país, idade, tempo como cliente, saldo, serviços adquiridos, etc.
- **Target**: churn (0 = não cancelou, 1 = cancelou)

## Tecnologias utilizadas
- Python 
- Pandas (análise de dados)
- Scikit-Learn (modelos de ML)
- Plotly (visualizações)
- Matplotlib (visualizações)

## Estrutura do projeto
- `churn.csv` - Base de dados completa
- `Desafios_+Hora+da_prática.ipynb` - Notebook com análise exploratória e modelos
- `requirements.txt` - Dependências do projeto

## Desafios implementados

### Aula 1 - Análise Exploratória
- Leitura dos dados e verificação de valores nulos
- Gráficos para variáveis categóricas
- Gráficos para variáveis numéricas (boxplots e histogramas)

### Aula 2 - Pré-processamento
- Separação entre variáveis explicativas (X) e target (y)
- Transformação de variáveis categóricas com OneHotEncoder
- Transformação da variável target com LabelEncoder

### Aula 3 - Modelagem Inicial
- Divisão estratificada dos dados (treino/teste)
- Modelo baseline com DummyClassifier
- Árvore de Decisão com max_depth=4

### Aula 4 - Modelos Avançados e Seleção
- Normalização com MinMaxScaler
- Modelo KNN
- Comparação de modelos e seleção do melhor
- Persistência do modelo com pickle
- Previsão para novos dados

## Como executar
1. Instale as dependências:
   ```bash
   pip install -r requirements.txt