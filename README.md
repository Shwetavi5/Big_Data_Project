# COVID-19 Vaccination Analytics Pipeline on Google Cloud

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Apache Beam](https://img.shields.io/badge/Apache%20Beam-FF6D00?logo=apache&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white) ![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)

A **batch + streaming data pipeline** on Google Cloud Platform that ingests global COVID-19 vaccination data, transforms it with **Apache Beam on Cloud Dataflow**, stores it in **BigQuery**, and visualizes it in **Google Data Studio** (Looker Studio).

Built as a team project for DATA 228 (Big Data Technologies) at San José State University.

## Architecture

```text
 Batch CSV ─► Cloud Storage ─► Cloud Function ─┐
                                                ├─► Pub/Sub ─► Dataflow (Apache Beam) ─► BigQuery ─► Data Studio
 Streaming records ─► Python publisher ────────┘
```

| Stage | GCP service | Role |
|---|---|---|
| Ingestion | Cloud Storage, Cloud Functions, Pub/Sub | A new CSV in the bucket triggers a Cloud Function that publishes to Pub/Sub; a Python publisher streams records row by row |
| Processing | Cloud Dataflow (Apache Beam) | Reads both feeds, cleans and aggregates them in fixed time windows |
| Storage | BigQuery | Scalable analytical store for the processed data |
| Visualization | Data Studio | Dashboards on vaccination progress |

## Dataset

**COVID-19 World Vaccination Progress** (Our World in Data): daily country-level data from December 2020, including total vaccinations, people vaccinated, people fully vaccinated, daily vaccinations, vaccination rates and vaccine types.

## Pipeline transforms

`ReadFromPubSub` → `Map` / `FlatMap` (parse and clean) → `window.FixedWindows` → `GroupByKey` / `CoGroupByKey` (aggregate and join) → `Flatten` (merge batch and stream) → `WriteToBigQuery`

Data preparation handles missing values and drops columns not needed for the analysis.

## Questions answered

- Which vaccines are used most, globally and by country?
- How do partial vs. full vaccination trends compare?
- Which vaccine categories are most widely used?
- Which countries have the highest vaccination rates?

## Repository contents

| File | Description |
|---|---|
| `publish_vdata.py` | Streams records from `vaccinations-stream.csv` to a Pub/Sub topic |
| `Pipeline_Final.py`, `merge_pipeline.py` | Apache Beam pipelines (batch + streaming) |
| `vpipeline_test.py` | Pipeline test script |
| `vaccinations-batch.csv`, `vaccinations-stream.csv` | Sample batch and streaming input data |
| `Vaccination_present.pdf` | Project presentation |

## Setup

```bash
pip install apache-beam[gcp] google-cloud-storage google-cloud-bigquery google-cloud-pubsub
```

Create a Cloud Storage bucket, a Pub/Sub topic, and a BigQuery dataset in your GCP project, update the project and topic names in the scripts, then run the publisher and launch the Beam pipeline on the Dataflow runner.

## Future work

- Correlate vaccination progress with case and death data
- Forecast vaccination trends with machine learning

## Team

Shwetarani · Samhitha Upadhyaya · Vamshi Krushna

## Skills demonstrated

Data engineering · batch and stream processing · Apache Beam · GCP (Pub/Sub, Dataflow, BigQuery, Cloud Functions, Cloud Storage) · data visualization
