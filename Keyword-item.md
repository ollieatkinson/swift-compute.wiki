# `item`

Reads from the current item context.

## Shape

```json
{
  "{returns}": {
    "item": ["traveler", "name"]
  }
}
```

The payload is a path. Path components can be object keys or array indexes.

## Example

With item context:

```json
{
  "traveler": {
    "name": "Dorothy"
  },
  "scores": [10, 20, 30]
}
```

This returns `"Dorothy"`:

```json
{
  "{returns}": {
    "item": ["traveler", "name"]
  }
}
```

This returns `20`:

```json
{
  "{returns}": {
    "item": ["scores", 1]
  }
}
```
