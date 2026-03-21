# 📊 Análise de Funil de Vendas: SQL + Excel Dashboard

Este projeto demonstra um fluxo completo de análise de dados, desde a extração e tratamento de dados brutos utilizando **PostgreSQL** até a criação de dashboards visuais e interativos no **Microsoft Excel**.

## 🎯 Objetivo do Projeto

Transformar dados transacionais de um ecossistema de vendas (visitas, leads, produtos e lojas) em insights estratégicos. O foco é responder perguntas críticas de negócio sobre conversão, receita e comportamento do consumidor.

## 🛠️ Stack Tecnológica

* **Banco de Dados:** PostgreSQL (Extração e Agregação)
* **Visualização:** Microsoft Excel (Dashboards, Tabelas Dinâmicas e Gráficos)
* **Conceitos Aplicados:** CTEs, Joins, Agregações, Data Trunc, KPIs de Vendas.

## ⚙️ Fluxo de Trabalho (Pipeline)

1.  **Extração (SQL):** Consultas estruturadas para consolidar dados de múltiplas tabelas (`funnel`, `products`, `customers`, `stores`).
2.  **Processamento:** Limpeza e agrupamento de métricas como Ticket Médio e Taxa de Conversão diretamente via query.
3.  **Visualização (Excel):** Exportação dos resultados para o Excel para criação de gráficos de linha (tendência mensal), barras (ranking de marcas/estados) e indicadores (cards de KPI).

## 🔍 Consultas Realizadas no SQL

O script `analise_vendas.sql` resolve cinco pilares do negócio:

1.  **Métricas Mensais (KPIs):** Evolução de leads, vendas, receita, conversão e ticket médio.
2.  **Performance Geográfica:** Top 5 estados brasileiros com maior volume de vendas.
3.  **Market Share Interno:** Top 5 marcas mais vendidas.
4.  **Ranking de Unidades:** Top 5 lojas com melhor desempenho em conversão.
5.  **Análise de Tráfego:** Identificação dos dias da semana com maior fluxo de visitas ao site.

## 📊 Dashboard Final (Excel)

![Dashboard de Vendas](./Queries+Diagramas/dashboard_excel.png)

O dashboard no Excel foi estruturado para fornecer uma visão clara dos principais KPIs de negócio, utilizando elementos visuais avançados:

* **Análise de Tendência Mensal (Combinação Barras + Linha):**
    * **Receita vs. Ticket Médio:** Gráfico de eixo duplo que permite correlacionar o crescimento do faturamento com a variação do gasto médio por cliente.
    * **Leads vs. Conversão:** Visualização direta da eficácia do funil, mostrando o aumento de leads e como a taxa de conversão (%) respondeu a esse volume.

* **Mapa de Calor Geográfico:** Cartograma interativo do Brasil que destaca visualmente os estados com maior concentração de vendas através de gradientes de cor.

* **Rankings (Top 5):** Gráficos de barras horizontais focados no princípio de Pareto, identificando rapidamente as marcas e as lojas que representam o maior volume de vendas.

* **Sazonalidade (Visitas por Dia):** Gráfico de colunas que evidencia os picos de acesso ao site durante a semana (claramente maior nas segundas e terças-feiras), crucial para planejamento de campanhas de marketing.

## 🚀 Como Replicar

1.  Execute os scripts contidos em `queries.sql` no seu ambiente PostgreSQL.
2.  Exporte os resultados em formato `.csv`.
3.  Importe os arquivos no Excel (ou utilize a conexão nativa *Get Data* do Excel com o PostgreSQL).
4.  Atualize as tabelas dinâmicas para refletir os novos dados.
