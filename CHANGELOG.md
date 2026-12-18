# Changelog

All notable changes are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/),
and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- The Docker test backend now removes the container on timeout and disables Python bytecode
  writes so root-owned cache directories do not prevent cleanup of the project copy.

## [1.0.0] - 2026-11-04

First stable release, and the first on PyPI. **Renamed from `slopguard` to `slopaudit`**, because PyPI
refused the old name as too similar to existing projects ([decision 0003](docs/decisions/0003-renamed-to-slopaudit.md)).
The command is `slopaudit`, the config file `slopaudit.toml`, and suppressions are `# slopaudit: ignore[...]`.

**What 1.0 promises:** the scanner (`scan`, every rule not marked experimental, the
output formats, configuration, baselines and suppressions), `regress`, `bench`, the Python API, the GitHub
Action and the pre-commit hook. Breaking changes to these wait for 2.0.

**Experimental, outside that promise:** `scan --spec --llm`, `gen-tests`, `fix` and the Docker sandbox
backend. They are tested against local stand-ins, not live services, and may change in a minor release.
Rules marked `experimental` in `slopaudit rules` may also change. See
[decision 0002](docs/decisions/0002-what-1-0-promises.md).

### Fixed since 1.0.0rc2

- HAL-04 now reads uv and PDM dev dependencies, Hatch environments, `setup.cfg` and `Pipfile`, so packages
  declared there are no longer reported as undeclared.
- A `pyproject.toml` or `setup.cfg` that only holds tool settings (such as `[tool.ruff]` or `[flake8]`) no
  longer counts as a manifest that declares nothing, which made HAL-04 flag every third-party import.

## [1.0.0rc2] - TestPyPI only, as `slopguard`

Fixes from running slopaudit on a real project (an agent with fixture packages and a Postgres store).

### Fixed

- HAL-01 and HAL-04 no longer report a package's own modules as unknown when they are imported by absolute
  name from inside a fixture or test folder. Every folder or module in the project now counts as local.
- HAL-04 reads `requirements*.txt` and `pyproject.toml` from the file's folder and every folder above it, so
  subprojects and fixtures can declare their own dependencies.
- HAL-03 no longer calls `psycopg` (psycopg 3) a typo of `psycopg2`; other legitimate neighbours of popular
  names were added too.
- SEC-01 reports credentials named like test data (`FAKE_KEY`, `TEST_API_KEY`) as low severity, so they no
  longer fail builds. Normal names stay critical, and "latest" is not mistaken for "test".

## [1.0.0rc1] - TestPyPI only, as `slopguard`

First release candidate. Not yet published to PyPI.

### Added

- `slopaudit scan` with terminal, JSON, Markdown and SARIF 2.1.0 output; `--diff`, `--staged`,
  baselines, inline suppressions, and `slopaudit.toml` or `[tool.slopaudit]` configuration.
- Rules: SEC-01; LLM-01 to LLM-06, LLM-08, LLM-09, LLM-12; HAL-01 to HAL-04; INC-01, INC-02,
  INC-04, INC-05, INC-06, INC-08. See [docs/rules.md](docs/rules.md).
- A taint tracker for model output, untrusted input and agent-tool arguments (within one function).
- `scan --spec` requirement checking (SPC-02), with an offline heuristic and optional model judging.
- Opt-in style drift rules DRF-01 to DRF-03.
- `slopaudit regress` for deleted, skipped or weakened tests and tests that stopped passing (REG-01, REG-02).
- `slopaudit gen-tests` with a sandbox (Docker, Linux namespaces, or explicit local).
- `slopaudit fix`, a verify-and-repair loop that is a dry run unless `--apply` is given.
- LLM clients for Anthropic, OpenAI and Ollama over plain HTTPS.
- `slopaudit bench`, a labelled corpus, `benchmarks/compare.py` and `benchmarks/realworld.py`.
- A composite GitHub Action that uploads SARIF, a pre-commit hook, CI and release workflows.

### Changed after the real-world check

Scanning 1.5 million lines of well-reviewed packages found many false positives, and the rules
were tightened ([details](docs/real-world-check.md)):

- SEC-01 no longer flags environment-variable names, endpoints, dotted keys, values that repeat
  the variable name, key headers without key material, or documented example keys.
- SEC-01 now also finds variables named exactly `token`, `secret` or `password` (they were missed).
- INC-01 only flags imperative placeholders such as "add your code here".
- INC-02 reports hollow methods and typed `...` stubs as low severity, and skips functions whose
  docstring explains the intent (hook, override, no-op).
- INC-04 flags only broad or bare `except ... : pass` with no explanatory comment.
- HAL-01 knows more import-name aliases and recent stdlib modules, and reports optional, lazy and
  `TYPE_CHECKING` imports as medium.

### Added since the first draft of this release

- `slopaudit.scan()` and `slopaudit.scan_source()`, a supported Python API with a `py.typed` marker.
- `[packages] private` to tell the HAL rules about imports from a private index.
- Generated reference pages (`slopaudit.docgen`) kept in sync by tests, a full documentation set, and
  contributor files: code of conduct, support guide, issue and pull-request templates, Dependabot,
  `Makefile`, `.editorconfig` and a pre-commit config.
- A release workflow that dry-runs to TestPyPI and publishes to PyPI by trusted publishing.

### Release pipeline

- The PyPI description no longer has broken relative links: the build rewrites them to absolute GitHub
  URLs, and `scripts/check_dist.py` fails the build if any remain.
- The publishing action is pinned to a commit, and repeated TestPyPI dry runs no longer fail on an
  existing version.

### Safety

- `slopaudit fix` never sends a file containing a hardcoded credential to a model.
- The terminal output warns when no supported files were found, so an unsupported language is not mistaken for a clean scan.

### Fixed

- The docs now say `python3` where macOS has no `python`, and `make` defaults to `python3`.

### Removed

- The `[llm] max_tokens` setting, which was accepted but never used.

### Known limitations

- The taint tracker does not follow values across functions or through instance attributes.
- The LLM clients and the Docker sandbox backend have not been run against live services.
- The spec checker without a model can show that code exists, not that it behaves correctly.
- Python only; see [docs/decisions/0001-javascript-typescript.md](docs/decisions/0001-javascript-typescript.md).
- The benchmark corpus is small and written by the maintainers.
