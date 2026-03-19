# CI Conventions

## Philosophy

- **Reusable workflows over copy-paste** — CI logic lives in `Despotic-Labs/.github`, not in each repo.
- **Minimal caller config** — sensible defaults mean most repos only specify what's different.
- **Predictable naming** — consistent step and job names simplify branch protection rules and debugging.

## Using Reusable Workflows

### Node.js CI

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    uses: Despotic-Labs/.github/.github/workflows/node-ci.yml@main
    with:
      run_build: true
```

### Docker Build

```yaml
# .github/workflows/docker.yml
name: Docker

on:
  push:
    branches: [main]

jobs:
  build:
    uses: Despotic-Labs/.github/.github/workflows/docker-build.yml@main
    with:
      image_name: ghcr.io/despotic-labs/my-app
      push: true
    secrets:
      registry_username: ${{ github.actor }}
      registry_password: ${{ secrets.GITHUB_TOKEN }}
```

### PR Title Validation

```yaml
# .github/workflows/pr-checks.yml
name: PR Checks

on:
  pull_request:
    types: [opened, edited, synchronize]

jobs:
  pr-checks:
    uses: Despotic-Labs/.github/.github/workflows/pr-checks.yml@main
```

## Naming Conventions

- **Workflow files**: kebab-case (e.g. `node-ci.yml`, `docker-build.yml`)
- **Job names**: short, descriptive (e.g. `ci`, `build`, `validate-title`)
- **Step names**: verb-prefixed kebab-case (e.g. `checkout-code`, `run-lint`, `setup-buildx`)

## Branch Strategy

- `main` is the default and protected branch.
- All changes go through pull requests.
- CI runs on push to `main` and on pull requests targeting `main`.

## Branch Protection Checks

When configuring required status checks, use these job names:

| Workflow | Check Name |
|----------|------------|
| `node-ci.yml` | `CI` |
| `docker-build.yml` | `Build` |
| `pr-checks.yml` | `Validate PR Title` |
