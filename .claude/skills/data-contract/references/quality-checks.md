# Quality Checks (SodaCL)

Contracts in this repo define quality checks as SodaCL under the top-level `quality` block:

```yaml
quality:
  type: SodaCL
  specification:
    checks for <model_name>:
      - <check>
```

`datacontract test` executes these against the platform in `servers`. `datacontract lint` only validates structure — it does not run the checks.

## Check Patterns by Category

### Freshness — is the data current?

```yaml
- freshness(last_updated) < 1d    # units: m, h, d
- freshness(updated_at) < 1h
```

Base the threshold on the refresh schedule in `servicelevels.frequency` plus slack — a daily 2 AM batch job needs `< 1d`, not `< 2h`.

### Completeness — is required data present?

```yaml
- missing_count(customer_id) = 0      # hard requirement (matches required: true)
- missing_percent(email) < 5%         # tolerance for genuinely optional data
```

Add a `missing_count(...) = 0` check for every field marked `required: true` that is business-critical.

### Uniqueness — no duplicates?

```yaml
- duplicate_count(order_id) = 0                # single-field (primary keys)
- duplicate_count(user_id, event_date) = 0     # composite uniqueness
```

Every field marked `primary: true` or `unique: true` deserves a `duplicate_count(...) = 0` check.

### Validity — do values make sense?

```yaml
# allowed values (the style used across this repo's contracts):
- invalid_count(cheese_type) = 0:
    valid values: ['hard', 'soft', 'semi-hard', 'semi-soft', 'blue', 'fresh', 'aged']

# numeric ranges:
- min(quantity_in_stock) >= 0
- min(unit_price) > 0
- max(weight_kg) <= 100

# format validation:
- invalid_count(email) = 0:
    valid format: email
- invalid_percent(postal_code) < 1%:
    valid regex: '^\d{5}$'
```

### Volume — did the load actually happen?

```yaml
- row_count > 0
- row_count between 1000 and 100000
```

## Choosing Thresholds

- Match thresholds to business requirements, not technical ideals — 100% completeness on an optional field is a false alarm generator.
- Start with a few critical checks (primary key uniqueness, required-field completeness, freshness) and add more incrementally; a wall of failing checks on day one gets ignored.
- Prefer `= 0` for hard invariants (keys, required fields) and percentage tolerances for soft expectations.
- When a check needs a non-obvious threshold (e.g. `< 5%` missing emails), note why in a YAML comment — future maintainers will otherwise "fix" it.
- Test checks against real data (`datacontract test`) before merging when credentials are available; a check that has never run is a guess.
