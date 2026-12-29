# Implementation details

## Evidence and confidence

Evidence reviewed:

- The capstone PDF, including architecture overview, setup steps, SQL examples, and console screenshots.
- Six supplied screenshots, copied under `docs/evidence/screenshots/`.
- `data/samples/sales_data_clean.csv` (100 data rows) and `schemas/sales_schema_new.json`.
- The supplied Dataflow log export, copied under `docs/evidence/logs/`.

“Verified” below means visible in a submitted artifact. It does not imply that the GCP resource is still active or that every documented run succeeded.

## GCP services and identified resources

| Service/resource | Evidence | Status / caveat |
|---|---|---|
| Google Cloud Storage bucket `pathan-rasheed-khan-bucket` | PDF, architecture overview, and log path | Documented. The PDF describes raw/schema paths and a staging location; exact full layout is not fully corroborated. |
| Dataflow batch job `pathan_rasheed_khan_job` | Successful-job screenshot and later log export | Screenshot shows a successful batch job in `asia-south1`. Later log export for the same job name has a missing-file error in `us-central1`; these are separate run contexts. |
| Apache Beam Java SDK 2.75.0 | Successful-job screenshot | Version shown for the batch job. No source code was supplied. |
| Pub/Sub topic `rasheed-khan-business-events` | PDF and Pub/Sub event-test evidence | Topic and `ORDER_CREATED` test event are documented. |
| Pub/Sub subscription `rasheed-khan-business-events-sub` | PDF event-test steps | Used for the documented publish/receive test. Whether this is the Dataflow input subscription is **Not verified**. |
| Dataflow streaming job `rasheed-khan-realtime-processing-rk` | PDF setup steps and processing screenshot | PDF documents `asia-south1`; streaming template and running-job evidence are documented. No job configuration export or source is supplied. |
| BigQuery dataset/table `rasheed_khan_dataset.pathan-rasheed-khan-table` | BigQuery screenshot/PDF | Identified in a table/SQL screenshot; its mapping to the batch good/bad branches is **Not verified**. |
| BigQuery dataset/table `rasheed_khan_realtime_analytics_task7.realtime_events` | PDF streaming setup | Documented as the streaming output. |
| Other datasets/tables in the architecture overview | PDF architecture diagram | Listed in the overview but not sufficiently corroborated by the supplied runtime evidence; not presented here as confirmed pipeline destinations. |

The log export contains project ID `otxitau-lttgcpgeneric`. It is included in the copied evidence file as supplied; review the PDF/screenshots/logs for identifiers before making a public repository public.

## Data formats and schema

- **Batch input:** CSV, with 100 sample rows in the supplied local file.
- **Schema file:** JSON array describing seven fields:

| Field | Schema type |
|---|---|
| `OrderID` | `INTEGER` |
| `CustomerID` | `INTEGER` |
| `ProductID` | `INTEGER` |
| `Quantity` | `INTEGER` |
| `Price` | `FLOAT` |
| `OrderDate` | `DATE` |
| `ProductCategory` | `STRING` |

- **Streaming event:** The PDF shows an `ORDER_CREATED` event represented as JSON. The event schema and producer code are not supplied.

## Transformations and validation

### Batch

- The Dataflow graph shows CSV reading and conversion to BigQuery table rows (`ReadCsvFile` → `ConvertToTableRow`).
- The graph has distinct good-record and bad-record BigQuery write branches.
- The PDF's BigQuery SQL computes `TotalAmount = Quantity * Price`.
- Exact validation predicates, null/type rules, error payload shape, and good/bad destination table names: **Not verified**.
- `TotalAmount` is not present in the supplied seven-field CSV schema; the evidence shows it as a BigQuery SQL update, not as a verified Dataflow transformation.

### Streaming

- The PDF describes simulated business events, Pub/Sub, a Dataflow Pub/Sub-to-BigQuery template, and a BigQuery sink.
- Streaming transformations beyond the template's documented source-to-sink path: **Not verified**.
- Streaming validation, invalid-record handling, and any dead-letter/error destination: **Not verified**.

## Error handling and observed failure

The batch graph supports that good and bad rows were directed to separate BigQuery writes. The code that performs validation and the corresponding tables were not supplied.

The later log export records a `FileNotFoundException` because no file matched:

```text
gs://pathan-rasheed-khan-bucket/raw/sales_data_new.csv/
```

This is a failed input match, not evidence that the earlier successful job failed. The repository's local sample is `sales_data_clean.csv`; the correct GCS object path for a rerun should be confirmed.

## Known limitations and open verification

- No Dataflow source, build/dependency manifest, deployment configuration, or event generator was included; end-to-end reproduction is unavailable.
- Batch accepted/rejected table names and validation criteria: **Not verified**.
- Streaming job's exact Pub/Sub input subscription: **Not verified**.
- Streaming invalid-record/error handling: **Not verified**.
- The PDF overview shows additional/alternate job and subscription labels. Their deployment status is **Not verified**.
- The successful batch screenshot and later log export relate to different run contexts/regions. The artifacts do not establish a single consistent final configuration.
- No throughput, latency, cost, or reliability guarantees are claimed.
