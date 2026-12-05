# Hi, I'm Patrick 👋

**Backend Python & Data Engineering · event-driven systems, data quality, observability**

Rio de Janeiro, Brazil 🇧🇷 · [LinkedIn](https://www.linkedin.com/in/patrick-guedes-de-melo-7b283a161/)

[English](#about) · [Português](#português)

## About

I'm a Software Engineering student at Estácio (6th semester, graduating in December 2027). Before software, I spent **8 years in operational maintenance of electromechanical equipment**: technical manuals, HMI/PLC (IHM/CLP) screens and alarms, and work tracked against SLAs.

That background is how I write backends. I start from what happens when a part fails, how I will know, and how fast it can recover, then make the answer visible with retries, dead-letter queues, health checks, traces, and tests.

I like turning raw data into something you can measure, trust, and explain. NFL tracking data is where I practice that most.

> These are portfolio projects. Each repository README says what is simulated and what is real code.

## From the maintenance floor to the backend

| In industrial maintenance | In my code |
|---|---|
| Technical manuals and procedures | READMEs with architecture, run steps, and written design decisions |
| HMI/PLC states and alarms | Health checks, JSON logs, and OpenTelemetry traces in Jaeger |
| Fail-safe behavior and failure modes | Retry with delay, dead-letter queues, and rejected events stored with the reason |
| SLA and downtime tracking | Latency and error views over generated telemetry |
| Preventive-maintenance checklists | pytest, and GitHub Actions on the repositories that include a workflow |

## Featured projects

- **[NFL-BigDataBowl2027](https://github.com/ptkguedes/NFL-BigDataBowl2027)**: pre-registered analysis of NFL Combine tracking against in-game outcomes. The write-up includes a defensive-back result that failed its own reliability check. Tests use synthetic fixtures; the competition CSVs are not in the repository.
- **[data-quality-engine](https://github.com/ptkguedes/data-quality-engine)**: FastAPI ingestion with a composable data-quality rule engine, async PostgreSQL, and OpenTelemetry tracing to Jaeger. Every event is adjudicated, and rejected events are stored with the exact reason. Local Docker Compose demo.
- **[async-event-worker](https://github.com/ptkguedes/async-event-worker)**: FastAPI publisher and RabbitMQ worker with TTL-based retry, a dead-letter queue, idempotent claims, and Alembic migrations. The business handler is simulated; the delivery, claim, and failure path is the real code.
- **[telemetry-observability-pipeline](https://github.com/ptkguedes/telemetry-observability-pipeline)**: a synthetic producer writes to SQLite (WAL), FastAPI aggregates, and a Streamlit dashboard shows latency and errors, with distributed traces in Jaeger. The service names are labels on generated events.
- **[local-data-lakehouse](https://github.com/ptkguedes/local-data-lakehouse)**: medallion pipeline (bronze, silver, gold) with DuckDB and Parquet, on a laptop. Bronze is a fixed simulated flight sample.
- **[lightweight-rag-api](https://github.com/ptkguedes/lightweight-rag-api)**: semantic search with Sentence Transformers (`all-MiniLM-L6-v2`) and ChromaDB. Retrieval only, with no generation step.

## Stack

- **Backend:** Python, FastAPI, SQLAlchemy (async), PostgreSQL, RabbitMQ, Alembic, Docker
- **Data:** pandas, NumPy, DuckDB, Parquet, Streamlit
- **Observability:** OpenTelemetry, Jaeger, structured JSON logging
- **Quality:** pytest; ruff and GitHub Actions on the repositories that include them
- **Also:** React, Vite, and Tailwind CSS ([ornah-home](https://github.com/ptkguedes/ornah-home)); Azure AI Text Analytics ([azure-ai-python-labs](https://github.com/ptkguedes/azure-ai-python-labs), with a local simulation when no credentials are set)

## Also on GitHub

- **[PGRScore](https://github.com/ptkguedes/PGRScore)**: a custom 40–99 player index on NFL Big Data Bowl 2022 data, shown in a static dashboard. The S3 and DynamoDB pieces in that README are simulated locally.
- **[quant-risk-engine](https://github.com/ptkguedes/quant-risk-engine)**: mean, standard deviation, and parametric (Gaussian) Value at Risk. The example run uses a simulated return series.

## Beyond the code

- 🏈 NFL data is my favorite playground: Combine tracking, in-game outcomes, and player indexes.
- 🔬 Curious about nanotechnology combined with AI and data analysis.
- 🎮 Off the keyboard: video games, crime-scene books, Harry Potter, and The Lord of the Rings.

## Português

Estudante de Engenharia de Software (Estácio, 6º semestre, formatura em dezembro de 2027), com **8 anos de manutenção operacional de equipamentos eletromecânicos** (manuais técnicos, IHM/CLP e acompanhamento de SLA). Hoje escrevo backends em Python pensando primeiro na falha: retry, dead-letter queue, health check, traces e testes. Gosto de transformar dado bruto em algo que dá para medir, confiar e explicar.

Os projetos em destaque são de portfólio, e cada README diz o que é simulado: amostra fixa de voos, telemetria gerada, processamento simulado no worker, busca sem etapa de geração, e um resultado da NFL que não passou no próprio teste de confiabilidade. A descrição de cada projeto está em inglês, na seção Featured projects.
