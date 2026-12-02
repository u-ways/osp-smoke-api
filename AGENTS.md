# AGENTS.md

Guidance for people and coding agents working in this repository.

## Purpose

osp-smoke-api is a Python FastAPI service with a health contract, JWT bearer authentication,
OpenTelemetry, Prometheus metrics, wide-event logs and a hardened container image. Everything runs
through `just`; CI only calls recipes.

## Inventory

| Path | What it holds |
|---|---|
| `src/app/` | the service: settings, app factory, health, auth, telemetry, metrics, logs, demo routes |
| `tests/unit/` | in-process tests and repository contract tests (coverage gate 85%) |
| `tests/integration/` | black-box tests against a process or the image |
| `tests/manifests/` | tests on the rendered manifests, run by `just check-manifests` |
| `scripts/` | small maintenance scripts called by recipes; `scripts/platform_integration/` holds the platform recipes |
| `deploy/kubernetes/` | the kustomize base and the opt-in `monitoring` and `canary` components |
| `workload.yaml` | the OpenChoreo workload descriptor (`docs/PLATFORM.md`) |
| `catalog-info.yaml` | the Backstage catalogue entity naming the owning team |
| `docs/` | guides and ADRs (`docs/adr/`) |
| `.github/` | workflows, the toolchain action, rulesets as code, community files |

## Conventions

- `just` is the only command surface. Recipes are `[verb]-[noun]` from the verb list in
  `docs/CONTRIBUTING.md`; add a row to its recipe table for every new recipe.
- Pin every version exactly, once. Dependencies live in `pyproject.toml` and `uv.lock`; images and
  actions are pinned by digest or commit SHA.
- Conventional Commits, signed, small. No AI attribution in commits, pull requests or files.
- British English in prose. Docs open with a table of contents and end with a `___` footer.
- Significant decisions get an ADR in `docs/adr/` and a row in its index.

## Validation order

1. `just check-format`
2. `just check`
3. `just check-manifests`, when `workload.yaml`, `deploy/kubernetes/`, `tests/manifests/` or the tool
   pins in the justfile change
4. `just build-image test-image`

___

[README](README.md) · [Contributing](docs/CONTRIBUTING.md)
