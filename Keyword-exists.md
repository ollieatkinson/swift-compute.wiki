# `exists`

Checks whether a value is present.

`exists` returns `false` when the value is `null` or cannot be resolved.

## Shape

```json
{
  "{returns}": {
    "exists": {
      "value": "anything"
    }
  }
}
```

## Example

```json
{
  "{returns}": {
    "exists": {
      "value": {
        "{returns}": {
          "item": ["ruby_slippers"]
        }
      }
    }
  }
}
```

With item context `{ "ruby_slippers": true }`, the result is `true`.
