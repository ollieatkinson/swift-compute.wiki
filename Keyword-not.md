# `not`

Negates a boolean.

## Shape

```json
{
  "{returns}": {
    "not": true
  }
}
```

The payload can be a literal boolean or another computation that returns a boolean.

## Example

```json
{
  "{returns}": {
    "not": {
      "{returns}": {
        "item": ["under_sleep_spell"]
      }
    }
  }
}
```

With item context `{ "under_sleep_spell": false }`, the result is `true`.
