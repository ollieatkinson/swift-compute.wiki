# `array_subscript`

Reads one array element by index.

## Shape

```json
{
  "{returns}": {
    "array_subscript": {
      "of": ["a", "b", "c"],
      "index": 1,
      "reversed": false
    }
  }
}
```

- Negative indexes count from the end.
- `reversed` reverses the source before selecting.
- Out-of-range indexes return `null`.

## Examples

```json
{
  "{returns}": {
    "array_subscript": {
      "of": ["a", "b", "c"],
      "index": -1
    }
  }
}
```

The result is `"c"`.

```json
{
  "{returns}": {
    "array_subscript": {
      "of": ["a", "b", "c"],
      "index": 0,
      "reversed": true
    }
  }
}
```

The result is `"c"`.
