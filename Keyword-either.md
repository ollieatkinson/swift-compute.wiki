# `either`

Returns the value from the first matching branch.

Each branch has the same shape as `this`: a `value` and optional `condition`.

## Shape

```json
{
  "{returns}": {
    "either": [
      {
        "value": "first",
        "condition": false
      },
      {
        "value": "second"
      }
    ]
  }
}
```

## Example

```json
{
  "{returns}": {
    "either": [
      {
        "value": "enter the Emerald City",
        "condition": {
          "{returns}": {
            "comparison": {
              "equal": {
                "lhs": { "{returns}": { "item": ["slippers_color"] } },
                "rhs": "ruby"
              }
            }
          }
        }
      },
      {
        "value": "keep following the yellow brick road"
      }
    ]
  }
}
```
