# `date`

Creates a date value from epoch seconds or an ISO-8601 string with fractional seconds.

Date values are most useful when composed with `seconds`.

## From epoch seconds

```json
{
  "{returns}": {
    "date": {
      "since": {
        "epoch": 1704067200.25
      }
    }
  }
}
```

## From ISO-8601

```json
{
  "{returns}": {
    "date": {
      "from": {
        "iso": "2024-01-01T00:00:00.250Z"
      }
    }
  }
}
```

The ISO string must include fractional seconds.

## Composed input

```json
{
  "{returns}": {
    "date": {
      "since": {
        "epoch": { "{returns}": { "item": ["created_at_epoch"] } }
      }
    }
  }
}
```
