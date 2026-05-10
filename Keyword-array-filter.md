# `array_filter`

Keeps array elements whose predicate returns `true`.

The predicate runs once for each element. During each predicate run, `item` is the current element.

## Shape

```json
{
  "{returns}": {
    "array_filter": {
      "array": [],
      "predicate": true
    }
  }
}
```

## Example

```json
{
  "{returns}": {
    "array_filter": {
      "array": [
        { "name": "Dorothy", "has_ticket": true },
        { "name": "Scarecrow", "has_ticket": false }
      ],
      "predicate": {
        "{returns}": {
          "comparison": {
            "equal": {
              "lhs": { "{returns}": { "item": ["has_ticket"] } },
              "rhs": true
            }
          }
        }
      }
    }
  }
}
```

The result keeps only Dorothy.
