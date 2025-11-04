# Architecture & Components

CyberOracle’s architecture combines secure AI request routing, data compliance enforcement, and observability through containerized microservices.

---

## 🧠 1. System Overview
[Client UI]
↓
[FastAPI Gateway] → [AI Models / External LLM APIs]
│
├──> [PostgreSQL Database]
├──> [DLP / Presidio Service]
└──> [Monitoring: Prometheus + Grafana]

**Description:**  
CyberOracle acts as a secure gateway that manages all AI/LLM traffic.  
Requests pass through the FastAPI layer, where data loss prevention (DLP) middleware scans for sensitive content before sending queries to third-party AI models.  
The system logs, monitors, and enforces compliance rules throughout the workflow.

---

## ⚙️ 2. Core Components

| Component | Description |
|------------|-------------|
| **FastAPI Gateway** | Central API service handling authentication, routing, and DLP enforcement. |
| **PostgreSQL Database** | Stores audit logs, user data, and compliance reports. |
| **Presidio Analyzer & Anonymizer** | Detects and masks sensitive information in real time. |
| **Docker Compose** | Manages containerized deployment for the backend, database, and monitoring stack. |
| **Monitoring Stack (Prometheus + Grafana)** | Tracks system metrics, performance, and service health. |

---

## 🔐 3. Security & Compliance Features

- **Data Loss Prevention (DLP):**  
  The middleware uses Microsoft Presidio to identify and sanitize PII (e.g., names, SSNs, credit card numbers) before transmitting data.

- **Access Control:**  
  The FastAPI gateway enforces authentication and authorization for all endpoints.

- **Environment Isolation:**  
  All secrets are loaded from environment variables using `python-dotenv`.  
  Real credentials are never committed to Git.

- **File Integrity & Logging:**  
  Database entries and logs track file changes, API requests, and system health checks.

---

## 🧩 4. Application Flow

1. **Client Request:** A user or API client sends a query to CyberOracle.  
2. **Gateway Layer:** FastAPI middleware intercepts and validates input.  
3. **DLP Enforcement:** Presidio scans and anonymizes sensitive fields.  
4. **External Model Call:** The sanitized query is sent to an AI/LLM API.  
5. **Response Handling:** The gateway logs the transaction and returns the output to the client.  
6. **Monitoring:** Prometheus collects metrics and Grafana displays visual dashboards.

---

## 🗃️ 5. Related Files & Directories

| Path | Description |
|------|--------------|
| `app/main.py` | FastAPI application entry point |
| `app/middleware/` | DLP and logging middleware modules |
| `app/routes/` | API endpoints and route definitions |
| `app/db/` | Database models and async session logic |
| `docker-compose.yml` | Multi-service orchestration (FastAPI, Postgres, Prometheus, Grafana) |
| `docs/threat-modeling/STRIDE-v1.md` | Threat modeling and risk assessment documentation |

---

## 🧱 6. Future Enhancements

- Implement **Zero-Trust access policies** for internal components  
- Add **OAuth2-based authentication** for API clients  
- Automate **compliance report generation** (GDPR / HIPAA)  
- Expand monitoring with **alerting pipelines** for abnormal activity  

---

**Next:** [[Operations & Monitoring]]  
**Back:** [[Home]]