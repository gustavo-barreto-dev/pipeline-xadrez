# Pipeline de Dados de Xadrez

Pipeline de dados de ponta a ponta sobre **291 milhões de partidas de xadrez online**: ingere a base aberta do Lichess, organiza tudo em um data lake e em um data warehouse, e entrega dashboards e consultas em linguagem natural.

A pergunta que guia o projeto: **como a pandemia e a série *O Gambito da Rainha* mudaram o xadrez online?**

> **Status:** em construção. O módulo 0 (ambiente e repositório) está pronto, e o próximo é o módulo 1 (Docker). Este README mostra o objetivo final; o que ainda não existe está marcado no roadmap abaixo.

## Por que este projeto existe

Este é um projeto de portfólio para engenharia de dados. Cada peça cobre algo que as vagas da área pedem: ingestão idempotente, orquestração, data lake com camadas, processamento distribuído, modelagem dimensional, testes de qualidade, CI e publicação dos dados.

## Arquitetura

```mermaid
flowchart LR
    subgraph Fontes
        LI[Lichess · partidas<br/>4 meses em .pgn.zst]
        CT[Lichess · contagem<br/>de partidas por mês]
        OP[chess-openings<br/>lista de aberturas]
    end

    subgraph R2["Cloudflare R2 (data lake)"]
        BR[(Bronze<br/>arquivos crus)]
        SI[(Silver<br/>Parquet)]
    end

    subgraph PC["Meu PC (Docker)"]
        AF[Airflow<br/>orquestração]
        SP[pandas → Spark<br/>transformação]
        DBT[dbt<br/>modelagem e testes]
        PG[(Postgres<br/>gold completa)]
        MCP[Servidor MCP<br/>perguntas em linguagem natural]
    end

    subgraph Railway
        PGR[(Postgres<br/>só os resumos)]
        API[FastAPI]
        WEB[Dashboard web<br/>+ monitoramento]
    end

    LI --> BR
    CT --> BR
    OP --> BR
    BR --> SP --> SI
    SI --> DBT --> PG
    PG --> PBI[Power BI]
    PG --> MCP
    PG -- resumos --> PGR --> API --> WEB
    AF -. comanda .-> BR & SP & DBT & PGR
```

| Camada | O que guarda | Ferramenta | Onde fica |
| --- | --- | --- | --- |
| Bronze | Arquivos exatamente como vieram das fontes | Python | Cloudflare R2 |
| Silver | Partidas e lances limpos e tipados, em Parquet particionado por ano e mês | pandas, depois Spark | Cloudflare R2 |
| Gold completa | Star schema com uma linha por partida | dbt + Postgres | Meu PC |
| Gold resumida | Tabelas já agregadas, calculadas a partir da gold completa | dbt + Postgres | Meu PC, com cópia no Railway |
| Monitoramento | Uma linha por execução do pipeline (`pipeline_runs`) | Airflow + Postgres | Meu PC, com cópia no Railway |

O site lê só os resumos no Railway, então continua no ar com o PC desligado.

## Fontes de dados

- **[Lichess Open Database](https://database.lichess.org/):** todas as partidas ranqueadas do site, em um arquivo PGN compactado por mês. Licença CC0.
- **[Contagem de partidas por mês](https://database.lichess.org/standard/counts.txt):** quantas partidas o Lichess teve em cada mês, de 2013 até hoje. Mostra a curva completa de crescimento.
- **[chess-openings](https://github.com/lichess-org/chess-openings):** código ECO, nome e lances de cada abertura.

O projeto processa quatro meses completos, um para cada momento da história:

| Mês | Momento | Partidas | Arquivo compactado |
| --- | --- | --- | --- |
| fev/2020 | Antes da pandemia | 44,0 milhões | 12,9 GB |
| abr/2020 | Lockdown | 73,2 milhões | 22,2 GB |
| nov/2020 | Depois da estreia de *O Gambito da Rainha* | 78,3 milhões | 23,2 GB |
| jan/2021 | Pico | 95,9 milhões | 30,8 GB |
| **Total** | | **291,4 milhões** | **89,1 GB** |

## Tabelas

| Camada | Tabela | Uma linha por |
| --- | --- | --- |
| Silver | `partidas` | Partida: jogadores, Elo, resultado, ritmo, abertura e término |
| Silver | `lances` | Lance de cada jogador: relógio, tempo gasto e avaliação do Stockfish, quando existe |
| Silver | `contagem_mensal` | Mês, de 2013 até hoje |
| Gold | `fato_partida` | Partida |
| Gold | `dim_jogador`, `dim_abertura`, `dim_ritmo`, `dim_data`, `dim_termino` | Jogador, abertura, ritmo, dia e tipo de término |
| Gold | Resumos | Combinação já agregada, como mês × abertura × ritmo |

Os lances somam bilhões de linhas, por isso ficam só na silver, em Parquet. A gold recebe apenas os números agregados deles.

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

O pipeline nasce com uma amostra de cerca de 100 mil partidas e só depois processa os quatro meses completos.

- [ ] **Fundamentos:** ambiente e repositório, Docker, exploração dos dados
- [ ] **Pipeline:** ingestão para a bronze, data lake no R2, Airflow, silver com pandas
- [ ] **Data warehouse e BI:** modelagem dimensional, dbt com testes, dashboard no Power BI *(MVP)*
- [ ] **Escala e publicação:** Spark nos quatro meses completos, CI, API e dashboard web no Railway, servidor MCP

## Estrutura do repositório

```
pipeline-xadrez/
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
