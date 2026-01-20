# 📊 Projeto Python IA — Score de Crédito de Clientes

## 🧠 Descrição do Projeto

Este projeto consiste no desenvolvimento de um modelo de **Inteligência Artificial em Python** capaz de prever o **score de crédito de clientes** de um banco, classificando-os em três categorias:

- **Ruim (Poor)**  
- **Ok (Standard)**  
- **Bom (Good)**  

A solução foi construída a partir da análise de uma **base de dados fictícia**, fornecida para fins educacionais, aplicando técnicas de **ciência de dados e machine learning** com a biblioteca **scikit-learn**.

---

## 🎯 Objetivo

Criar um modelo preditivo que, com base nas informações financeiras e comportamentais de um cliente, seja capaz de **determinar automaticamente seu score de crédito**, auxiliando na tomada de decisão de instituições financeiras.

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

- Python 3  
- Pandas  
- Scikit-learn  
- LabelEncoder  
- RandomForestClassifier  
- KNeighborsClassifier  

---

## 📂 Estrutura do Projeto

```text
📁 projeto-score-credito
│
├── clientes.csv
├── novos_clientes.csv
├── main.py / notebook.ipynb
├── README.md
└── .gitignore
```

---

## ⚙️ Etapas do Projeto

1. Entendimento do problema  
2. Importação da base de dados  
3. Tratamento e preparação dos dados  
   - Conversão de colunas categóricas em valores numéricos com `LabelEncoder`  
4. Separação da base em treino e teste  
5. Criação e treinamento dos modelos  
   - Random Forest  
   - KNN  
6. Avaliação dos modelos com acurácia  
7. Escolha do melhor modelo  
8. Previsão do score de novos clientes  

---

## 📈 Resultados

Após os testes, o modelo **RandomForestClassifier** apresentou o melhor desempenho, com aproximadamente:

> ✅ **82% de acurácia**

Esse modelo foi utilizado para realizar previsões em uma nova base de clientes.

---

## ▶️ Como executar o projeto

### 1. Clone o repositório
```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
```

### 2. Criar e ativar o ambiente virtual
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```
### 3. Instale as dependências

```bash 
pip install pandas scikit-learn
```

---

## 👨‍💻 Autor

**Matheus Henrique**  
Estudante de Engenharia de Software  
Projeto desenvolvido durante estudos de Python, Análise de Dados e Machine Learning.
