# ODCS v3.1 Structure

The Open Data Contract Standard (ODCS) is the Linux Foundation (Bitol) standard used by the contracts in this repository: `apiVersion: v3.1.0`, `kind: DataContract`. The datacontract CLI validates against this schema (`datacontract lint`). The legacy Data Contract Specification (`dataContractSpecification: x.y.z`, `models:`/`fields:`) is a different format — convert it with `datacontract import dcs` / `export dcs` rather than mixing the two.

## Top-Level Sections

| Section | Required | Purpose |
|---|---|---|
| `apiVersion` | yes | ODCS version, e.g. `v3.1.0` |
| `kind` | yes | Always `DataContract` |
| `id` | yes | Unique contract identifier, e.g. `cheese-inventory-contract` |
| `name` | no | Human-readable contract name |
| `version` | yes | Version of this contract (semver; major bump on breaking change) |
| `status` | yes | Lifecycle: `draft`, `active`, `deprecated`, `retired` |
| `description` | no | `purpose`, `usage`, `limitations` + customProperties |
| `domain`, `dataProduct`, `tenant` | no | Data-mesh placement metadata |
| `servers` | no | Where the data physically lives (a list, one entry per environment) |
| `schema` | no | The data model: schema objects (tables) and their properties (columns) |
| `team` | no | Owning team and members |
| `roles` | no | IAM roles for access |
| `slaProperties` | no | Service levels: freshness, retention, availability, frequency, support |
| `support` | no | Support channels (list of channel/url) |
| `price` | no | Cost model |
| `tags`, `customProperties` | no | Free-form metadata |

## Annotated Example

```yaml
apiVersion: v3.1.0
kind: DataContract
id: cheese-inventory-contract        # unique, kebab-case, matches filename
name: Cheese Inventory Data Contract
version: 1.0.0                       # contract version; major bump on breaking change
status: active                       # draft | active | deprecated | retired

description:
  purpose: What this data is for
  usage: What consumers may do with it
  limitations: What they may not do
  customProperties:
  - property: noticePeriod
    value: P30D                      # ISO 8601 duration for breaking-change notice

servers:
- server: production                 # environment name
  type: snowflake                    # snowflake | bigquery | redshift | databricks | postgres | s3 | kafka | local | ...
  account: my-account                # server fields vary by type:
  database: INVENTORY_DB             #   bigquery: project, dataset
  schema: CHEESE                     #   s3: location (s3://bucket/path)
                                     #   postgres: host, port, database, schema

schema:
- name: cheese_inventory             # a schema object = table/view
  physicalType: table
  description: What this object contains
  properties:
  - name: cheese_id                  # a property = column
    logicalType: string              # string | date | timestamp | time | number | integer | object | array | boolean
    physicalType: varchar            # the platform-native type
    description: Always describe every property — the catalog renders these
    required: true                   # not-null
    unique: true
    primaryKey: true
    primaryKeyPosition: 1            # 1-based; set on every primary key column
    quality:                         # property-level checks — see quality-checks.md
    - metric: nullValues
      mustBe: 0
      dimension: completeness
  - name: quantity_in_stock
    logicalType: integer
    physicalType: integer
    required: true
    examples:                        # a list (the legacy spec's singular `example` is not valid here)
    - 150
    logicalTypeOptions:              # range/format constraints; enforced by datacontract test
      minimum: 0                     # exclusiveMinimum/exclusiveMaximum are NUMBERS, not booleans
  - name: rescue_id                  # foreign keys: relationships on the property
    logicalType: string
    physicalType: varchar
    required: true
    relationships:
    - type: foreignKey
      to: rescues.rescue_id          # schemaObject.property

team:
  name: Inventory Management Team
  customProperties:
  - property: contactEmail
    value: data-team@company.com

slaProperties:                       # flat list of property/value pairs
- property: generalAvailability
  value: The data is available 99.9% of the time during business hours
- property: retention
  value: P5Y
- property: freshness                # enforced by datacontract test
  value: 24
  unit: h
  element: cheese_inventory.last_updated   # schemaObject.property holding the timestamp
- property: frequency
  value: daily
- property: support
  value: 9am to 5pm EST on business days
```

## Useful Property Attributes

Beyond `logicalType`/`physicalType`/`description`/`required`/`unique`/`primaryKey`/`examples`:

- `logicalTypeOptions` — constraints by logical type: `minimum`/`maximum`/`exclusiveMinimum`/`exclusiveMaximum`/`multipleOf` (numbers), `minLength`/`maxLength`/`pattern`/`format` (strings). `datacontract test` enforces `minimum`/`maximum`.
- `classification: restricted` — data sensitivity level (governance)
- `criticalDataElement: true` — flags CDEs for governance
- `partitioned: true`, `partitionKeyPosition` — partitioning metadata
- `relationships: [{type: foreignKey, to: <object>.<property>}]` — foreign keys
- `properties` / `items` — nested structure for `object` and `array` logical types
- `quality` — property-level quality checks (see `quality-checks.md`)
