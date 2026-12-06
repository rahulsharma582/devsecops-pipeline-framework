# Branch Protection Baseline

Recommended protection for the default branch:

- Require pull requests before merging.
- Require at least one independent review where team size permits.
- Require the Terraform CI status check.
- Require conversation resolution.
- Block force pushes and branch deletion.
- Restrict bypass permissions to a documented emergency process.

## Release permissions

Keep pull-request validation read-only. Grant Azure deployment permissions only to a protected environment and only to the apply job. Prefer OIDC federation with a narrowly scoped Azure role assignment.

These are configuration recommendations; repository rulesets must be enabled in GitHub settings by an administrator.
