# Plan and Apply Controls

## Pull request

1. Run formatting and validation.
2. Run IaC security scans (Checkov, tfsec and TFLint as appropriate).
3. Create a plan using a remote backend and publish it as a restricted artifact.
4. Require peer review of the plan and security findings.

## Apply

1. Use a protected environment with required reviewers.
2. Use OIDC/workload identity federation and least-privilege role assignments.
3. Apply only the reviewed plan generated for the same commit and workspace.
4. Keep the apply job separate from pull-request validation.
5. Record the deployment result and preserve audit logs.

## Drift detection

Run a scheduled, read-only plan with refresh enabled. Route non-empty diffs to an owner for review; do not auto-apply drift remediation without change approval.

Plan files can contain sensitive values. Restrict artifact access and retention. Never upload state files to a public artifact.
