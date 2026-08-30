---
name: data-contract
description: Create, validate, test, and manage data contracts using the Open Data Contract Standard (ODCS) and the datacontract CLI. Use whenever the user works with data contracts, contract YAML files, data quality rules, schema definitions for data products, SLAs for datasets, or mentions ODCS, the datacontract CLI, linting/testing contracts, or the contract catalog — even if they don't say "data contract" explicitly (e.g. "add a field to the cheese inventory", "check this contract is valid").
---

# Data Contract Management

## Overview

Data contracts in this repository follow the [Open Data Contract Standard (ODCS)](https://bitol-io.github.io/open-data-contract-standard/latest/) — the Linux Foundation (Bitol) standard: `apiVersion: v3.1.0`, `kind: DataContract`. They are managed with the [datacontract CLI](https://cli.datacontract.com), which authors ODCS natively (`datacontract init` generates an ODCS document). The older Data Contract Specification (`dataContractSpecification: x.y.z`) is a legacy format the CLI can still read and convert (`datacontract export dcs` / `datacontract import dcs`); author new contracts in ODCS.

Before writing or editing a contract's structure, read `references/specification.md`. Before writing quality rules, read `references/quality-checks.md`.

## Repository Conventions

- Contracts live at the repository root, named `<subject>-contract.yaml` (e.g. `cheese-inventory-contract.yaml`).
- Every push to `main` publishes an HTML catalog of all `*.yaml` contracts to GitHub Pages, so a contract merged to `main` is immediately public to its consumers — lint before committing.
- When adding a contract, also add it to the "Data Contracts" section of `README.md` (file link, description, schema/properties summary, quality checks) so the catalog and README stay in sync.
- Use an existing contract in this repo as the starting template — it is already aligned with the ODCS version and conventions used here.

## CLI Commands

Install/upgrade with `pip install --upgrade datacontract-cli`. In CLI v1.x, `export` and `import` take the format as a **subcommand** (`datacontract export sql <file>`), not the old `--format` flag, and the old `breaking` command is gone — `changelog` reports breaking and non-breaking changes.

- `datacontract init <file>.yaml` — create a starter ODCS contract (commented template)
- `datacontract lint <file>.yaml` — validate structure against the ODCS schema
- `datacontract test <file>.yaml` — run schema and quality checks against real data on the configured servers (credentials via environment variables or `datacontract-config.yaml`)
- `datacontract ci <file>.yaml` — like `test`, but emits GitHub Actions annotations and a step summary; use in pipelines
- `datacontract changelog <old>.yaml <new>.yaml` — changes between two versions, flagging breaking ones
- `datacontract export <format> <file>.yaml` — generate artifacts; formats include `sql` (`--dialect snowflake|postgres|...`), `dbt-models`, `dbt-sources`, `dbt-staging-sql`, `jsonschema`, `avro`, `protobuf`, `sodacl`, `great-expectations`, `pydantic-model`, `sqlalchemy`, `html`, `markdown`, `mermaid`, `excel`, `dcs`
- `datacontract import <format> <file>` — create a contract from an existing source (`sql`, `avro`, `dbt`, `jsonschema`, `excel`, `dcs`, ...)
- `datacontract catalog --files "*.yaml" --output docs/` — generate the HTML catalog (what the CI workflow runs)

## Workflows

### Creating a New Contract

1. **Gather requirements** — ask the user rather than guessing:
   - Platform and location (Snowflake account/database/schema, BigQuery dataset, etc.)
   - Schema objects and properties (names, logical/physical types, descriptions, which are required/unique/primary keys)
   - Quality expectations (freshness, completeness, uniqueness, validity)
   - Description, team, and service levels (usage, limitations, retention, availability, refresh schedule)
2. **Draft the contract** — copy an existing contract from this repo and adapt it, or start from `datacontract init`. Follow the structure in `references/specification.md`.
3. **Lint** — `datacontract lint <file>.yaml`. Always lint after creation and after every edit; the catalog publishes from `main`, so broken contracts become visibly broken pages.
4. **Iterate on errors** — see "Handling Lint Errors" below.
5. **Update `README.md`** with the new contract's entry.

### Handling Lint Errors

Fix structural errors before semantic ones — a missing required section can cascade into misleading downstream errors. Fix one category at a time and re-lint after each fix so you can tell which change helped. Watch types closely: some ODCS fields differ from older conventions (e.g. `exclusiveMinimum` is a number, not a boolean). Explain each fix to the user. If errors persist after ~3 rounds, stop and ask the user for guidance instead of thrashing.

### Evolving an Existing Contract

Changing a published contract can break consumers. Before bumping a contract's `version`:

1. Run `datacontract changelog <old>.yaml <new>.yaml` against the previous version (from git history if needed: `git show main:<file> > /tmp/old.yaml`).
2. If there are breaking changes (removed/renamed properties, narrowed types, tightened constraints), flag them to the user and bump the **major** version; additive changes bump the minor version.
3. Honor the contract's notice period custom property (e.g. `noticePeriod: P30D`) — breaking changes need advance notice to consumers.
4. Manage lifecycle with `status`: `draft` → `active` → `deprecated` → `retired`.

### Testing Against Real Data

`datacontract test <file>.yaml` checks the actual data platform against the schema (types, required, unique, primary keys, `logicalTypeOptions` ranges), the `quality` rules, and freshness/retention `slaProperties`. It requires connectivity and credentials, so expect it to fail in environments without platform access — that is an environment limitation, not a contract error. When tests fail on real data, help the user decide whether the *contract* is too strict or the *data* is genuinely bad; both are valid outcomes. Use `datacontract ci` for the same checks inside GitHub Actions.

### Exporting Artifacts

Use `datacontract export <format>` to generate downstream artifacts instead of hand-writing them, so they stay consistent with the contract: `sql --dialect <dialect>` for DDL, `dbt-models`/`dbt-sources` for dbt projects, `great-expectations`/`sodacl` for validation suites, `dcs` only when a consumer still needs the legacy Data Contract Specification format.

## Working Style

- Show which command you're running and why; summarize verbose CLI output down to the actionable issues.
- Suggest quality rules proactively based on property types (see `references/quality-checks.md`) — e.g. a primary key implies a `duplicateValues` check, a timestamp implies a freshness SLA.
- When unsure about a spec detail, check `references/specification.md` first, then the official docs at https://bitol-io.github.io/open-data-contract-standard/latest/ and https://cli.datacontract.com rather than guessing.
