# CyberOracle Project Wiki

Welcome to the CyberOracle Wiki. This space documents how we develop, operate, and secure
the CyberOracle AI gateway and compliance platform.

CyberOracle is a secure AI gateway and compliance automation platform designed to protect LLM workflows by enforcing data security, compliance checks, and observability.  [oai_citation:6‡GitHub](https://github.com/bisesdulal16/CyberOracle)

---

## Quick Links

- **Onboarding Guide** – [[Onboarding Guide]]
- **Development Workflow** – [[Development Workflow]]
- **Security & Secrets Handling** – [[Security & Secrets Handling]]
- **Architecture & Components** – [[Architecture & Components]]
- **Operations & Monitoring** – [[Operations & Monitoring]]

---

## Project Goals

- Build a FastAPI-based gateway with Docker & TLS termination.
- Enforce DLP (regex now; Presidio/TruffleHog later) across LLM requests.
- Log activity to PostgreSQL and expose metrics/dashboards in Grafana/Prometheus.
- Integrate continuous security scanning and red-team style testing.

For full proposal details, see `/docs` in the main repository.
