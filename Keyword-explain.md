# `explain`

Evaluates another compute document and returns the result with a displayable trace.

## Shape

```json
{
  "{returns}": {
    "explain": {
      "value": {
        "{returns}": {
          "item": ["has_ruby_slippers"]
        }
      },
      "mode": "trace",
      "context": {
        "label": "Ruby slippers available"
      }
    }
  }
}
```

`mode` is optional. Supported values:

- `trace`
- `foundation_model`

`foundation_model` can add a natural-language `explanation` on supported Apple platforms when the local model is available.

## Result Shape

On success:

```json
{
  "ok": true,
  "value": true,
  "summary": "true",
  "thoughts": []
}
```

On failure:

```json
{
  "ok": false,
  "value": null,
  "error": "message",
  "thoughts": []
}
```
