# AGENTS.md

## Cursor Cloud specific instructions

This repository (`hmx6800/test`) is a **placeholder**: it contains only `README.md` and no application source, dependency manifests, or service definitions.

### Services

There are **no** dev servers, databases, or background services to start. When application code is added, document required services here (ports, env vars, startup commands).

### Lint / test / build / run

No project tooling is configured yet. Standard commands do not apply until manifests exist (for example `package.json`, `Makefile`, `docker-compose.yml`, `pyproject.toml`).

| Task | Status |
|------|--------|
| Install deps | N/A — no lockfiles |
| Lint | N/A |
| Test | N/A |
| Build | N/A |
| Dev server | N/A |

### VM tooling (available for future work)

The Cloud Agent VM includes Node.js (v22 via nvm), pnpm, Python 3.12, Go, and Rust. Use the package manager that matches the lockfile once the repo has one.

### Update script

The VM startup update script is a no-op (`true`) because this repo has no dependencies to refresh after `git pull`.

### Git workflow

- Default branch: `main`
- Remote: `origin` → `https://github.com/hmx6800/test`

After adding real application code, replace this section with concrete lint/test/build/run instructions and any non-obvious startup caveats.
