# DevSecOps Pipeline Framework

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?logo=githubactions) ![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform) ![Security](https://img.shields.io/badge/DevSecOps-security_gates-2E8B57)

Reusable pipeline patterns for Terraform formatting and validation, IaC security scanning, plan artifact retention, environment approvals, controlled apply and drift detection.

## Pipeline architecture

```mermaid
flowchart LR
  PR[Pull request or push] --> FMT[Format and validate]
  FMT --> SCAN[tfsec / Checkov / TFLint]
  SCAN --> PLAN[Terraform plan]
  PLAN --> ART[Publish plan artifact]
  ART --> APPROVAL[Protected environment approval]
  APPROVAL --> APPLY[Terraform apply]
  APPLY --> DRIFT[Scheduled drift detection]
```

## Suggested structure

```text
.
├── .github/workflows/
│   ├── terraform-validation.yml
│   └── drift-detection.yml
├── templates/
│   ├── validate.yml
│   ├── security-scan.yml
│   └── plan-apply.yml
├── scripts/
├── docs/
└── README.md
```

## Security controls

- Use OIDC/workload identity federation where available.
- Keep secrets out of repository variables and source files.
- Pin third-party actions to reviewed full commit SHAs before production use.
- Protect `main`; require pull requests and successful checks.
- Treat plan files as sensitive artifacts because they can reveal infrastructure details and values.
- Separate plan and apply permissions; use protected GitHub Environments for approvals.

## Local checks

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
checkov -d .
```

The workflows in this repository are starter templates. Configure credentials, backend, environment protection and action versions before enabling deployment. No production deployment is asserted.
