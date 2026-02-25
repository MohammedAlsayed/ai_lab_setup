# DataOps flow (AI Lab)

How **Soda Core**, **ClearML**, and **Evidently** work together for data and model operations on the single-VM AI Lab.

## Roles

| Tool | Role in DataOps |
|------|------------------|
| **Soda Core** | Raw data quality: run `soda scan` with SodaCL checks (row counts, freshness, duplicates, schema) against your datasets (Postgres, Pandas, Spark). No server; runs in pipelines or cron. |
| **ClearML** | Dataset versioning and pipeline orchestration: version datasets (Hyper-Datasets), run pipelines whose steps can run Soda, train models, and log artifacts. |
| **Evidently** | Data and model monitoring: data quality reports, drift detection, dataset comparisons. Python client sends snapshots to the Evidently UI. |

## Typical flow

1. **Ingest / raw data**  
   Data lands in a store (e.g. Postgres, files). Optionally, a ClearML pipeline step or cron runs **Soda** checks and fails the pipeline or alerts if checks fail.

2. **Version and prepare**  
   Use **ClearML** to register and version datasets. Pipeline steps can run Soda again on derived datasets and log the scan results as ClearML artifacts.

3. **Train and register**  
   ClearML runs training tasks, logs models and metrics. Evidently can evaluate the same data (e.g. drift, quality) and send reports to the **Evidently** UI.

4. **Monitor in production**  
   **Evidently** dashboards show data quality, drift, and model performance. Reports/snapshots are sent from your serving code or a batch job using the Evidently Python API (`RemoteWorkspace("http://192.168.100.22:8000")` or `http://evidently-service:8000` from another container).

## Running Soda in the lab

- **Using the runner container** (on the same Docker network as Postgres and ClearML):
  ```bash
  docker compose --profile tools run --rm runner soda scan /app/soda/configuration.yml /app/soda/checks.yml
  ```
  Point `soda/configuration.yml` at your data source (e.g. `postgres` host for Evidently’s DB, or your own DB). Edit `soda/checks.yml` to match your tables and checks.

- **Inside a ClearML pipeline**  
  Add a pipeline step that runs the runner image (or a step that installs Soda and runs `soda scan`), then logs the scan output or artifact to ClearML.

- **From the host**  
  Install Soda Core locally (`pip install soda-core soda-core-postgres`), then run `soda scan` against the VM’s Postgres (e.g. `192.168.100.22:5433` if Evidently Postgres is exposed).

## Sending data to Evidently

From any Python process that can reach the Evidently service (e.g. runner container, ClearML agent, or your laptop with network access to the VM):

```python
from evidently.ui.remote import RemoteWorkspace

workspace = RemoteWorkspace("http://192.168.100.22:8000")  # or http://evidently-service:8000 from another container
# Create project, run reports, add snapshots; they appear in the Evidently UI.
```

See [Evidently self-hosting](https://docs.evidentlyai.com/docs/setup/self-hosting) and the Evidently Python docs for projects, snapshots, and report types (data quality, drift, model performance, fairness).
