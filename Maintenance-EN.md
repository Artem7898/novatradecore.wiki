# Maintenance, dependencies and documentation

[English](Maintenance-EN) · [Русский](Maintenance-RU) · [Home](Home)

This guide describes maintenance of application `2.0.0` at [source revision `5a5662d`](https://github.com/Artem7898/novatradecore/commit/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a), checked on 2026-12-09. Follow [Operations](Operations-EN) for deployment and database changes.

## Dependency policy

`pyproject.toml` declares supported ranges; `uv.lock` records resolved versions, sources and hashes. Python 3.12 and 3.13 and Django 5.2 LTS are the current supported lines. Runtime requirements are separate from the default `dev` group and optional `load` group. The audit covers all groups and their transitive dependencies.

Dependabot proposes weekly uv, Docker and GitHub Actions updates. A proposal changes the application only after it is reviewed and merged. Automatic Docker Python updates are limited to the selected patch line; changing Python minor/major requires coordinated manifest, Docker and CI changes. Do not create duplicate PRs for updates already proposed by Dependabot.

For an individual Python update:

```bash
uv lock --upgrade-package PACKAGE_NAME
uv sync --frozen
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen pyright
uv run --frozen pytest --cov --cov-report=term-missing
uv run --frozen python manage.py makemigrations --check --dry-run --settings=config.settings.test
uv export --frozen --all-groups --no-emit-project --format requirements-txt --output-file /tmp/novatrade-audit-requirements.txt
uv run --frozen pip-audit --disable-pip --no-deps --require-hashes -r /tmp/novatrade-audit-requirements.txt
```

Replace `PACKAGE_NAME` with the actual package and inspect the whole lock diff. Change the supported range first if a major update has been approved. Do not edit package hashes manually. The fast default tests do not replace PostgreSQL/Redis integration CI; see [Development](Development-EN).

## Pull request review

1. Check that the change branch targets `master`, inspect release notes and confirm the affected constraints and lock entries.
2. Update the PR branch from current `master`. Resolve lock conflicts with uv while retaining existing security fixes. The reviewed baseline contains `filelock 4.3.3`; do not reintroduce the vulnerable `4.2.6` lock. A version floor alone does not replace a current audit.
3. Obtain fresh results for both Python/PostgreSQL jobs, the full locked dependency audit and the container build. Verify that Redis integration actually ran. An old green result does not test today's advisory database or integration result.
4. Check the affected behavior: formatter/hooks for Ruff, async fixtures for pytest-asyncio, real shared counters/readiness for redis-py, and coverage artifacts for Actions changes.
5. Merge independently reviewable updates one at a time and check `master` CI. Choose application/data compatibility and the deployment window separately; CI does not perform a production release.

Ruff hooks use a separate pinned revision in `.pre-commit-config.yaml`; keep it aligned with the reviewed locked Ruff version. The setup-uv action version, its `with.version` input and the Docker uv image version are separate settings. In this baseline CI installs uv `0.12.23`, while Docker uses uv `0.13.12`.

Major redis-py updates change the Python client, not the Redis server image. Major django-stubs updates need review against Django 5.2 support and the project's strict Pyright checks. Actions updates remain pinned to full commit SHAs; check upstream runtime/runner requirements before using self-hosted runners.

The repository's [dependency review dated 2026-12-08](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/docs/dependency-management.md) is historical evidence. Its PR table is not today's open-PR list; use [GitHub pull requests](https://github.com/Artem7898/novatradecore/pulls) for current state.

## Audit failures

`security.yml` runs on Mondays at 06:17 UTC, which is 09:17 Moscow time, and supports manual dispatch. Open [Scheduled dependency audit](https://github.com/Artem7898/novatradecore/actions/workflows/security.yml), choose **Run workflow**, select the revision and inspect the completed job.

`pip-audit` exit code `1` with vulnerability findings means the audit ran and found a dependency problem. Identify the dependency path, select a compatible fixed release, update the lock and repeat checks. The exported requirements already enumerate transitive dependencies; `--no-deps` disables a second resolution, not their audit. Do not use ignored advisories, `continue-on-error`, `|| true` or excluded groups to hide a failing audit.

A `Startup failure` before any steps execute is a different failure category. Read the full annotation, check GitHub Actions service status and retry; a generic unexpected-error annotation does not identify a package or prove a YAML error. If steps execute on retry, diagnose their actual logs. Preserve the run URL, revision and error details without secrets.

## Changelog and releases

[CHANGELOG.md](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/CHANGELOG.md) records verified repository history. Add completed work under **Unreleased**; record the actual version/date at release and explain API incompatibilities, settings changes and migration requirements. A dated maintenance entry or merged PR does not itself create a package release or Git tag. Do not list an open proposal as a completed feature.

For a release, record the exact application commit/image tag, schema migration state, configuration changes, preflight/backup/restore result, CI results and post-deployment smoke checks. Credentials are not release metadata. The [operations procedure](Operations-EN) defines roles, stopped writers and rollback limitations.

## Maintaining both languages and the Wiki

Three maintenance weaknesses need explicit controls:

| Weakness | Control |
|---|---|
| English and Russian descriptions can diverge | Review the paired pages together; keep fields, limits, examples and error codes identical in meaning |
| Wiki text can outlive the application revision it describes | Record the checked source SHA/date and update Home, page pairs and code links when behavior changes |
| Wiki commits are separate from the application PR and CI | Inspect the Wiki diff and validate links, shell syntax and JSON examples before pushing; normal application CI is not automatically triggered by Wiki-only edits |

The code defines behavior. Keep repository `docs/`, both READMEs and the Wiki consistent; the Wiki is a navigable bilingual publication, not a substitute for reviewing the implementation. Do not claim automatic synchronization: it is not configured in the application workflows.

To edit a local Wiki checkout:

```bash
git clone https://github.com/Artem7898/novatradecore.wiki.git
cd novatradecore.wiki
git pull --ff-only
git status --short
# Edit the affected English/Russian page pair and review the changes.
git diff --check
git diff
```

Commit only the reviewed page files, then push the existing tracked Wiki branch. Pull again if the remote changed; do not force-push over another editor. Wiki internal links use page slugs such as `API-EN`, not repository paths such as `docs/api.md`. Update `_Sidebar.md` and Home when adding a topic. Keep old inbound links working or provide a redirect page when renaming a page.

Before publishing, check that every topic has EN/RU partners, navigation and anchors resolve, fenced examples parse, financial examples match current schemas/calculations, commands match settings/Compose, and no real secrets appear. Use a designated test environment for integration examples. Never include `.env` contents in a Wiki commit.

Sources: [dependency manifest](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/pyproject.toml), [Dependabot policy](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/.github/dependabot.yml), [CI](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/.github/workflows/ci.yml), [security workflow](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/.github/workflows/security.yml).
