# GCP Retail Data Engineering Project:-

A cloud data engineering project showcasing **two ways to process retail data** on Google Cloud Platform (GCP): **batch processing** for historical CSV files and **real-time streaming** for live business events.

> **About this repository:** This repo serves as a documented showcase of the project using screenshots, architecture diagrams, sample data, schemas, logs, and the original capstone report. The actual pipeline source code (`event_generator.py` and Dataflow code) is not included, so every claim in this README clearly distinguishes between verified evidence and missing components.

---

## Project Overview:-

Businesses generate data in two main ways: in bulk (like daily sales spreadsheets) and continuously (like live customer orders). This project demonstrates how GCP handles both:

1. **Batch Pipeline** — Takes a CSV file of retail sales from Cloud Storage, transforms and splits the records in Dataflow, and stores the results in BigQuery for reporting.
2. **Real-Time Streaming Pipeline** — Captures live JSON events (such as `ORDER_CREATED`) via Pub/Sub, streams them through Dataflow in real time, and lands them in BigQuery for instant analytics.

---

## Architecture

![Evidence-based architecture for batch and streaming pipelines](docs/architecture.png)

*Editable diagram sources:* [SVG](docs/architecture.svg) · [Mermaid](docs/architecture.mmd)

### 1. Batch Processing (CSV to BigQuery)

```text
Sales CSV (Cloud Storage) ──► Dataflow (Read & Convert) ──► BigQuery (Good / Bad Branches)
