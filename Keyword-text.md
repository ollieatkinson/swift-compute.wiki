# `text`

Builds strings.

Currently `text` supports joining an array of strings.

## Shape

```json
{
  "{returns}": {
    "text": {
      "from": {
        "joining": {
          "array": ["a", "b"],
          "separator": ", ",
          "terminator": "."
        }
      }
    }
  }
}
```

`separator` and `terminator` are optional and default to empty strings.

## Example

```json
{
  "{returns}": {
    "text": {
      "from": {
        "joining": {
          "array": [
            { "{returns}": { "item": ["first"] } },
            { "{returns}": { "item": ["last"] } }
          ],
          "separator": " "
        }
      }
    }
  }
}
```

With item context `{ "first": "Dorothy", "last": "Gale" }`, the result is `"Dorothy Gale"`.
