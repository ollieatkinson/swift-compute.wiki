# `eval`

Evaluates a JavaScript expression.

`eval` is provided by the package but is not in `Computer.default`. Register it explicitly with `Compute.Keyword.Eval.function`.

## Shape

```json
{
  "{returns}": {
    "eval": {
      "expression": "miles <= 18",
      "context": {
        "miles": 12
      }
    }
  }
}
```

The result is the JSON-compatible value returned by the JavaScript expression.

## Example with computed context

```json
{
  "{returns}": {
    "eval": {
      "expression": "first + second",
      "context": {
        "first": { "{returns}": { "item": ["a"] } },
        "second": { "{returns}": { "item": ["b"] } }
      }
    }
  }
}
```

With item context `{ "a": 20, "b": 22 }`, the result is `42`.
