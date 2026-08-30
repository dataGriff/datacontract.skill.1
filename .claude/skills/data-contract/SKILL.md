---
name: data-contract
description: Create, validate, test, and manage data contracts using the datacontract CLI and the Data Contract Specification. Use whenever the user works with data contracts, contract YAML files, data quality rules, schema definitions for data products, SLAs for datasets, or mentions the datacontract CLI, ODCS, linting/testing contracts, or the contract catalog — even if they don't say "data contract" explicitly (e.g. "add a field to the cheese inventory", "check this contract is valid").
---

# Data Contract Management

## Overview

Data contracts in this repository follow the [Data Contract Specification](https://datacontract.com) (`dataContractSpecification: 1.2.1`) and are managed with the [datacontract CLI](https://cli.datacontract.com). The CLI can also import/export the Open Data Contract Specification (ODCS) — a related but *different* format — via `--format odcs`. Author contracts in the Data Contract Specification format, matching the existing contracts in this repo.

Before writing or editing a contract's structure, read `references/specification.md`. Before writing quality rules, read `references/quality-checks.md`.

## Repository Conventions

- Contracts live at the repository root, named `<subject>-contract.yaml` (e.g. `cheese-inventory-contract.yaml`).
- Every push to `main` publishes an HTML catalog of all `*.yaml` contracts to GitHub Pages, so a contract merged to `main` is immediately public to its consumers — lint before committing.
- When adding a contract, also add it to the "Data Contracts" section of `README.md` (file link, description, models/fields summary, quality checks) so the catalog and README stay in sync.
- Use an existing contract in this repo as the starting template — it is already aligned with the spec version and conventions used here.

## CLI Commands

- `datacontract init` — create a starter contract from the default template (`--template <url>` accepts a custom template URL/path; it does not take platform names — platform goes in the `servers` section)
- `datacontract lint <contract>.yaml` — validate structure against the specification
- `datacontract test <contract>.yaml` — run the contract's quality checks against real data (needs platform credentials, usually via environment variables)
- `datacontract export <contract>.yaml --format <format>` — generate artifacts; common formats: `sql`, `dbt`, `dbt-sources`, `dbt-staging-sql`, `odcs`, `jsonschema`, `avro`, `protobuf`, `great-expectations`, `terraform`, `sqlalchemy`, `html`, `mermaid`
- `datacontract breaking <old>.yaml <new>.yaml` — detect breaking changes between two versions
- `datacontract changelog <old>.yaml <new>.yaml` — full changelog between two versions
- `datacontract catalog --files "*.yaml" --output docs/` — generate the HTML catalog (what the CI workflow runs)

## Workflows

### Creating a New Contract

1. **Gather requirements** — ask the user rather than guessing:
   - Platform and location (Snowflake account/database/schema, BigQuery dataset, etc.)
   - Model name and fields (names, types, descriptions, which are required/unique/primary)
   - Quality expectations (freshness, completeness, uniqueness, validity)
   - Terms and service levels (usage, retention, availability, refresh schedule)
2. **Draft the contract** — copy an existing contract from this repo and adapt it, or use `datacontract init`. Fill in every section in `references/specification.md`'s structure.
3. **Lint** — `datacontract lint <file>.yaml`. Always lint after creation and after every edit; the catalog publishes from `main`, so broken contracts become visibly broken pages.
4. **Iterate on errors** — see "Handling Lint Errors" below.
5. **Update `README.md`** with the new contract's entry.

### Handling Lint Errors

Fix structural errors before semantic ones — a missing required section can cascade into misleading downstream errors. Fix one category at a time and re-lint after each fix so you can tell which change helped. Explain each fix to the user. If errors persist after ~3 rounds, stop and ask the user for guidance instead of thrashing.

### Evolving an Existing Contract

Changing a published contract can break consumers. Before bumping a contract's version:

1. Run `datacontract breaking <old>.yaml <new>.yaml` against the previous version (from git history if needed: `git show main:<file> > /tmp/old.yaml`).
2. If there are breaking changes (removed/renamed fields, narrowed types, tightened constraints), flag them to the user and bump the **major** version in `info.version`; additive changes bump the minor version.
3. Honor the `terms.noticePeriod` (e.g. `P30D`) — breaking changes need advance notice to consumers.

### Testing Against Real Data

`datacontract test <file>.yaml` executes the quality checks against the actual data platform. It requires connectivity and credentials, so expect it to fail in environments without platform access — that is an environment limitation, not a contract error. When tests fail on real data, help the user decide whether the *contract* is too strict or the *data* is genuinely bad; both are valid outcomes of a quality check.

### Exporting Artifacts

Use `datacontract export` to generate downstream artifacts instead of hand-writing them, so they stay consistent with the contract: `sql` for DDL, `dbt`/`dbt-sources` for dbt projects, `great-expectations` for validation suites, `odcs` to hand the contract to ODCS-based tooling.

## Working Style

- Show which command you're running and why; summarize verbose CLI output down to the actionable issues.
- Suggest quality rules proactively based on field types (see `references/quality-checks.md`) — e.g. a primary key implies a `duplicate_count` check, a timestamp implies a freshness check.
- When unsure about a spec detail, check `references/specification.md` first, then the official docs at https://datacontract.com and https://cli.datacontract.com rather than guessing.
