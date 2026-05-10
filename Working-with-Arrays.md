# Working with Arrays

Compute includes array helpers for selecting, reshaping, sorting, grouping, and reducing JSON arrays.

## Read one element

```json
{
  "{returns}": {
    "array_subscript": {
      "of": ["Kansas", "Munchkinland", "Emerald City"],
      "index": -1
    }
  }
}
```

The result is `"Emerald City"`. Negative indexes count from the end.

## Filter with item context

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

The predicate runs once per element, and each element is available through `item`.

## Map into a new shape

```json
{
  "{returns}": {
    "array_map": {
      "over": [
        { "first": "Dorothy", "last": "Gale" }
      ],
      "copy": [
        {
          "value": { "{returns}": { "item": ["first"] } },
          "to": ["given_name"]
        },
        {
          "value": { "{returns}": { "item": ["last"] } },
          "to": ["family_name"]
        }
      ]
    }
  }
}
```

The result is:

```json
[
  {
    "family_name": "Gale",
    "given_name": "Dorothy"
  }
]
```

## Reduce with accumulator context

`array_reduce` exposes an item object containing `item`, `index`, and `accumulator` for each iteration. Use a custom keyword, `eval`, or another composition to produce the next accumulator.
