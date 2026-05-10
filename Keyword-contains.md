# `contains`

Checks whether a string contains a substring, or whether an array contains a JSON value.

## Shape

```json
{
  "{returns}": {
    "contains": {
      "lhs": ["Kansas", "Munchkinland", "Emerald City"],
      "rhs": "Emerald City"
    }
  }
}
```

## String Example

```json
{
  "{returns}": {
    "contains": {
      "lhs": "Follow the yellow brick road",
      "rhs": "yellow brick road"
    }
  }
}
```

## Array Example

```json
{
  "{returns}": {
    "contains": {
      "lhs": ["basket", "ruby slippers", "map"],
      "rhs": "ruby slippers"
    }
  }
}
```
