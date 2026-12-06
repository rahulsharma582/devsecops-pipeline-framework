<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rounded&height=150&color=0:111827,50:6D28D9,100:00D2FF&text=DEVSECOPS%20PIPELINE%20FRAMEWORK&fontColor=FFFFFF&fontSize=30&animation=twinkling" width="100%" alt="DevSecOps Pipeline Framework"/>

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Checkov](https://img.shields.io/badge/Checkov-00A67D?style=for-the-badge)
![Security](https://img.shields.io/badge/Shift_Left_Security-DC2626?style=for-the-badge)

**A reusable CI foundation for secure Infrastructure as Code delivery.**

</div>

## 🎯 What This Project Demonstrates

A starter GitHub Actions workflow for Terraform formatting, initialization, validation and Checkov scanning. Documentation describes how to add reviewed plan artifacts, protected environment approvals, controlled apply and scheduled drift detection.

> **Current scope:** The committed workflow validates the sample Terraform directory and runs Checkov. Azure authentication, remote backend, plan/apply and drift detection require environment-specific configuration and are not enabled as a live deployment.

## 🔁 Pipeline Flow

```mermaid
flowchart TD
  PR[Pull Request / Push] --> FMT[Terraform Format]
  FMT --> INIT[Terraform Init - backend disabled]
  INIT --> VALIDATE[Terraform Validate]
  VALIDATE --> SCAN[Checkov IaC Scan]
  SCAN --> RESULT[CI Result]
  RESULT -. future protected stage .-> PLAN[Terraform Plan Artifact]
  PLAN -. approval .-> APPROVE[Protected Environment]
  APPROVE -. controlled release .-> APPLY[Terraform Apply]
  APPLY -. scheduled check .-> DRIFT[Drift Detection]
```

## 📂 Repository Structure

```text
.
├── .github/workflows/
│   └── terraform-ci.yml
├── terraform/
│   ├── main.tf
│   └── .gitkeep
├── docs/
│   ├── plan-apply-controls.md
│   └── branch-protection.md
├── .gitignore
├── LICENSE
└── README.md
```

## ⚡ Run Locally

```bash
cd terraform
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
cd ..
python -m pip install --upgrade checkov
checkov -d terraform --framework terraform
```

## 🛡️ Security Controls to Retain

- Use GitHub Actions OIDC with Azure federated credentials rather than long-lived client secrets.
- Grant only the roles required by the deployment stage.
- Protect `main` with pull request reviews and required status checks.
- Put apply behind a GitHub Environment with required reviewers.
- Restrict plan artifact access and retention; plan files can expose sensitive values.
- Pin third-party actions to reviewed full commit SHAs for production use.
- Never store Terraform state or real secrets in the repository.

## 🚦 Stage Readiness

| Stage | Included |
|---|---|
| Format / Init / Validate | ✅ Workflow |
| Checkov | ✅ Workflow |
| tfsec / TFLint | 🧭 Add as separately configured gates |
| Plan artifact | 📘 Documented pattern |
| Protected apply | 📘 Documented pattern |
| Drift detection | 📘 Documented pattern |

## 📌 Maintainer

[rahulsharma582](https://github.com/rahulsharma582) · GitHub Actions · Azure DevOps · Terraform · DevSecOps
