# `count`

Counts a JSON value.

## Behavior

- `null` counts as `0`
- strings count characters
- arrays count elements
- objects count keys
- other primitive values count as `1`

## Shape

```json
{
  "{returns}": {
    "count": {
      "of": [1, 2, 3]
    }
  }
}
```

The result is `3`.

## Example

```json
{
  "{returns}": {
    "count": {
      "of": {
        "{returns}": {
          "item": ["companions"]
        }
      }
    }
  }
}
```

With item context `{ "companions": ["Scarecrow", "Tin Woodman"] }`, the result is `2`.
