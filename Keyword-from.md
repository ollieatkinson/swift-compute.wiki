# `from`

Reads an external value from a registered reference provider.

`from` is provided by the package but is not in `Computer.default`. Register it when creating the runtime.

```swift
Compute.Keyword.From.Function(references: deviceReferences)
```

## Shape

```json
{
  "{returns}": {
    "from": {
      "reference": "traveler.has_ruby_slippers",
      "context": {
        "traveler.id": "dorothy"
      }
    }
  }
}
```

`context` is optional.

## Example with computed context

```json
{
  "{returns}": {
    "from": {
      "reference": "emerald_city.access.allowed",
      "context": {
        "traveler.id": { "{returns}": { "item": ["id"] } }
      }
    }
  }
}
```

## Defaults

```json
{
  "{returns}": {
    "from": {
      "reference": "missing.flag"
    }
  },
  "default": false
}
```
