# Análise de Performance de Vendas com SQL

Este projeto é uma análise de performance de vendas usando SQL e dados públicos de e-commerce.

A ideia foi simular uma análise de negócio para entender receita, pedidos, clientes, categorias de produto, regiões, formas de pagamento, entrega e avaliações dos clientes.

## Objetivo

Responder perguntas de negócio usando SQL, como:

- Qual foi a receita total?
- Quantos pedidos foram realizados?
- Qual foi o ticket médio?
- Quais categorias geraram mais receita?
- Quais estados tiveram maior volume de vendas?
- Como a receita evoluiu ao longo do tempo?
- Quais formas de pagamento foram mais usadas?
- Existe relação entre atraso na entrega e avaliação do cliente?

## Ferramentas usadas

- PostgreSQL
- pgAdmin
- SQL
- GitHub

## Base de dados

O projeto usa dados públicos do dataset **Brazilian E-Commerce Public Dataset by Olist**.

Foram utilizadas tabelas de:

- pedidos
- itens dos pedidos
- clientes
- produtos
- pagamentos
- avaliações
- vendedores
- tradução de categorias

Os arquivos CSV originais não foram versionados no GitHub.

## Etapas do projeto

1. Criação do banco de dados no PostgreSQL
2. Criação das tabelas
3. Importação dos arquivos CSV
4. Checagens de qualidade dos dados
5. Consultas de KPIs comerciais
6. Análises por categoria, estado, pagamento e entrega
7. Criação de views para facilitar consultas futuras
8. Registro dos principais achados

## Principais KPIs

| Indicador | Resultado |
|---|---:|
| Pedidos entregues | 96.478 |
| Clientes únicos | 93.358 |
| Receita total | 15.419.773,75 |
| Valor médio por item | 139,93 |
| Ticket médio por pedido | 159,83 |

## Qualidade dos dados

As principais checagens de relacionamento retornaram zero inconsistências:

| Checagem | Resultado |
|---|---:|
| Pedidos sem cliente | 0 |
| Itens sem pedido | 0 |
| Itens sem produto | 0 |
| Itens sem vendedor | 0 |

O período analisado vai de **2016-09-04** até **2018-10-17**.

## Principais achados

- A base possui 96.478 pedidos entregues.
- A receita total analisada foi de aproximadamente 15,4 milhões.
- O estado de São Paulo concentrou o maior volume de pedidos e receita.
- Cartão de crédito foi o principal meio de pagamento em valor transacionado.
- Pedidos entregues no prazo tiveram avaliação média de 4,29.
- Pedidos atrasados tiveram avaliação média de 2,57.
- A diferença de avaliação sugere impacto relevante da entrega na experiência do cliente.

## Resultados selecionados

### Pagamentos

| Tipo de pagamento | Total de pagamentos | Valor total |
|---|---:|---:|
| credit_card | 74.586 | 12.101.094,88 |
| boleto | 19.191 | 2.769.932,58 |
| voucher | 5.493 | 343.013,19 |
| debit_card | 1.486 | 208.421,12 |

### Entrega e avaliação

| Status da entrega | Pedidos | Avaliação média |
|---|---:|---:|
| On time | 88.652 | 4,29 |
| Late | 7.826 | 2,57 |

## Arquivos SQL

- `01_create_tables.sql`: criação das tabelas
- `02_data_quality_checks.sql`: checagens de qualidade
- `03_kpi_queries.sql`: KPIs principais
- `04_business_analysis.sql`: análises de negócio
- `05_views.sql`: criação de views

## Estrutura do projeto

```text
sales-performance-sql-analysis/
├── data/
│   ├── raw/
│   └── README.md
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_data_quality_checks.sql
│   ├── 03_kpi_queries.sql
│   ├── 04_business_analysis.sql
│   └── 05_views.sql
├── outputs/
│   └── tables/
├── reports/
│   └── executive_summary.md
├── images/
├── .gitignore
└── README.md