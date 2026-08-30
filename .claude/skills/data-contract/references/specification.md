# Data Contract Specification Structure

This is the structure used by the contracts in this repository (`dataContractSpecification: 1.2.1`). It is the datacontract.com Data Contract Specification — not ODCS, which is a separate format with `apiVersion`/`kind` top-level keys that the CLI only reads/writes via import/export.

## Top-Level Sections

| Section | Required | Purpose |
|---|---|---|
| `dataContractSpecification` | yes | Spec version, e.g. `1.2.1` |
| `id` | yes | Unique contract identifier, e.g. `cheese-inventory-contract` |
| `info` | yes | Title, version, description, owner, contact |
| `servers` | no | Where the data physically lives, per environment |
| `terms` | no | Usage terms, limitations, billing, notice period |
| `models` | no | The schema: tables/views and their fields |
| `definitions` | no | Reusable field definitions |
| `examples` | no | Sample data |
| `quality` | no | Quality checks (e.g. SodaCL) |
| `servicelevels` | no | Availability, retention, freshness, frequency, support |

## Annotated Example

```yaml
dataContractSpecification: 1.2.1
id: cheese-inventory-contract          # unique, kebab-case, matches filename
info:
  title: Cheese Inventory Data Contract
  version: 1.0.0                       # semver; major bump on breaking change
  description: What this data is and what it's for
  owner: Inventory Management Team     # the accountable team
  contact:
    name: Data Team
    email: data-team@company.com

servers:
  production:                          # key = environment name
    type: snowflake                    # snowflake | bigquery | redshift | databricks | postgres | s3 | kafka | local | ...
    account: my-account                # server fields vary by type:
    database: INVENTORY_DB             #   bigquery: project, dataset
    schema: CHEESE                     #   s3: location (s3://bucket/path)
                                       #   postgres: host, port, database, schema

terms:
  usage: What consumers may do with the data
  limitations: What they may not do
  billing: Cost model, if any
  noticePeriod: P30D                   # ISO 8601 duration for breaking-change notice

models:
  cheese_inventory:                    # key = table/view name
    description: What this model contains
    type: table                        # table | view | object
    fields:
      cheese_id:                       # key = field name
        type: varchar
        description: Always describe every field — the catalog renders these
        required: true                 # not-null
        unique: true
        primary: true                  # primary key
      quantity_in_stock:
        type: integer
        required: true
        example: 150                   # concrete example values aid consumers
      rescue_id:                       # foreign keys: reference the other model
        type: varchar
        required: true
        references: rescues.rescue_id  # model.field

quality:                               # see references/quality-checks.md
  type: SodaCL
  specification:
    checks for cheese_inventory:
      - missing_count(cheese_id) = 0

servicelevels:
  availability:
    description: Human-readable commitment
    percentage: 99.9%
  retention:
    description: How long history is kept
    period: P5Y                        # ISO 8601 duration
    unlimited: false
  freshness:
    description: How current the data is
    threshold: 24h
    timestampField: cheese_inventory.last_updated   # model.field
  frequency:
    description: How the data is refreshed
    type: batch                        # batch | streaming | manual
    interval: daily
    cron: 0 2 * * *
  support:
    description: When help is available
    time: 9am to 5pm EST on business days
    responseTime: 4h
```

## Field Types

Logical types accepted by the spec: `string`, `text`, `varchar`, `number`, `decimal`, `numeric`, `int`, `integer`, `long`, `bigint`, `float`, `double`, `boolean`, `timestamp`, `timestamp_tz`, `timestamp_ntz`, `date`, `time`, `array`, `object`, `record`, `struct`, `map`, `bytes`, `null`.

Pick the logical type that matches the platform's semantics (e.g. `varchar` for Snowflake strings, `string` for BigQuery); export formats map them to platform-native types.

## Useful Field Attributes

Beyond `type`/`description`/`required`/`unique`/`primary`/`example`:

- `enum: [a, b, c]` — allowed values (also enforceable via quality checks)
- `minLength` / `maxLength`, `pattern` — string constraints
- `minimum` / `maximum` — numeric range
- `pii: true`, `classification: restricted` — governance metadata
- `references: <model>.<field>` — foreign key relationship
