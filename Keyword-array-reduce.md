# `array_reduce`

Reduces an array to a single value.

Each iteration receives an `item` context with:

- `item`: the current array element
- `index`: the current zero-based index
- `accumulator`: the current accumulated value

## Shape

```json
{
  "{returns}": {
    "array_reduce": {
      "array": [],
      "initial": 0,
      "next": 0
    }
  }
}
```

## Example

This example uses the optional `eval` keyword as the reducer.

```json
{
  "{returns}": {
    "array_reduce": {
      "array": [2, 3, 5],
      "initial": 0,
      "next": {
        "{returns}": {
          "eval": {
            "expression": "accumulator + item",
            "context": {
              "accumulator": { "{returns}": { "item": ["accumulator"] } },
              "item": { "{returns}": { "item": ["item"] } }
            }
          }
        }
      }
    }
  }
}
```

The result is `10`.
