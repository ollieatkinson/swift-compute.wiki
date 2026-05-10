# `array_group`

Groups array values.

`array_group` has two modes:

- `into`: split by group sizes
- `by`: group by a computed key

Use exactly one of `into` or `by`.

## Group into counts

```json
{
  "{returns}": {
    "array_group": {
      "array": [1, 2, 3, 4, 5],
      "into": {
        "counts": [2],
        "overflow": "patterned",
        "remainder": "grouped"
      }
    }
  }
}
```

The result is `[[1, 2], [3, 4], [5]]`.

## Group by key

```json
{
  "{returns}": {
    "array_group": {
      "array": [
        { "type": "traveler", "name": "Dorothy" },
        { "type": "guide", "name": "Glinda" },
        { "type": "traveler", "name": "Scarecrow" }
      ],
      "by": {
        "value": { "{returns}": { "item": ["type"] } },
        "order": "ascending"
      }
    }
  }
}
```

The result is an array of grouped elements, ordered by group key.

## Options

`overflow` can be:

- `trimmed`: drop extra values after the first pass
- `grouped`: put remaining values into one final group
- `patterned`: repeat the counts pattern

`remainder` can be:

- `trimmed`: drop incomplete groups
- `grouped`: include the incomplete group
