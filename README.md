# Análise de Dados - Cacau Nuts

- **Descrição:** Análise de Dados sobre as VENDAS de uma empresa fictícia de chocolate, a Cacau Nuts.
- **Autor:** Efraim Costa
- **Software:** Power BI

---

## Visão Geral

<img src="./assets/Screenshot-Dashboard.png" title="Screenshot: Dashboard de Vendas" alt="Dashboard de Vendas" width="80%">

- **Tabela Fato:** Vendas
- **Tabelas Dimensão:** Produtos, Vendedores, Regiões e Categorias (de produtos)
- **Período:** 2014-2017
- **Moeda:** Dólar ($)

---

## Processo

### 1. Carregamento dos Dados (Tabelas)

Nesta 1ª fase, carreguei as tabelas FATO e DIMENSÃO: Vendas, Produtos, Vendedores, Regiões e Categorias.

Elas estão nomeadas em INGLÊS e em 2 formatos diferentes (Excel e CSV):

- `Sales2014.csv`, `Sales2015.csv`, `Sales2016.csv` e `Sales2017.csv`
- `Product.csv`, `Geography.xlsx`, `SalesRep.xlsx`, `Categories.xlsx` e `SubCategories.xlsx`

### 2. Tratamento

Nesta estapa, fiz o TRATAMENTO dos dados, que envolveu:

- mesclar várias tabelas de vendas numa única tabela (`Sales2014`, `Sales2015`... ---> `Sales`)
- transformar colunas fracionadas em porcentagem (0.15 ---> 15%)
- padronizar a data (01.01.2014 ---> 01/01/2014)
- separar um dado para cada coluna, pois alguns estavam agrupados numa só coluna
- traduzir nomes para PT-BR (Germany ---> Alemanha)
- etc.

### 3. Relacionamento

Aqui, estabeleci RELAÇÕES entre as tabelas:

- Vendas <---> Produtos
- Vendas <---> Vendedores
- Vendas <---> Regiões
- Produtos <---> Categorias
- Categorias <---> Subcategorias

### 4. Medições

Após os longos passos anteriores, chegou o momento de definir várias MEDIDAS através de fórmulas DAX.

Estas medidas servem como base para criação de novas colunas, cartões, gráficos e da futura DASHBOARD:

- Custo Total
- Faturamento Total
- Lucro Total
- Margem de Lucro
- etc.

### 5. Dashboard

Com as principais medições feitas, elaborei a DASHBOARD DE VENDAS, contendo:

- Faturamento Total
- Lucro 
- Ticket Médio
- Bombons Vendidos (un.) etc.

Além de GRÁFICOS:

- Faturamento Total ao longo dos ANOS/MESES
- Porcentagem de Vendas por PAÍS
- Desempenho dos VENDEDORES etc.

---
