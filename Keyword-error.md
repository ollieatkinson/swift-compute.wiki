# `error`

Stops evaluation by throwing an error with a computed message.

## Shape

```json
{
  "{returns}": {
    "error": {
      "message": "Missing ruby slippers"
    }
  }
}
```

## Example

```json
{
  "{returns}": {
    "error": {
      "message": {
        "{returns}": {
          "text": {
            "from": {
              "joining": {
                "array": ["Missing field: ", "ruby_slippers"]
              }
            }
          }
        }
      }
    }
  }
}
```

Use a sibling `default` when you want to recover from the error.
