---

## 2. Security & Secrets Handling
**Page title:** `Security & Secrets Handling`

```markdown
# Security & Secrets Handling

CyberOracle is a security-focused project. Our goal is to prevent accidental exposure of secrets and credentials within the repository.

---

## 1. What Counts as a Secret?

| Category | Examples |
|-----------|-----------|
| API Keys | OpenAI, AWS, Google Cloud, Stripe |
| Database Credentials | Postgres URIs, passwords |
| Private Keys | SSH or JWT signing keys |
| Tokens | OAuth or GitHub PATs |
| Environment Variables | `.env` files with sensitive data |

Never commit these values directly.

---

## 2. Environment Files

 **Do:**
- Store real credentials in a local `.env` file
- Keep `.env.example` up to date with placeholder values

 **Don’t:**
- Commit `.env`, `.env.local`, or `.env.production`
- Push API keys or secrets to GitHub under any branch

---

## 3. Secret Scanning with Gitleaks

We use **Gitleaks** via the **Pre-Commit hook** to block accidental secret commits.

### Setup

If not already installed:
```bash
pip install pre-commit
pre-commit install