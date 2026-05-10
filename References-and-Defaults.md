# References and Defaults

The `from` keyword reads external values through a registered references provider. It is useful when a compute document needs values from device state, private stores, feature flags, or other local systems.

`from` is not in `Computer.default`. Register it when creating the runtime.

```swift
let runtime = Compute.Runtime(
    document: document,
    functions: [
        Compute.Keyword.From.Function(references: deviceReferences)
    ]
)
```

## Reference lookup

```json
{
  "{returns}": {
    "from": {
      "reference": "traveler.has_ruby_slippers"
    }
  }
}
```

## Reference context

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

Any `{returns}` document can include a sibling `default` value. The default is used when the keyword returns `null` or fails.

```json
{
  "{returns}": {
    "from": {
      "reference": "emerald_city.gate_open"
    }
  },
  "default": false
}
```

Defaults can also be computed:

```json
{
  "{returns}": {
    "from": {
      "reference": "display.name"
    }
  },
  "default": {
    "{returns}": {
      "text": {
        "from": {
          "joining": {
            "array": ["Traveler"],
            "separator": ""
          }
        }
      }
    }
  }
}
```
