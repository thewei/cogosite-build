# .github/workflows/

`build.yml`: Thin external build runner workflow. Checks out `secrets.SOURCE_REPO`, sets up pinned Node/pnpm, restores neutral `.turbo` cache, configures SSH transport from secrets, and invokes `scripts/ci/external-release.sh`.
