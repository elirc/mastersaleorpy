# Command Cheatsheet

| Command | Status | Evidence |
| --- | --- | --- |
| `uv sync` | Inferred | [CONTRIBUTING.md](../../../CONTRIBUTING.md#L53-L57) |
| `uv run poe start` | Inferred | [CONTRIBUTING.md](../../../CONTRIBUTING.md#L84-L88), [pyproject.toml](../../../pyproject.toml#L158-L159) |
| `uv run poe worker` | Inferred | [CONTRIBUTING.md](../../../CONTRIBUTING.md#L90-L94), [pyproject.toml](../../../pyproject.toml#L161-L162) |
| `uv run poe scheduler` | Inferred | [CONTRIBUTING.md](../../../CONTRIBUTING.md#L96-L100), [pyproject.toml](../../../pyproject.toml#L164-L165) |
| `uv run poe migrate` | Inferred | [CONTRIBUTING.md](../../../CONTRIBUTING.md#L105-L109), [pyproject.toml](../../../pyproject.toml#L171-L172) |
| `uv run poe populatedb` | Inferred | [CONTRIBUTING.md](../../../CONTRIBUTING.md#L111-L118), [pyproject.toml](../../../pyproject.toml#L188-L193) |
| `uv run pytest --reuse-db ...` | Inferred | [pyproject.toml](../../../pyproject.toml#L195-L196), [CONTRIBUTING.md](../../../CONTRIBUTING.md#L220-L251) |
| `git status --short` | Verified | executed during repo inspection |
| `git describe --tags --abbrev=0` | Verified | executed during repo inspection |
| `rg --files .` | Verified | executed during repo inspection |

## Note

`uv` was not installed in this shell session, so `uv`-based commands were not executed here even though the repo clearly expects them.

Status 2026-10-06: all `CONTRIBUTING.md` and `pyproject.toml` anchors in this table had drifted and were re-pointed to the current lines. Pytest default flags come from `setup.cfg` `[tool:pytest]` `addopts` (`-n auto --ds=saleor.tests.settings --disable-socket ...`); `poe test` adds `--reuse-db`. The `git describe --tags` row no longer works here because the snapshot repo has no tags.
