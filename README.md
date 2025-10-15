# 📈 Predição de Doenças Cardíacas com Aprendizado de Máquina

Este projeto visa desenvolver um **modelo preditivo** capaz de identificar o **risco de morte por falha cardíaca** em pacientes, utilizando **técnicas de aprendizado supervisionado** para auxiliar em diagnósticos preventivos.

O estudo utiliza o dataset **[Heart Failure Prediction (Kaggle)](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)**, que contém informações clínicas e demográficas de cerca de **300 pacientes**, como idade, gênero, pressão arterial, colesterol, fração de ejeção e outras variáveis médicas.

---

## 🚀 Objetivos

- Construir um **modelo de classificação** que estime a probabilidade de falha cardíaca mortal.  
- Comparar diferentes **algoritmos** (ex: Regressão Logística, Árvore de Decisão, Random Forest, XGBoost).  
- Avaliar a performance por **métricas** como acurácia, precisão, recall, F1-score e AUC-ROC.  
- Identificar quais **variáveis têm maior influência** na previsão (feature importance / coeficientes).  
- Validar a robustez dos modelos via **validação cruzada e ajuste de hiperparâmetros**.  

---

## 🧠 Metodologia

### 1. Pré-processamento dos Dados
- Análise de **valores ausentes** ou inconsistentes.  
- Tratamento de **outliers**, se necessário.  
- **Padronização / normalização** de variáveis contínuas.  
- **Codificação** de variáveis categóricas (ex: gênero, presença de diabetes, etc.).  

### 2. Análise Exploratória (EDA)
- Distribuição das variáveis clínicas (idade, pressão sistólica, creatinina, etc.).  
- Comparação entre pacientes que **faleceram** e os que **não faleceram**: estatísticas descritivas e gráficos.  
- Verificação de **correlações** entre características.  
- Utilização de **boxplots, histogramas, gráficos de dispersão e mapas de calor**.  

### 3. Modelagem
- Separação em **conjunto de treino e teste** (e possivelmente validação).  
- Treinamento dos modelos supervisionados:
  - Logistic Regression  
  - Decision Tree  
  - Random Forest  
  - XGBoost  
- Busca de **hiperparâmetros** (GridSearch, RandomSearch).  
- Avaliação das **métricas de desempenho** no conjunto de teste.  
- Interpretação dos modelos — identificação das **variáveis mais influentes** nas previsões.  

### 4. Validação e Ajustes Finais
- Aplicação de **validação cruzada** para garantir estabilidade dos resultados.  
- **Ajuste fino dos parâmetros** com base nas métricas de desempenho.  
- Análise final com **Curva ROC, matriz de confusão e análise de erros**.  

---

## 📊 Principais Insights Esperados / Obtidos

- Variáveis como **idade, fração de ejeção, creatinina sérica e nível de sódio** tendem a ter peso significativo na predição.  
- Pacientes com **perfis clínicos extremos** podem apresentar risco elevado mesmo em modelos simples.  
- **Algoritmos de ensemble** (como Random Forest ou XGBoost) costumam superar modelos lineares em AUC-ROC e robustez.  
- A análise de **feature importance** pode indicar quais medidas médicas devem receber maior atenção em monitoramentos clínicos.  

---

## 🧩 Tecnologias Utilizadas

- **Python** (Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn)  
- **Jupyter Notebook**  
- **Modelos Supervisionados**: Logistic Regression, Decision Tree, Random Forest, XGBoost  
- **Técnicas**: Validação cruzada, otimização de hiperparâmetros e análise de métricas  

---

## 📚 Fonte

Dataset: [Heart Failure Prediction — Kaggle](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)

---

## 💡 Observação

Este projeto integra uma coleção de estudos voltados à **aplicação de técnicas de Ciência de Dados na área da saúde**, com foco na **predição de risco clínico** e no **apoio à tomada de decisão médica**.
