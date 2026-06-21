# Contributing to VertexChain

Thank you for your interest in contributing! This guide explains how to set up a development environment, follow coding standards, craft commits and pull requests, run tests, and report security issues.

**Project structure (workspaces)**
- Backend: `backend/` — Node.js/TypeScript services
- Frontend: `frontend/` — web app (TypeScript)
- Analytics: `analytics/` — data pipelines / scripts
- Contracts: `contracts/` — on-chain contracts (Rust/other)

## Quick overview
This repo contains multiple workspaces with differing toolchains. Contributors should set up the workspace(s) they intend to work on and follow the standards below.

## Prerequisites
- Git (>=2.20)
- Node.js (LTS, >=16) and a package manager (pnpm, npm or yarn)
- Rust toolchain (rustup + stable) for `contracts/` (if working on contracts)
- Docker (optional for reproducible services)

## Local setup per workspace

Backend (`backend/`)
- Install dependencies:

```bash
cd backend
pnpm install    # or npm install / yarn
```
- Run dev server / tests:

```bash
pnpm run dev
pnpm test
```

Frontend (`frontend/`)

```bash
cd frontend
pnpm install
pnpm run dev
pnpm test
```

Analytics (`analytics/`)
- Follow the README in `analytics/` for language-specific setup (Python/Node/etc). Typical commands:

```bash
cd analytics
# install dependencies depending on language
pnpm install || pip install -r requirements.txt
pnpm test || pytest
```

Contracts (`contracts/`)
- If contracts are written in Rust:

```bash
cd contracts
rustup target add wasm32-unknown-unknown   # if building wasm contracts
cargo build --release
cargo test
```

If the contracts use other toolchains (Hardhat, Foundry), follow the `contracts/README.md`.

## Coding standards

TypeScript
- Use project ESLint and Prettier configs (if present). Run:

```bash
pnpm lint    # or npm run lint
pnpm format  # or npm run format
```
- Follow these rules:
  - Use explicit types where helpful
  - Keep functions small and focused
  - Write unit tests for new logic

Rust
- Run `cargo fmt --all -- --check` and `cargo clippy --all-targets --all-features -- -D warnings` before submitting.

Pre-commit hooks
- The repository uses (or should use) Husky / Git hooks to run formatters and linters. Run these locally or as part of CI.

## Commit message format
We use Conventional Commits. Format:

```
<type>(scope?): subject

body (optional)

footer (optional, e.g. BREAKING CHANGE: ... or Fixes #123)
```

Common `type` values:
- `feat` — a new feature
- `fix` — a bug fix
- `docs` — documentation only changes
- `style` — formatting, missing semi-colons, etc
- `refactor` — code change that neither fixes a bug nor adds a feature
- `perf` — performance improvements
- `test` — adding or updating tests
- `chore` — build tasks, package manager config, etc

Example:

```
feat(backend/auth): add JWT refresh endpoint

Adds support for rotating refresh tokens and updates tests.

Fixes #456
```

## Branch naming
- Use descriptive, short branch names: `feature/123-add-login`, `fix/321-handle-npe`, `chore/update-deps`.

## Pull request template and requirements
- Title should be short and descriptive.
- PR body must include:
  - **Summary:** one-paragraph description
  - **Related issue:** `Fixes #<issue>` or `Closes #<issue>` if applicable
  - **Testing:** steps to reproduce and verify changes
  - **Checklist:** include the following items checked before requesting review:
    - Code builds locally
    - Tests added/updated and passing
    - Linting and formatting applied
    - CI checks pass

Suggested PR description template:

```
## Summary

## Related issue

## How to test

## Checklist
- [ ] Code builds
- [ ] Tests added/updated
- [ ] Lint/format applied
```

If a `.github/PULL_REQUEST_TEMPLATE.md` exists, follow it.

## Testing requirements
- Unit tests required for new features and bug fixes.
- Run the full test suite locally prior to submitting a PR: `pnpm test` (root or workspace), or `cargo test` for Rust.
- CI must pass before merging. Coverage goals: maintain or increase existing coverage; if project enforces minimum coverage, CI will fail when below threshold.

## Code review guidelines
- Reviewer checklist:
  - Does the code compile and run? (build locally)
  - Are tests present and sufficient?
  - Any obvious performance or security concerns?
  - Is code style consistent with repo conventions?
  - Is the PR title and description clear?

Label the PR with appropriate labels (feature, bug, docs, security).

## Reporting security issues
- Do not open public issues for security vulnerabilities. See `SECURITY.md` for the secure disclosure process: [SECURITY.md](SECURITY.md).
- If `SECURITY.md` is missing or incomplete, email the maintainers at the address specified there or create a private security report according to the repo's policy.

## Linking to issues and discussions
- When opening an issue, use a descriptive title and include reproduction steps and expected behavior.
- Use this format for issue titles: `[area] short description` e.g. `[backend] auth token refresh fails`
- Tag issues with `discussion` when you want community input rather than a bug report.

## Contribution flow (summary)
1. Fork the repo
2. Create a branch: `feature/123-short-desc`
3. Make changes, run linters and tests locally
4. Commit using Conventional Commits
5. Push branch to your fork and open a PR against `main`
6. Request reviewers and respond to feedback

## How to push your branch to your fork (example)

Replace `your-fork-url` with your fork remote URL (SSH or HTTPS). Example commands:

```bash
# create branch
git checkout -b feature/add-contributing

# add the file
git add CONTRIBUTING.md
git commit -m "docs: add contributing guide"

# add your fork remote (only needed once)
git remote add fork https://github.com/yourusername/VertexChain.git

# push branch to your fork
git push -u fork feature/add-contributing
```

Then open a PR on GitHub from `yourusername:feature/add-contributing` -> `upstream:main`.

## Links & references
- Issue template: use the repository's issue template if present
- Security: [SECURITY.md](SECURITY.md)

---
If you'd like, I can:
- create a branch locally and commit this file for you, or
- provide a ready-to-run set of git commands you can execute to push to `https://github.com/coderolisa/VertexChain.git`.

Thank you — your contributions help make VertexChain better!
