# `seconds`

Returns the number of seconds between two date values.

## Shape

```json
{
  "{returns}": {
    "seconds": {
      "from": {
        "{returns}": {
          "date": {
            "from": {
              "iso": "2024-01-01T00:00:00.000Z"
            }
          }
        }
      },
      "to": {
        "{returns}": {
          "date": {
            "since": {
              "epoch": 1704067290.5
            }
          }
        }
      }
    }
  }
}
```

The result is `90.5`.
