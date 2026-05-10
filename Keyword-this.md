# `this`

Returns a value directly, optionally gated by a condition.

## Shape

```json
{
  "{returns}": {
    "this": {
      "value": "anything",
      "condition": true
    }
  }
}
```

`condition` is optional and defaults to `true`. If `condition` is false, `this` returns `null`, so a sibling `default` can take over.

## Example

```json
{
  "{returns}": {
    "this": {
      "value": "follow the yellow brick road",
      "condition": { "{returns}": { "item": ["has_map"] } }
    }
  },
  "default": "disabled"
}
```

With item context `{ "has_map": true }`, the result is `"follow the yellow brick road"`.
