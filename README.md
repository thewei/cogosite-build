# Build Runner

Thin GitHub Actions build and release runner.

All application source code, build logic, verification rules, and target configuration live in the private source repository. This repository only bootstraps the toolchain, restores build cache, and invokes the source repository's release entrypoint.

## Required secrets

- `SOURCE_REPO`: Private source repository (`owner/repo`)
- `GIT_PULL_TOKEN`: Read token for the source repository
- `DEPLOY_HOST`: Target host
- `DEPLOY_USER`: Target transport user
- `DEPLOY_SSH_KEY`: Transport private key

## Inputs

- `ref`: Commit SHA, tag, or branch in the source repository
- `env`: `prod` or `uat`
- `targets`: Comma-separated targets or `all`
- `deploy`: Whether to deploy after build (`true` / `false`)
