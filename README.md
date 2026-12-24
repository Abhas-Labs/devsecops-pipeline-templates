# 🛡️ DevSecOps Pipeline Templates

Enterprise-ready **Shift-Left DevSecOps** pipeline templates for **GitHub Actions** and **Azure DevOps**, enforcing automated secret detection, IaC compliance, container vulnerability scanning, cost estimation, and peer-approved production gates.

---

## 🔄 Pipeline Architecture

```
[ Trunk-Based PR (feature/* -> main) ]
                 |
                 v
   1. Validate & Lint (fmt, validate, tflint)
                 |
                 v
   2. Security & Secrets (GitLeaks, Checkov, Trivy)
                 |
                 v
   3. FinOps Gate (Infracost PR Diff)
                 |
                 v
   4. Approval Gate (CODEOWNERS / Manual Prod Sign-Off)
                 |
                 v
   5. Deploy & Verify (Apply + Automated Rollback Plan)
```

---

## 📁 Repository Contents

- `.github/workflows/devsecops-ci.yml` — Reusable GitHub Actions workflow running `GitLeaks`, `Trivy`, and `Checkov`.
- `azure-pipelines/devsecops-template.yml` — Multi-stage Azure DevOps YAML pipeline with environment approval gates.
- `.gitleaks.toml` — Custom secret-scanning configuration.
- `CODEOWNERS` — Enforced peer-review ownership for critical infrastructure and pipeline paths.
