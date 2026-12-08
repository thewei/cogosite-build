# Build Runner

Thin GitHub Actions-only runner repository. It checks out the private source repository configured via secrets, aligns Node/pnpm with source pins, restores neutral build cache, and delegates execution to the source repository's `scripts/ci/external-release.sh`.

## Invariants

1. Keep this public repository strictly project-agnostic: never hardcode private repo names, app paths, domains, server paths, usernames, or internal architecture details.
2. Toolchain versions are owned by the checked-out source repository (`.node-version` and `package.json#packageManager`).
3. Detailed build/deploy logs stay off public stdout; only sanitized stage progress may print to Actions logs.
