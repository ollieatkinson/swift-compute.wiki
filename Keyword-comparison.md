# `comparison`

Compares two values.

## Operations

- `match`: regular expression match on strings
- `equal`: structural JSON equality
- `less`: ordered comparison
- `greater`: ordered comparison
- `less_or_equal`: ordered comparison
- `greater_or_equal`: ordered comparison

Ordered comparisons support numbers and strings.

## Shape

```json
{
  "{returns}": {
    "comparison": {
      "greater_or_equal": {
        "lhs": 21,
        "rhs": 18
      }
    }
  }
}
```

## Example

```json
{
  "{returns}": {
    "comparison": {
      "greater_or_equal": {
                "lhs": { "{returns}": { "item": ["steps_on_road"] } },
        "rhs": 18
      }
    }
  }
}
```

## Regular expression match

```json
{
  "{returns}": {
    "comparison": {
      "match": {
        "lhs": "Follow the yellow brick road",
        "rhs": "yellow\\sbrick\\sroad"
      }
    }
  }
}
```
