# GitHub Trending Repos — Data + AI Pipeline

An end-to-end Data Engineering + AI Engineering project built on Databricks,
using GitHub's public API to track and analyze trending repositories.

## Overview

This pipeline fetches real-time trending repositories from GitHub across 5 programming
languages, processes them through a Medallion Architecture, and layers AI on top
for intelligent trend analysis and semantic search.

## Architecture

<img width="825" height="677" alt="architecture diagram of project" src="https://github.com/user-attachments/assets/49d8fb41-810c-4097-8f47-90310a1d536f" />


## Pipeline Layers

### Data Engineering — Medallion Architecture
- **Bronze** — Raw JSON ingestion from GitHub API into Delta Lake
- **Silver** — Cleaned, typed, deduplicated structured table
- **Gold** — Top 10 repos per language ranked by stars

### AI Engineering
- **LLM Trend Analysis** — Auto-generated insights from Gold table data
- **Semantic Embeddings** — Sentence Transformers (all-MiniLM-L6-v2) on repo data
- **Semantic Search** — Find repos by meaning using cosine similarity

## Tech Stack

| Layer | Tools |
|---|---|
| Data Processing | PySpark, Databricks |
| Storage | Delta Lake |
| Orchestration | Databricks Notebooks |
| AI / LLM | Sentence Transformers, Groq API |
| Visualization | Databricks displayHTML |
| Data Source | GitHub REST API |

## Dashboard Features
- Live repo stats across 5 languages
- Star and fork trend charts by language
- AI-generated trend summary
- Real-time semantic search

## Results

- 200 repos tracked across Python, JavaScript, Rust, Go, SQL
- Bronze → Silver → Gold pipeline fully operational
- Semantic search running on 384-dimensional embeddings
- LLM insights auto-generated from live data

## Author

**Warda Iftikhar** — Learning Data Engineering & AI Engineering
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/warda-iftikhar-791310258/)

## Learning Journey

This project was built as part of my Data Engineering learning journey —
3 months in, building every week.
