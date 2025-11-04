# Operations & Monitoring

This page documents how the CyberOracle platform manages runtime operations, health monitoring, and observability across all deployed components.

---

## 1. Monitoring Overview

CyberOracle uses a containerized monitoring stack based on **Prometheus** and **Grafana** to track system performance, API metrics, and DLP activity.

| Tool | Purpose |
|------|----------|
| **Prometheus** | Collects metrics and time-series data from running containers. |
| **Grafana** | Visualizes metrics and logs in customizable dashboards. |
| **FastAPI / Uvicorn Logs** | Provides detailed traces for each request and response cycle. |

---

## 2. Running the Monitoring Stack

To bring up all services (FastAPI, Postgres, Prometheus, and Grafana):

```bash
docker compose up --build