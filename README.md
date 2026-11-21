# Pipeline de Dados de FIIs

Pipeline de dados de ponta a ponta sobre **fundos imobiliários (FIIs)** da bolsa brasileira: ingere dados públicos da B3 e da CVM, organiza tudo em um data lake e em um data warehouse, e entrega dashboards e consultas em linguagem natural.

> **Status:** em construção. O projeto está no módulo 0 (ambiente e repositório) de 16. Este README mostra o objetivo final; o que ainda não existe está marcado no roadmap abaixo.

## Por que este projeto existe

Este é um projeto de portfólio para engenharia de dados. Cada peça cobre algo que as vagas da área pedem: ingestão incremental, orquestração, data lake com camadas, modelagem dimensional, testes de qualidade, CI e publicação dos dados.

## Arquitetura

```mermaid
flowchart LR
    subgraph Fontes
        B3[B3 · série histórica<br/>de cotações]
        CVM[CVM · informes<br/>de FIIs]
    end

    subgraph PC["Meu PC (Docker)"]
        AF[Airflow<br/>orquestração]
        SP[pandas → Spark<br/>transformação]
        DBT[dbt<br/>modelagem e testes]
    end

    subgraph R2["Cloudflare R2 (data lake)"]
        BR[(Bronze<br/>arquivos crus)]
        SI[(Silver<br/>Parquet)]
    end

    subgraph Railway
        PG[(Postgres<br/>gold · star schema)]
        API[FastAPI]
        WEB[Dashboard web<br/>+ monitoramento]
    end

    B3 --> BR
    CVM --> BR
    BR --> SP --> SI
    SI --> DBT --> PG
    PG --> API --> WEB
    PG --> PBI[Power BI]
    PG --> MCP[Servidor MCP<br/>perguntas em linguagem natural]
    AF -. comanda .-> BR & SP & DBT
```

| Camada | O que guarda | Ferramenta | Onde roda |
| --- | --- | --- | --- |
| Bronze | Arquivos exatamente como vieram das fontes | Python | Cloudflare R2 |
| Silver | Dados limpos e tipados, em Parquet particionado por data | pandas, depois Spark | Cloudflare R2 |
| Gold | Tabelas prontas para análise, em star schema | dbt + Postgres | Railway |
| Monitoramento | Uma linha por execução do pipeline (`pipeline_runs`) | Airflow + Postgres | Railway |

## Fontes de dados

- **[Série histórica de cotações da B3 (COTAHIST)](https://www.b3.com.br/pt_br/market-data-e-indices/servicos-de-dados/market-data/historico/mercado-a-vista/cotacoes-historicas/):** cotação diária de todos os ativos negociados na bolsa, desde 1995. Arquivo de texto de largura fixa.
- **[Informes de FIIs da CVM](https://dados.cvm.gov.br/dataset/fii-doc-inf_mensal):** patrimônio, número de cotistas e composição de cada fundo, entregues mensal e trimestralmente.

As duas fontes são públicas e gratuitas. O cruzamento entre elas (cotação × patrimônio) é o que permite calcular indicadores como o P/VP.

## Stack

| Área | Ferramentas |
| --- | --- |
| Linguagens | Python, SQL |
| Orquestração | Apache Airflow |
| Processamento | pandas, Apache Spark (PySpark) |
| Armazenamento | Cloudflare R2 (API S3), PostgreSQL |
| Transformação e qualidade | dbt, pytest, ruff |
| Infraestrutura | Docker, Docker Compose, GitHub Actions, Railway |
| Visualização | Power BI, FastAPI + HTML/JavaScript + Chart.js |
| IA | Servidor MCP (Model Context Protocol) |

## Roadmap

- [ ] **Fundamentos:** ambiente e repositório, Docker, exploração dos dados
- [ ] **Pipeline:** ingestão para a bronze, data lake no R2, Airflow, silver com pandas
- [ ] **Data warehouse e BI:** modelagem dimensional, dbt com testes, dashboard no Power BI *(MVP)*
- [ ] **Escala e publicação:** migração para Spark, CI, API e dashboard web no Railway, servidor MCP

## Estrutura do repositório

```
pipeline-fiis/
├── notebooks/   # exploração dos dados
├── src/         # código do pipeline
├── tests/       # testes automatizados
└── .env.example # modelo das variáveis de ambiente (sem valores)
```

Novas pastas (DAGs do Airflow, projeto dbt, API, dashboard) entram conforme o projeto avança.

## Como rodar

Em construção. As instruções entram aqui quando o primeiro pipeline estiver funcionando.

## Autor

**Gustavo Barreto** · [LinkedIn](https://www.linkedin.com/in/gustavo-barreto-dev/)
