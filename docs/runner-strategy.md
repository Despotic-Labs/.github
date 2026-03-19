# Runner Strategy

## Current Setup

All workflows use **GitHub-hosted runners** (`ubuntu-latest`). This is the simplest starting point with zero infrastructure to manage.

## Future: Self-Hosted Kubernetes Runners

The plan is to migrate to self-hosted runners via [Actions Runner Controller (ARC)](https://github.com/actions/actions-runner-controller) on Kubernetes.

### Runner Labels

| Label | Purpose |
|-------|---------|
| `default-ci` | General CI jobs (lint, test, typecheck, build) |
| `docker-build` | Docker image builds (needs Docker-in-Docker or Kaniko) |
| `infra` | Infrastructure/IaC operations (Terraform, Pulumi) |
| `experimental` | Unstable or testing workloads |

### Migration Path

All reusable workflows accept a `runs_on` input as a JSON string array, parsed with `fromJSON()`. This enables migration with zero changes to calling workflows:

**Before** (GitHub-hosted):
```yaml
jobs:
  ci:
    uses: Despotic-Labs/.github/.github/workflows/node-ci.yml@main
```

**After** (self-hosted):
```yaml
jobs:
  ci:
    uses: Despotic-Labs/.github/.github/workflows/node-ci.yml@main
    with:
      runs_on: '["self-hosted", "default-ci"]'
```

The default remains `["ubuntu-latest"]` so existing callers are unaffected.

### Why JSON String?

GitHub reusable workflow inputs don't support array types. The `fromJSON()` pattern is the standard workaround, and it keeps the runner configuration flexible without requiring workflow changes.
