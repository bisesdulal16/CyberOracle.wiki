# Development Workflow

This page defines how the CyberOracle team collaborates using GitHub and local development tools.

---

## 1. Branching Model

We follow a simple branching strategy:

| Branch | Purpose |
|---------|----------|
| `main` | Stable, production-ready branch |
| `dev` | Integration branch for testing new features before merging into `main` |
| `feature/<name>` | Short lived branch for individual development work |

### Example
```bash
git checkout -b feature/add-dlp-module
# work on files...
git commit -m "feat(dlp): add new data loss prevention module"
git push origin feature/add-dlp-module
