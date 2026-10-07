# Verification Log

Date: 2026-05-18  
Workspace: `c:\Users\Owner\Desktop\mastersaleorPY\saleor`

## Commands Run

### Passed

- `git status --short`
- `rg --files .`
- `Get-ChildItem -Name`
- `git describe --tags --abbrev=0`
- multiple `Get-Content` and `rg -n` inspection commands against repo files

### Failed

- `uv run pytest --version`
- `uv run poe --help`
- `uv run python -c "import django; print(django.get_version())"`

Failure reason: `uv` not installed in this shell.

## Key Files Inspected

- `README.md`
- `CONTRIBUTING.md`
- `pyproject.toml`
- `.github/workflows/tests-and-linters.yml`
- `.github/workflows/e2e.yml`
- `saleor/settings.py`
- `saleor/urls.py`
- `saleor/graphql/views.py`
- `saleor/graphql/api.py`
- `saleor/graphql/core/fields.py`
- `saleor/graphql/core/mutations.py`
- `saleor/graphql/decorators.py`
- `saleor/core/auth_backend.py`
- `saleor/core/middleware.py`
- `saleor/core/tracing.py`
- `saleor/account/models.py`
- `saleor/product/models.py`
- `saleor/product/search.py`
- `saleor/product/tasks.py`
- `saleor/graphql/product/mutations/product/product_create.py`
- `saleor/graphql/checkout/mutations/checkout_create.py`
- `saleor/checkout/utils.py`
- `saleor/checkout/actions.py`
- `saleor/graphql/checkout/tests/mutations/test_checkout_create.py`
- `saleor/graphql/app/mutations/app_install.py`
- `saleor/app/tasks.py`
- `saleor/app/actions.py`
- `saleor/webhook/transport/asynchronous/transport.py`
- `saleor/giftcard/migrations/tasks/saleor3_22.py`
- `saleor/giftcard/migrations/0023_mark_gift_cards_search_vector_as_dirty.py`
- `conftest.py`

## Uncertainties

- Runtime setup commands were inferred from repo config, not executed end-to-end here.
- No Postgres/Redis-backed integration tests were run in this pass.
- Some subsystem conclusions are representative rather than exhaustive due to repo size.

## Status 2026-10-06 (static re-verification)

- The checkout now lives at `C:\Users\Owner\Desktop\claiufe\mastersaleorpy\saleor`, inside a workspace backup repo whose only commit is "Back up Desktop workspace snapshot". There are no tags, so `git describe --tags --abbrev=0` no longer succeeds here.
- Every `path#Lx-Ly` anchor in this curriculum was re-checked against the snapshot. Code anchors in `saleor/` still landed on the described code. Every `CONTRIBUTING.md` and `pyproject.toml` anchor had drifted (e.g. `poe` tasks now sit at `pyproject.toml` L157-L196 after the `[tool.uv.exclude-newer-package]` block was added) and has been corrected.
- All links in the module subfolders used `../../` and resolved to `docs/`, not the repo root. They now use `../../../`.
- Confirmed findings: the gift card migration task diverges from the `AGENTS.md` data-migration rules; unknown webhook event types are skipped silently, not rejected.
- Pytest defaults (`-n auto`, `--ds=saleor.tests.settings`, `--disable-socket`) live in `setup.cfg` `[tool:pytest]`, not in `pyproject.toml`.
- Still not executed: no installs, test runs, or servers in this pass.
