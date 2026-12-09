# Contributing to str8

Thank you for your interest in contributing to **str8** (`str8sec`).

## Before You Start

- **Security vulnerabilities**: Do **not** open public issues or PRs for security bugs. Follow our [`SECURITY.md`](SECURITY.md) policy instead.
- **Code of Conduct**: All participants are expected to follow [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## Development Workflow

1. Fork the target repository (`str8sec/str8` or `str8sec/str8-flow`) and create a descriptive feature branch from `main`.
2. Keep changes scoped, minimal, and well-tested.
3. Never commit secrets, tokens, `.env` files, or personal host artifacts.
4. Run the relevant verification suites before opening a pull request:

```bash
# Dashboard (tests, ESLint, TypeScript, Next.js build)
npm --prefix dashboard run check

# Python control plane & deploy scripts
python3 -m unittest discover -s scripts -p 'test_*.py'
python3 -m unittest discover -s deploy -p 'test_*.py'

# Rust core crates
cargo test --manifest-path agent-rs/Cargo.toml
cargo test --manifest-path soar-indexer-rs/Cargo.toml
```

## Commit Style

We use conventional commit messages:

- `feat: ...` for new capabilities
- `fix: ...` for bug fixes
- `docs: ...` for documentation updates
- `refactor: ...` / `test: ...` / `chore: ...`

## Pull Requests

- Describe the motivation, behavioral change, and verification output in your PR description.
- Ensure all CI checks (including Gitleaks secret scanning) pass before requesting review.
