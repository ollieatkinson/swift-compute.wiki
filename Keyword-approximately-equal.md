# `approximately_equal`

Checks whether two numbers are close to each other.

The result is `true` when `abs(lhs - rhs) < accuracy`.

## Shape

```json
{
  "{returns}": {
    "approximately_equal": {
      "lhs": 10.0,
      "rhs": 10.1,
      "accuracy": 0.2
    }
  }
}
```

## Example

```json
{
  "{returns}": {
    "approximately_equal": {
      "lhs": { "{returns}": { "item": ["spell_strength"] } },
      "rhs": 80.0,
      "accuracy": { "{returns}": { "item": ["tolerance"] } }
    }
  }
}
```
