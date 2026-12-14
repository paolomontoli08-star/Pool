---
name: free-code-gateway
description: Use when installing, configuring, troubleshooting, or contributing to Free Claude Code (FCC), the local gateway that routes coding agents to supported AI providers and APIs.
---

# Free Claude Code

## When to use

Use this skill when a task involves the `Alishahryar1/free-claude-code` project, its `fcc-*` commands, provider configuration, coding-agent integrations, or its development and tests. FCC is an independent open-source gateway, not an Anthropic product.

## Understand the project first

- For repository work, inspect its current `README.md`, `CONTRIBUTING.md`, `pyproject.toml`, and the relevant code/tests. Documentation and supported providers can change; do not rely on remembered counts or model names.
- Application code lives under `src/free_claude_code/`; tests are primarily under `tests/`, with end-to-end and smoke coverage under `e2e/` and `smoke/`.
- Preserve the public Claude Code and Codex workflows. Keep provider-specific behavior in the owning provider and shared Anthropic protocol behavior under `src/free_claude_code/core/anthropic/`.
- For bug fixes and behavior changes, add focused tests, including relevant edge cases. Keep changes scoped and update user-facing documentation alongside production changes when needed.

## Development workflow

Use `uv` and the Python version configured by the project. Do not run project commands with a global Python interpreter.

```bash
uv run fcc-server
uv run pytest -v --tb=short
uv run ruff check
uv run ruff format --check
uv run pyrefly check
./scripts/ci.sh
```

Follow `CONTRIBUTING.md` for the current full CI workflow and platform-specific commands. The project targets Python 3.14; follow its current typing rules and fix type/import boundary issues rather than adding ignore comments.

## Installation and configuration

- Prefer the project's current README and official installer instructions for the user's operating system. Do not execute a remote install script or change the user's machine without explicit approval.
- FCC starts a local server and Admin UI. Provider credentials and model selection are configured there; custom providers need an API base URL and API format.
- Model identifiers are provider-prefixed, in the form `<provider-id>/<model-id>`. Confirm exact IDs from the current provider catalog or configuration instead of guessing.
- FCC exposes Anthropic Messages, OpenAI Chat Completions, OpenAI Responses, and Gemini API formats. Check the current README for routes, base URLs, integrations, and authentication behavior.
- Treat provider API keys and proxy tokens as secrets. Never put them in source, logs, tests, or example output; use environment variables or the application's credential configuration.
- Provider availability, free-tier limits, OAuth support, and model catalogs can change. Do not promise specific availability or savings; verify against current project docs and provider terms.

## Troubleshooting

1. Identify the affected harness, provider, selected model ID, and API route.
2. Ask for the complete error and reproducible steps; redact API keys, bearer tokens, and other secrets.
3. Check FCC diagnostics and relevant logs/configuration without exposing credentials.
4. Trace the request through the relevant provider, harness, or API handler and add a focused regression test for code fixes.
5. Report what was verified and distinguish confirmed causes from hypotheses.

## Release and contribution rules

- Do not edit version numbers manually; release versioning is handled after merge.
- If changing `assets/`, `scripts/`, `src/`, `pyproject.toml`, or `uv.lock`, follow the required `patch:`, `minor:`, or `major:` pull request title prefix in `CONTRIBUTING.md`.
- Follow repository contribution guidance before preparing a pull request.

## Source

- Repository: https://github.com/Alishahryar1/free-claude-code
- README: https://github.com/Alishahryar1/free-claude-code/blob/main/README.md
- Contributing: https://github.com/Alishahryar1/free-claude-code/blob/main/CONTRIBUTING.md
