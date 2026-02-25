# AI Lab – Single-VM Environment

DataOps, DevOps, MLOps, and AIGovernance on one VM using **ClearML**, **Evidently**, and **Soda Core** (all open source).

**Deploy target:** `admin@192.168.100.22` (or your VM host). After deployment, open ClearML at **http://192.168.100.22:8080** and Evidently at **http://192.168.100.22:8000**.

---

## Prerequisites

- **Docker** and **Docker Compose** (v2) on the VM
- **Linux**: increase `vm.max_map_count` for Elasticsearch (ClearML):
  ```bash
  sudo sysctl -w vm.max_map_count=262144
  echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
  ```
- **VM**: 8 GB RAM minimum, 16 GB recommended; 4+ vCPUs

---

## Deploy on the VM

1. Copy this repo to the VM (from your laptop):
   ```bash
   scp -r ai-lab admin@192.168.100.22:~
   ```

2. SSH into the VM:
   ```bash
   ssh admin@192.168.100.22
   ```

3. In the project directory, create env from the example and set the VM host (already set for 192.168.100.22):
   ```bash
   cd ~/ai-lab
   cp .env.example .env
   # Edit .env and add ClearML API keys after first login (see below).
   ```

4. Start the stack:
   ```bash
   docker compose up -d
   ```

5. Wait for services to be healthy (Evidently and ClearML may take 1–2 minutes). Then open:
   - **ClearML:** http://192.168.100.22:8080  
   - **Evidently:** http://192.168.100.22:8000  

---

## First-time ClearML setup

1. Open http://192.168.100.22:8080 and complete the one-time wizard (create admin user, etc.).
2. In ClearML Web: **Settings → Workspace → Create credentials** (e.g. for “Agent” or “Pipeline”).
3. Put the **Access Key** and **Secret Key** into `.env` as `CLEARML_AGENT_ACCESS_KEY` and `CLEARML_AGENT_SECRET_KEY`, then restart the stack if the agent didn’t start:
   ```bash
   docker compose up -d
   ```

---

## Evidently

- **UI:** http://192.168.100.22:8000  
- **From Python (e.g. laptop or runner container):** send snapshots to the UI with:
  ```python
  from evidently.ui.remote import RemoteWorkspace
  workspace = RemoteWorkspace("http://192.168.100.22:8000")
  ```
- Storage is PostgreSQL inside the stack; workspace data is in the `evidently_workspace` volume.

---

## Soda Core (data quality)

Soda runs as a CLI (no separate service). Options:

**Option A – Runner container (same network as Postgres/ClearML):**

```bash
# Start the tools profile once so the runner can reach postgres/evidently-service
docker compose --profile tools up -d runner
# Run a scan (point configuration.yml at your data source)
docker compose --profile tools run --rm runner soda scan /app/soda/configuration.yml /app/soda/checks.yml
```

Edit `soda/configuration.yml` and `soda/checks.yml` for your datasets and checks. The example config targets the Evidently Postgres container (`postgres:5432`). For your own DB, add a new data source and use it in your checks.

**Option B – ClearML pipeline:** Add a step that runs the runner image (or a script that runs `soda scan`) and logs the result as an artifact.

**Option C – Host:** Install `soda-core` and `soda-core-postgres` on the VM and run `soda scan` against `192.168.100.22:5433` (Evidently Postgres is mapped to 5433 on the host).

See [docs/DATAOPS_FLOW.md](docs/DATAOPS_FLOW.md) for how Soda, ClearML, and Evidently fit together.

---

## Optional: reverse proxy

To serve ClearML and Evidently from a single entrypoint (e.g. port 80):

1. Uncomment the `proxy` service and its volume in `docker-compose.yml`.
2. Run: `docker compose up -d`
3. Open http://192.168.100.22/clearml and http://192.168.100.22/evidently (ClearML may require subpath configuration in its settings if used behind a path).

---

## Ports (host)

| Port | Service        |
|------|----------------|
| 8080 | ClearML Web    |
| 8008 | ClearML API    |
| 8081 | ClearML Files  |
| 8000 | Evidently UI   |
| 5433 | Evidently Postgres (optional, for external Soda or tools) |

---

## Pillars

| Pillar         | Tools and usage |
|----------------|------------------|
| **DataOps**    | Soda (data quality checks), ClearML (dataset versioning), Evidently (data quality/drift reports). |
| **DevOps**     | ClearML (pipelines, agents, queues, CI/CD integration). |
| **MLOps**      | ClearML (experiments, model registry), Evidently (model monitoring, drift). |
| **AIGovernance** | Evidently (fairness, bias, transparency; OSS and auditable). |

---

## References

- [ClearML Server deployment](https://clear.ml/docs/latest/docs/deploying_clearml/clearml_server_linux_mac/)
- [Evidently self-hosting](https://docs.evidentlyai.com/docs/setup/self-hosting)
- [Soda Core](https://docs.soda.io/soda-core/overview-main.html)
