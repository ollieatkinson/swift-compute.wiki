# Composing Keywords

Any field marked as a value in a keyword can usually contain another `{returns}` document. The runtime resolves nested computations before using the value.

## Example: eligibility check

```json
{
  "{returns}": {
    "yes": {
      "if": [
        {
          "{returns}": {
            "comparison": {
              "greater_or_equal": {
                "lhs": { "{returns}": { "item": ["steps_on_road"] } },
                "rhs": 10
              }
            }
          }
        },
        {
          "{returns}": {
            "not": { "{returns}": { "item": ["under_sleep_spell"] } }
          }
        }
      ]
    }
  }
}
```

With item context:

```json
{
  "steps_on_road": 21,
  "under_sleep_spell": false
}
```

The result is `true`.

## Common Patterns

- Use `item` to read the current local context.
- Use `from` to read external or subscribed values.
- Use `comparison`, `contains`, `exists`, and `approximately_equal` to produce booleans.
- Use `yes`, `not`, and `either` to combine boolean checks and select values.
- Use `map` and `array_map` to build output objects from source data.
- Put `"default"` beside `{returns}` to provide a fallback when a keyword returns `null` or throws.

## Defaults

```json
{
  "{returns}": {
    "this": {
      "value": "primary",
      "condition": false
    }
  },
  "default": "fallback"
}
```

The result is `"fallback"`.
