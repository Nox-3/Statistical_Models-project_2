# Projeto 2 - Regressão Linear e Logística

## 📋 Descrição do Projeto

Este projeto realiza análises de regressão linear múltipla e regressão logística em três contextos diferentes: análise do impacto de propaganda nas vendas, previsão de preços de automóveis e previsão de compra de SUVs.

## 🎯 Objetivos

### Exercício 1: Análise de Propaganda e Vendas
Analisar o impacto de diferentes tipos de propaganda (TV, Rádio e Jornal) nas vendas.

### Exercício 2: Previsão de Preços de Automóveis
Desenvolver modelos de regressão para prever preços de carros usados, comparando diferentes estratégias de seleção de variáveis.

### Exercício 3: Previsão de Compra de SUV
Determinar a probabilidade de um usuário comprar uma SUV com base em idade e salário, utilizando regressão logística.

## 📊 Datasets

### Dataset 1: Propaganda
- **TV**: Investimento em propaganda na TV
- **Radio**: Investimento em propaganda no rádio
- **Jornal**: Investimento em propaganda em jornais
- **Vendas**: Vendas resultantes (variável alvo)

### Dataset 2: Preços de Carros
- **on road old**: Preço original do veículo
- **on road now**: Preço atual de mercado
- **years**: Idade do veículo em anos
- **km**: Quilometragem rodada
- **rating**: Avaliação do veículo
- **condition**: Condição do veículo (1-10)
- **economy**: Economia de combustível
- **top speed**: Velocidade máxima
- **hp**: Potência (cavalos)
- **torque**: Torque do motor
- **current price**: Preço atual (variável alvo)

### Dataset 3: Compra de SUV
- **User ID**: Identificador do usuário
- **Gender**: Gênero do usuário
- **Age**: Idade do usuário
- **EstimatedSalary**: Salário estimado
- **Purchased**: Se comprou SUV (0/1) - variável alvo

## 🔧 Tecnologias Utilizadas

- **Python 3.x**
- **Pandas**: Manipulação e análise de dados
- **NumPy**: Computação numérica
- **Matplotlib & Seaborn**: Visualização de dados
- **Scikit-learn**: Modelagem de machine learning
- **Statsmodels**: Análise estatística e regressão
- **SciPy**: Testes estatísticos

## 📁 Estrutura do Projeto

```
Modelos_estatisticos - projeto_2/
│
├── datasets/
│   ├── propaganda (2).csv         # Dataset de propaganda
│   ├── preco_carro.csv            # Dataset de preços de carros
│   └── SUV_Network_Ads.csv        # Dataset de compra de SUV
│
├── Mod_estatisticos.ipynb         # Notebook principal
│
└── README.md                      # Este arquivo
```

## 🚀 Como Executar

