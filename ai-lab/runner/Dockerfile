# Runner image: Soda Core + ClearML + Evidently clients
# Use as ClearML agent base or standalone container for data quality scans and reporting
FROM python:3.11-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Soda Core + Postgres connector (add soda-spark, soda-pandas etc. as needed)
RUN pip install --no-cache-dir \
    soda-core \
    soda-core-postgres \
    clearml \
    evidently

# Optional: run as ClearML agent or cron-driven Soda scans
# CMD ["clearml-agent", "daemon", "--queue", "default"]
# Or: CMD ["soda", "scan", "/app/soda/configuration.yml", "/app/soda/checks.yml"]

CMD ["bash"]
