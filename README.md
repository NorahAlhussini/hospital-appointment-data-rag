# Hospital Appointment Data & RAG Assistant

**Data engineering for reliable healthcare analytics and policy retrieval**

I built this project to demonstrate how hospital appointment data can be validated before it is used for analytics or AI applications.

## The problem

Missing patient IDs, invalid statuses, negative waiting times and duplicate appointment IDs can lead to misleading reports and unreliable decisions.

## The solution

A data pipeline that separates valid records from failed records, stores them in Delta Lake, and demonstrates analytics and policy retrieval.

```mermaid
flowchart TD
    A[Synthetic appointment CSV] --> B[Spark ingestion]
    B --> C[Data quality checks]
    C --> D{Quality gate}
    D -->|PASS| E[Trusted Delta table]
    D -->|FAIL| F[Quarantine Delta table]
    E --> G[Appointment analytics]
    H[Hospital policy knowledge base] --> I[BM25 retrieval]
    J[User question] --> I
    I --> K[Policy-based answer]
```

## What the project covers

| Component | Purpose |
| --- | --- |
| Data quality | Completeness, validity, non-negative wait times and uniqueness |
| Quality gate | PASS records go to trusted data; FAIL records go to quarantine |
| Delta Lake | Stores trusted and quarantined records separately |
| Analytics | Appointments by department, average wait times and status counts |
| Policy assistant | BM25 retrieval and a basic confidence check |

## Technologies

Python · PySpark · Delta Lake · BM25 · Google Colab / Jupyter

## Run the project

1. Open [Hospital_Appointment_Data_RAG.ipynb](Hospital_Appointment_Data_RAG.ipynb) in Google Colab or a compatible Jupyter environment.
2. Run the setup cells and then the notebook in order.
3. Review the quality gate, Delta tables, analytics and policy-retrieval examples.

## Current status

Educational prototype built with synthetic appointment data. The policy assistant retrieves answers using BM25; it does not yet use an LLM to generate answers. Future improvements include semantic retrieval, LLM integration, monitoring and streaming ingestion.

Developed as part of my learning in modern data engineering for AI systems at [SDAIA Academy](https://github.com/SDAIAAcademy).
