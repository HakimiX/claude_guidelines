# Dependency Guidelines

This document defines rules for managing dependencies in Python and TypeScript projects.

## Core Principles

- Do not add new dependencies without explicit user approval
- Prefer standard library solutions over third-party packages
- Every dependency is a maintenance burden and potential security risk

## Python Dependencies

### Adding Dependencies

Before adding a package, verify:
1. The standard library cannot solve the problem
2. The package is actively maintained (commits in last 6 months)
3. The package has no known security vulnerabilities
4. The package does not pull in excessive transitive dependencies

### Approved Packages

These packages are pre-approved for use:

| Package | Purpose |
|---------|---------|
| `aws-lambda-powertools` | Lambda utilities, routing, logging |
| `boto3` | AWS SDK |
| `pydantic` | Data validation and serialization |
| `httpx` | HTTP client (async support) |
| `pytest` | Testing framework |
| `pytest-asyncio` | Async test support |
| `moto` | AWS mocking for tests |
| `ruff` | Linting and formatting |

### Version Pinning

- Pin exact versions in `pyproject.toml`
- Use `uv lock` to generate lockfile
- Never use open-ended version ranges like `>=1.0`

```toml
# Correct
dependencies = [
    "boto3==1.34.50",
    "pydantic==2.6.1",
]

# Incorrect
dependencies = [
    "boto3>=1.0",
    "pydantic",
]
```

### Forbidden Packages

- No pre-release or alpha/beta versions
- No packages with fewer than 1000 monthly downloads
- No packages that require native compilation unless necessary

## TypeScript/JavaScript Dependencies

### Adding Dependencies

- Prefer packages with TypeScript types included
- Check bundle size impact using bundlephobia.com
- Avoid packages that require polyfills

### Approved Packages

| Package | Purpose |
|---------|---------|
| `expo` | React Native framework |
| `react-navigation` | Navigation |
| `zustand` | State management |
| `zod` | Schema validation |
| `axios` | HTTP client |

### Version Pinning

- Use exact versions in `package.json`
- Commit `package-lock.json` or `yarn.lock`

## AI Instructions

When generating code:
- Never introduce a new dependency without asking the user first
- If a task can be done with existing dependencies, use them
- If suggesting a new package, explain why it's necessary and what alternatives exist
- Always check the approved packages list before suggesting alternatives
