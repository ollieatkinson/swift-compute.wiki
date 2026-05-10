# `map`

Builds or updates an object by copying values from a source value into destination paths.

## Shape

```json
{
  "{returns}": {
    "map": {
      "src": {},
      "dst": {},
      "copy": [
        {
          "value": "Dorothy",
          "to": ["name"]
        }
      ]
    }
  }
}
```

- `src` is the source value.
- `dst` is optional. If omitted, `src` is used as the starting destination.
- `copy` is an array of copy operations.
- `to` is a path of object keys and array indexes.

## Example

```json
{
  "{returns}": {
    "map": {
      "src": {
        "first": "Dorothy",
        "last": "Gale"
      },
      "dst": {},
      "copy": [
        {
          "value": { "{returns}": { "item": ["first"] } },
          "to": ["traveler", "given_name"]
        },
        {
          "value": { "{returns}": { "item": ["last"] } },
          "to": ["traveler", "family_name"]
        }
      ]
    }
  }
}
```

The result is:

```json
{
  "traveler": {
    "family_name": "Gale",
    "given_name": "Dorothy"
  }
}
```
