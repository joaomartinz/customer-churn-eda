# 📊 Análise de rotatividade de clientes – Exploratory Data Analysis (EDA)

Este projeto realiza uma **Análise Exploratória de Dados (EDA)** utilizando Python com foco em **churn de clientes** no contexto de serviços por assinatura.

O objetivo é extrair **insights de negócio**, identificar **fatores associados ao cancelamento de clientes** e responder perguntas estratégicas que apoiem decisões de retenção.

---

## 🎯 Objetivos do Projeto

- Calcular a **taxa geral de churn**
- Analisar a relação entre **tempo de assinatura e churn**
- Avaliar o impacto do **uso do serviço no churn**
- Investigar se o **valor mensal da assinatura influencia o churn**
- Identificar **fatores de risco associados ao cancelamento**
- Gerar **insights acionáveis para o negócio**

---

## 🧠 Perguntas de Negócio

1. Qual é a taxa geral de churn dos clientes?
2. Clientes com menor tempo de assinatura cancelam mais?
3. Existe relação entre nível de uso do serviço e churn?
4. Clientes que pagam mais mensalmente apresentam menor churn?
5. Existem planos ou tipos de assinatura com maior risco de cancelamento?

---


---

## 📁 Dataset

- **Fonte:** Kaggle  
- **Link:** https://www.kaggle.com/datasets/jayjoshi37/customer-subscription-churn-and-usage-patterns

### Principais variáveis:
- `churn` — indica se o cliente cancelou o serviço
- `tenure_months` — tempo de assinatura em meses
- `avg_weekly_usage_hours` — uso médio semanal do serviço
- `monthly_fee` — valor mensal da assinatura
- `payment_failures` — número de falhas de pagamento
- `support_tickets` — quantidade de tickets de suporte
- `last_login_days_ago` — dias desde o último login

---

## 🔍 Etapas da Análise

1. **Carregamento e entendimento dos dados**
2. **Verificação de dados ausentes e duplicados**
3. **Conversão de tipos e validação das variáveis**
4. **Análise exploratória univariada**
5. **Análise bivariada com foco em churn**
6. **Geração de insights e conclusões de negócio**

---

## 📊 Principais Insights

- Clientes com **menor tempo de assinatura** não apresentam maior risco de churn
- **Baixo uso do serviço** está fortemente associado ao cancelamento
- Clientes churnados apresentam **mais falhas de pagamento**
- Maior número de **tickets de suporte** indica maior risco de churn
- O **valor mensal da assinatura** não mostrou relação significativa com churn

---

## 🛠️ Tecnologias Utilizadas

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 👤 Autor

Projeto desenvolvido por **João Vitor Martins**  
Foco em **Data Analysis / Data Science** com Python.



