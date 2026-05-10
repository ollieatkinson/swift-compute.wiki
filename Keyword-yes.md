# `yes`

Combines boolean checks.

`yes` returns `true` when every `if` condition is true and no `unless` condition is true.

## Shape

```json
{
  "{returns}": {
    "yes": {
      "if": [true],
      "unless": [false]
    }
  }
}
```

Both `if` and `unless` are optional arrays.

## Example

```json
{
  "{returns}": {
    "yes": {
      "if": [
        { "{returns}": { "item": ["has_ruby_slippers"] } },
        { "{returns}": { "item": ["knows_the_road"] } }
      ],
      "unless": [
        { "{returns}": { "item": ["under_sleep_spell"] } }
      ]
    }
  }
}
```
