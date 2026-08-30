# Quality Checks (ODCS v3.1)

ODCS defines quality checks as a `quality` list on a schema object (table-level) or on a property (column-level). Prefer property-level checks — they sit next to the column they guard, which keeps the contract readable and lets tooling attribute failures. `datacontract test` executes them against the platform in `servers`; `datacontract lint` only validates structure, it does not run the checks.

Each check has a `type` (default `library`) plus threshold operators:

```yaml
quality:
- metric: nullValues        # a library metric
  mustBe: 0                 # threshold operators: mustBe, mustNotBe, mustBeGreaterThan,
  dimension: completeness   #   mustBeGreaterOrEqualTo, mustBeLessThan, mustBeLessOrEqualTo,
  severity: error           #   mustBeBetween: [lo, hi], mustNotBeBetween: [lo, hi]
  description: Why this check exists
```

`dimension` is one of: `accuracy`, `completeness`, `conformity`, `consistency`, `coverage`, `timeliness`, `uniqueness`.

## Library Metrics the CLI Executes

These are the `metric` values `datacontract test` (and `ci`) actually run — others are accepted by lint but skipped with a warning at test time:

### Completeness — `nullValues` / `missingValues` (property-level)

```yaml
- metric: nullValues
  mustBe: 0                       # hard requirement, pairs with required: true
  dimension: completeness

- metric: missingValues           # nulls plus sentinel values
  mustBeLessThan: 5
  unit: percent                   # percent works for nullValues/missingValues/invalidValues
  arguments:
    missingValues: ['', 'N/A', 'unknown']
```

Add a `nullValues mustBe: 0` check for every business-critical property marked `required: true`.

### Uniqueness — `duplicateValues`

```yaml
# property-level (primary keys):
- metric: duplicateValues
  mustBe: 0
  dimension: uniqueness

# schema-object-level composite uniqueness:
- metric: duplicateValues
  mustBe: 0
  arguments:
    properties: [user_id, event_date]
```

Every property marked `primaryKey: true` or `unique: true` deserves one.

### Validity — `invalidValues` (property-level)

```yaml
- metric: invalidValues
  mustBe: 0
  dimension: conformity
  arguments:
    validValues: ['hard', 'soft', 'semi-hard', 'blue', 'fresh', 'aged']

- metric: invalidValues           # pattern instead of a value list
  mustBeLessThan: 1
  unit: percent
  arguments:
    pattern: '^\d{5}$'
```

An `invalidValues` check needs `validValues` or `pattern` in `arguments`, or it is skipped.

### Volume — `rowCount` (schema-object-level)

```yaml
- metric: rowCount
  mustBeGreaterThan: 0            # did the load actually happen?
```

## Range Checks Belong on the Property

Numeric ranges are schema constraints, not quality entries — put them in `logicalTypeOptions`, which `datacontract test` enforces:

```yaml
- name: quantity_in_stock
  logicalType: integer
  logicalTypeOptions:
    minimum: 0
- name: alcohol_percentage
  logicalType: number
  logicalTypeOptions:
    minimum: 0
    maximum: 100
```

`exclusiveMinimum`/`exclusiveMaximum` are numbers (modern JSON Schema style), not booleans — `exclusiveMinimum: 0` means "> 0".

## Freshness and Retention Are SLAs

Freshness is not a quality metric in ODCS — express it in `slaProperties`, which `datacontract test` also enforces:

```yaml
slaProperties:
- property: freshness
  value: 24
  unit: h                         # m | h | d
  element: cheese_inventory.last_updated
- property: retention
  value: P5Y
```

Base the freshness threshold on the refresh schedule plus slack — a daily 2 AM batch job needs `24h`, not `2h`. One entry per table: repeat the `freshness` property with a different `element` for each timestamped schema object.

## SQL and Custom Checks

For anything the library metrics can't express:

```yaml
- type: sql
  query: SELECT COUNT(*) FROM cheese_inventory WHERE expiration_date < CURRENT_DATE
  mustBe: 0
  description: No expired stock should remain in inventory

- type: custom                    # delegate to an external engine
  engine: soda
  implementation: |
    type: duplicate_percent
    columns: [cheese_id]
    must_be_less_than: 1.0
```

Prefer library metrics — they are portable across engines; reach for `sql` when the rule is genuinely bespoke.

## Choosing Thresholds

- Match thresholds to business requirements, not technical ideals — 100% completeness on an optional field is a false alarm generator.
- Start with a few critical checks (primary key uniqueness, required-property completeness, freshness) and add more incrementally; a wall of failing checks on day one gets ignored.
- Prefer `mustBe: 0` for hard invariants (keys, required fields) and percentage tolerances for soft expectations.
- Use the `description` field to record why a non-obvious threshold was chosen — future maintainers will otherwise "fix" it.
- Test checks against real data (`datacontract test`) before merging when credentials are available; a check that has never run is a guess.
