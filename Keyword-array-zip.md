# `array_zip`

Combines arrays by position.

The output length is limited by the shortest input array.

## Shape

```json
{
  "{returns}": {
    "array_zip": {
      "together": [
        ["a", "b"],
        [1, 2]
      ],
      "flattened": false
    }
  }
}
```

## Example

```json
{
  "{returns}": {
    "array_zip": {
      "together": [
        ["a", "b", "c"],
        [1, 2]
      ]
    }
  }
}
```

The result is:

```json
[
  ["a", 1],
  ["b", 2]
]
```

With `"flattened": true`, the result is `["a", 1, "b", 2]`.