### Pré-requisitos

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy jupyter
```

### Executando o Notebook

1. Clone o repositório ou baixe os arquivos
2. Certifique-se de que os arquivos CSV estão na pasta `datasets/`
3. Abra o Jupyter Notebook:
   ```bash
   jupyter notebook Mod_estatisticos.ipynb
   ```
4. Execute as células sequencialmente

## 📈 Metodologia

### Exercício 1: Análise de Propaganda

#### Análise Descritiva
- Estatísticas descritivas das variáveis
- Distribuição dos investimentos

#### Análise de Correlação
- Matriz de correlação e covariância
- Mapa de calor das correlações

#### Modelo de Regressão Múltipla
- Variáveis: TV, Rádio, Jornal → Vendas
- Análise de coeficientes e significância

#### Validação
- Análise de resíduos
- Verificação de multicolinearidade (VIF)

### Exercício 2: Previsão de Preços de Carros

#### Análise Exploratória
- Estatísticas descritivas
- Análise de correlações

#### Modelagem Comparativa
- **Modelo 1**: Todas as variáveis (10 features)
- **Modelo 2**: Top 3 variáveis mais correlacionadas
- **Modelo 3**: Top 5 variáveis mais correlacionadas

#### Avaliação
- Comparação de R², R² ajustado, AIC e BIC
- Análise de resíduos
- Verificação de multicolinearidade
- Detecção de outliers

### Exercício 3: Previsão de Compra de SUV

#### Análise Descritiva
- Distribuição de compras
- Distribuição de idade e salário
- Pairplot para visualizar relações

#### Regressão Logística
- Variáveis independentes: Age, EstimatedSalary
- Variável dependente: Purchased (0/1)
- Divisão: 70% treino / 30% teste

#### Validação
- Matriz de confusão
- Relatório de classificação (precision, recall, f1-score)
- Curva ROC e AUC
- Interpretação de Odds Ratio

## 📊 Resultados

### Exercício 1: Propaganda e Vendas

**Correlações com Vendas:**
- TV: 0.78 (forte)
- Rádio: 0.58 (moderada)
- Jornal: 0.23 (fraca)

**Modelo de Regressão:**
- **R²**: 0.897 (89.7% da variância explicada)
- **Coeficientes significativos**: TV (p < 0.001) e Rádio (p < 0.001)
- **Coeficiente não significativo**: Jornal (p = 0.860)

**Interpretação:**
- TV tem o maior impacto nas vendas
- Rádio contribui significativamente
- Jornal não apresenta efeito estatisticamente significativo

### Exercício 2: Preços de Carros

**Variáveis Mais Correlacionadas:**
1. km: -0.936 (negativa forte)
2. on road now: 0.283
3. on road old: 0.233

**Comparação dos Modelos:**

| Modelo | R² | R² Ajustado | AIC | BIC |
|--------|-----|-------------|-----|-----|
| **Todas as variáveis** | **0.995** | **0.995** | **20,999** | **21,053** |
| Top 3 variáveis | 0.143 | 0.141 | 26,180 | 26,199 |
| Top 5 variáveis | 0.147 | 0.143 | 26,179 | 26,208 |

**Melhor Modelo:** Todas as variáveis
- Explica 99.5% da variância nos preços
- Quilometragem é o preditor mais importante

### Exercício 3: Compra de SUV

**Modelo de Regressão Logística:**
- **Pseudo R²**: 0.4196
- **Coeficientes significativos**: Age e EstimatedSalary (ambos p < 0.001)

**Desempenho no Teste:**
- **Acurácia**: 85%
- **Precision (classe 1)**: 94%
- **Recall (classe 1)**: 66%
- **F1-Score (classe 1)**: 78%
- **AUC-ROC**: ~0.92

**Matriz de Confusão:**
```
[[71  2]
 [16 31]]
```

**Interpretação dos Odds Ratio:**
- Para cada ano adicional de idade, a chance de comprar uma SUV aumenta em **21.86%**
- Para cada R$ 1.000 adicionais no salário, a chance de comprar uma SUV aumenta em **3.31%**

## 🔍 Principais Descobertas

### Propaganda
1. TV é o canal mais efetivo para vendas
2. Rádio complementa bem a estratégia
3. Jornal não demonstra impacto significativo
4. Modelo robusto com R² de 89.7%

### Preços de Carros
1. Quilometragem é o fator mais importante (correlação -0.94)
2. Modelo completo supera modelos simplificados
3. Não foram detectados outliers significativos
4. Multicolinearidade presente em modelos simplificados

### Compra de SUV
1. Idade e salário são preditores significativos
2. Modelo com boa capacidade discriminativa (AUC ~0.92)
3. Alta precisão para prever compradores (94%)
4. Recall moderado indica alguns compradores não identificados
5. Idade tem maior impacto que salário na decisão de compra

## 📝 Observações

- **Regressão Linear**: Pressupostos verificados através de análise de resíduos
- **Regressão Logística**: Modelo adequado para classificação binária
- Todas as análises incluem testes de significância estatística
- Visualizações auxiliam na interpretação dos resultados

## 👨‍💻 Autor

Projeto desenvolvido por Lucas para fins de estudo e aprendizado.

## 📄 Licença

Este projeto é de código aberto e está disponível para fins educacionais.

---

**Nota**: Este projeto demonstra técnicas de regressão linear múltipla e regressão logística aplicadas a problemas reais de negócios e marketing.
