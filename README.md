## 📦 Projeto de Análise Logística – Pipeline Bronze, Silver e Gold no Databricks

---

## 📌 Visão Geral

Este projeto tem como objetivo analisar o desempenho logístico da empresa Food Papers, que vem enfrentando aumento nos custos logísticos e reclamações de clientes relacionadas a atrasos nas entregas.

A solução foi desenvolvida utilizando a arquitetura Medallion (Bronze, Silver e Gold) no Databricks Free Edition, com uso de PySpark e Spark SQL, permitindo a criação de indicadores estratégicos para apoiar a tomada de decisão gerencial.

---

## 🎯 Problema de Negócio

A empresa Food Papers identificou:

Aumento de reclamações por atrasos nas entregas

Custos logísticos elevados

Perda de competitividade e confiança dos clientes

Como premissa, a localização dos Centros de Distribuição (CDs) foi descartada como causa do problema, pois estão situados em regiões de fácil acesso.

Diante disso, o novo Gerente de Logística levantou as seguintes perguntas estratégicas:

Qual é o custo mensal por transportadora?

Qual é o custo médio por quilômetro e o total de entregas realizadas por transportadora?

Qual é o percentual de entregas realizadas dentro do prazo por transportadora?

Qual é o ranking de entregas por estado e o percentual de entregas no prazo em cada estado?

---

## 🏗️ Arquitetura Utilizada

O projeto foi estruturado seguindo a Arquitetura Medallion:

🥉 **Camada Bronze – Dados Brutos**

Upload dos arquivos CSV no Databricks

Dados armazenados sem transformações

Validação inicial e análise exploratória

Garantia de rastreabilidade e integridade dos dados

🥈 **Camada Silver – Tratamento e Qualidade**

Limpeza de dados (nulos e duplicados)

Padronização de colunas e tipos

Criação de regras de negócio:

Tempo de entrega

Entrega no prazo

Cálculo de custos

Unificação das três fontes de dados via ID_Entrega

🥇 **Camada Gold – Análise e Indicadores**

Dados consolidados e prontos para análise

Criação de indicadores estratégicos

Consultas SQL otimizadas para dashboards e tomada de decisão

---

## 🧩 Modelo Relacional

A coluna ID_Entrega foi definida como chave primária, estando presente em todas as tabelas do projeto, permitindo o relacionamento e consolidação dos dados.

📊 Principais Indicadores Criados (Camada Gold)

💰 Custo mensal por transportadora

🚚 Custo médio por KM e total de entregas por transportadora

⏱️ Percentual de entregas no prazo por transportadora

🗺️ Ranking de entregas por estado

📈 Percentual de entregas no prazo por estado

---

## 🔍 Principais Insights

A transportadora com maior volume de entregas também apresenta o maior custo médio por KM, indicando oportunidade de redução de custos.

Todas as transportadoras estão abaixo do benchmark de mercado (95%) no indicador de entregas no prazo.

O estado de São Paulo concentra cerca de 60% das entregas, porém possui o menor percentual de entregas no prazo, representando um risco estratégico para o negócio.

Foi identificada a necessidade de um novo processo de BID logístico, já que o último ocorreu há mais de 3 anos.

---

## 🛠️ Tecnologias Utilizadas

Databricks Free Edition

Apache Spark

PySpark

Spark SQL

Python

CSV

---

## 🚀 Próximos Passos (Evolução do Projeto)

Criação de dashboards interativos

Análise de SLA por rota

Comparação entre custo projetado vs custo realizado

Monitoramento contínuo pós-BID

Implementação de alertas de desempenho logístico

👤 Autor

Projeto desenvolvido por Gabriel Silva Menezes
