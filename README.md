
# Tech Challenge – Análise de Logística e Experiência do Cliente (Olist)

## Objetivo do Projeto

Este projeto tem como objetivo analisar o impacto da eficiência logística na satisfação do cliente no e-commerce, com base no dataset público da Olist.

A proposta é transformar dados transacionais em uma análise estratégica, conectando desempenho operacional (logística) com experiência do cliente, gerando insights acionáveis para tomada de decisão.

---

## Dataset

Fonte: Brazilian E-Commerce Public Dataset by Olist (Kaggle)

- Período: 2016 a 2018  
- Volume: ~100 mil pedidos  
- Dados utilizados:
  - Orders
  - Customers
  - Order Items
  - Payments
  - Reviews

---

## Problema de Negócio

Como a eficiência logística impacta a satisfação do cliente?

---

## Etapas do Projeto

### 1. Análise Exploratória de Dados (EDA)

- Avaliação da qualidade dos dados
- Identificação de valores nulos
- Entendimento das tabelas e seus relacionamentos

---

### 2. Tratamento de Dados

- Conversão de datas para formato adequado
- Tratamento seletivo de valores ausentes
- Padronização de colunas

---

### 3. Construção do Data Warehouse

- Integração das tabelas principais
- Consolidação ao nível de pedido (1 linha por pedido)
- Preparação da base para análise

---

### 4. Criação de Métricas

#### Logística
- Tempo de entrega
- Atraso na entrega
- Flag de atraso (1/0)
- SLA (entregas no prazo)

#### Receita
- Receita total por pedido
- Ticket médio
- Controle de pagamentos

#### Satisfação
- Nota de avaliação
- Identificação de pedidos avaliados

---

### 5. Estruturação das Bases

Foram criadas duas bases principais:

- **Base Logística**
  - Apenas pedidos entregues
  - Utilizada para análise de tempo e atraso

- **Base Faturamento**
  - Todos os pedidos
  - Utilizada para análise de faturamento e volume

---

### 6. Visualização de Dados

Ferramenta utilizada: **Power BI**

---

## Dashboards Desenvolvidos

---

### 1. Panorama do E-commerce

- Receita total
- Total de pedidos
- Ticket médio
- Distribuição por estado
- Evolução do faturamento no tempo

---

### 2. Eficiência Logística

- Tempo médio de entrega (~12 dias)
- % pedidos atrasados (~6,7%)
- SLA (~93%)
- Tempo de entrega por estado
- Distribuição do tempo de entrega

---

### 3. Experiência do Cliente

- Nota média (~4)
- Distribuição de avaliações
- Avaliação por tempo de entrega
- Comparação:
  - Pedidos no prazo vs atrasados

---

## Principais Insights

- A maioria dos pedidos é entregue entre 5 e 20 dias
- O e-commerce apresenta alta satisfação geral (nota média ~4)
- Pedidos atrasados possuem avaliações significativamente menores
- Entregas mais longas impactam negativamente a experiência do cliente
- Há variação logística relevante entre estados

---

## Estrutura do Projeto


---

## Estrutura do Projeto
├── data/
│   ├── raw/
│   └── processed/
│       ├── logistica.csv
│       |── receita.csv
│       └── fact_orders.csv  
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_analise.ipynb
│
├── dashboard/
│   └── dashboard_olist.pbix
│
└── README.md

---

## Conclusões

A análise demonstra que a logística é um fator determinante na experiência do cliente.

Apesar da boa performance geral, atrasos na entrega representam o principal ponto de melhoria do processo.

---

## Recomendações

- Reduzir atrasos em regiões com menor avaliação
- Revisar prazos estimados de entrega
- Monitorar performance logística por estado
- Priorizar eficiência operacional para aumentar satisfação

---
---

## Autor

Projeto desenvolvido por **Weslley Santos ** no contexto do **Tech Challenge - FIAP**.