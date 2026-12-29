# Pipeline flow

This document separates what is visible in the provided evidence from what is not established by that evidence.

## Batch processing

### Evidence-backed flow

1. **Input — Cloud Storage:** The PDF documents the bucket `pathan-rasheed-khan-bucket` and sales CSV/schema objects. The workspace sample is `sales_data_clean.csv`; the supplied JSON schema is in `schemas/`.
2. **Read and convert — Dataflow:** The successful job screenshot shows `ReadCsvFile` followed by `ConvertToTableRow`. It identifies the batch job as `pathan_rasheed_khan_job` and shows Apache Beam Java SDK 2.75.0.
3. **Accepted/rejected split:** The graph shows separate “Insert good records into BigQuery” and “Insert bad records into BigQuery” branches. The graph verifies separate branches, but does not reveal the predicate/validation rules or exact destination table names.
4. **BigQuery:** A table screenshot identifies `rasheed_khan_dataset.pathan-rasheed-khan-table`. The PDF also shows a BigQuery SQL update calculating `TotalAmount = Quantity * Price`. Available evidence does not prove that the screenshot table is one of the two branches above.

### Run discrepancy

The exported log file describes a later job named `pathan_rasheed_khan_job` in `us-central1`. It records the error:

```text
No files matched spec: gs://pathan-rasheed-khan-bucket/raw/sales_data_new.csv/
```

The successful screenshot is a separate run and shows a different region. The uploaded local CSV is named `sales_data_clean.csv`. The logs establish that the referenced object pattern was not matched for that later run; they do not establish which object was present in the bucket at the time.

## Real-time streaming

1. **Event source:** The PDF says a Python event generator simulates incoming business events and names `event_generator.py`. That script is not included, so its payload-generation logic and execution cannot be independently checked.
2. **Pub/Sub:** The PDF describes publishing and receiving an `ORDER_CREATED` JSON event on topic `rasheed-khan-business-events`. It names `rasheed-khan-business-events-sub` for the event test. The exact subscription configured as the streaming Dataflow input is **Not verified**; the architecture overview contains alternate subscription labels.
3. **Dataflow:** The PDF describes the “Pub/Sub Subscription to BigQuery” streaming template and job `rasheed-khan-realtime-processing-rk`; a screenshot shows the job processing activity. The template configuration/source is not supplied.
4. **BigQuery:** The documented streaming destination is dataset `rasheed_khan_realtime_analytics_task7`, table `realtime_events`.
5. **Invalid events:** No streaming validation branch, dead-letter destination, or invalid-event policy is established by the supplied code/screenshots/logs. This is **Not verified**.

## Conceptual versus implemented

The supplied PDF's architecture overview lists additional job and resource labels that are not consistently present in the console screenshots. This repository does not treat those labels as confirmed deployments. It shows the captured batch branches and the streaming path described by the task instructions, while marking the exact streaming subscription and batch branch table names as unverified.
