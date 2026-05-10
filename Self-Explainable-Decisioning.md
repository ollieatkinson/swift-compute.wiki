# Self-Explainable Decisioning

Self-explainable decisioning in `swift-compute` is exposed through the [`explain`](Keyword-explain) keyword.

Without `explain`, a compute document returns only the answer. With `explain`, the same document returns the answer plus the trace of how the answer was reached.

That makes product logic transparent without moving private client state to a backend. A UI can show the evaluated evidence, a support tool can inspect the trace, and an audit log can record the exact keyword outputs.

## What `explain` Adds

`explain` wraps a compute document:

```json
{
  "{returns}": {
    "explain": {
      "value": {
        "{returns}": {
          "yes": {
            "if": [
              { "{returns}": { "item": ["has_ruby_slippers"] } }
            ]
          }
        }
      },
      "mode": "foundation_model",
      "context": {
        "surface": "Emerald City gate",
        "decision": "May Dorothy enter?",
        "rule": "Dorothy may enter when she has ruby slippers and is not under a sleep spell."
      }
    }
  }
}
```

The response includes:

- `ok`: whether the wrapped compute completed successfully
- `value`: the final answer
- `summary`: a compact string form of the answer, not a natural-language explanation
- `thoughts`: the evaluated keyword trace, including the raw compute-shaped `input` and typed `output` for each step
- `error`: present when the wrapped compute fails
- `explanation`: optional natural-language explanation when `mode` is `foundation_model` and the local model is available

## Simple Decisions

For a simple boolean decision, `explain` shows the direct inputs and the final boolean.

Example outcome:

```json
{
  "explanation": "You are seeing this because you have ruby slippers and are not under a sleep spell.",
  "ok": true,
  "value": true,
  "summary": "true",
  "thoughts": [
    {
      "depth": 1,
      "input": { "{returns}": { "item": ["has_ruby_slippers"] } },
      "keyword": "item",
      "kind": "compute",
      "output": true,
      "route": ["{returns}", "explain", "value", "{returns}", "yes", "if", "0"]
    },
    {
      "depth": 1,
      "input": { "{returns}": { "yes": "..." } },
      "keyword": "yes",
      "kind": "compute",
      "output": true,
      "route": ["{returns}", "explain", "value"]
    }
  ]
}
```

In `trace` mode, no prose explanation is generated. The structured `thoughts` are the explanation: the app can render them directly or transform them into its own UI copy.

## Complex Decisions

For nested documents, `explain` captures each meaningful step. In a filtered list, the trace can show why one item was included and another was excluded.

Example outcome:

```json
{
  "explanation": "You are seeing this because Dorothy is the only companion who has a ticket, walked at least 10 steps on the road, and is not under a sleep spell.",
  "ok": true,
  "summary": "[{\"has_ticket\":true,\"name\":\"Dorothy\",\"steps_on_road\":21,\"under_sleep_spell\":false}]",
  "value": [
    {
      "has_ticket": true,
      "name": "Dorothy",
      "steps_on_road": 21,
      "under_sleep_spell": false
    }
  ],
  "thoughts": [
    {
      "depth": 1,
      "input": { "{returns}": { "yes": "..." } },
      "keyword": "yes",
      "kind": "compute",
      "output": true,
      "route": ["{returns}", "explain", "value", "{returns}", "array_filter", "predicate", "0"]
    },
    {
      "depth": 1,
      "input": { "{returns}": { "yes": "..." } },
      "keyword": "yes",
      "kind": "compute",
      "output": false,
      "route": ["{returns}", "explain", "value", "{returns}", "array_filter", "predicate", "1"]
    },
    {
      "depth": 1,
      "input": { "{returns}": { "yes": "..." } },
      "keyword": "yes",
      "kind": "compute",
      "output": false,
      "route": ["{returns}", "explain", "value", "{returns}", "array_filter", "predicate", "2"]
    },
    {
      "depth": 1,
      "input": {
        "{returns}": {
          "array_filter": {
            "array": "...",
            "predicate": "..."
          }
        }
      },
      "keyword": "array_filter",
      "kind": "compute",
      "output": [
        {
          "has_ticket": true,
          "name": "Dorothy",
          "steps_on_road": 21,
          "under_sleep_spell": false
        }
      ],
      "route": ["{returns}", "explain", "value"]
    }
  ]
}
```

This gives extreme transparency:

- the final list is visible
- the original compute-shaped input is preserved for each thought
- each predicate result is visible
- each nested comparison can be inspected on the keyword page output
- the route points to the exact part of the compute document that produced the value

## `trace` vs `foundation_model`

Use `trace` when your app wants structured evidence. The output includes `value`, `summary`, and `thoughts`; it does not include generated prose.

Use `foundation_model` when supported clients should also ask the local Apple model to produce a user-facing sentence from the trace. The structured trace is still returned, so the decision remains inspectable even when natural-language generation is unavailable.

```json
{
  "{returns}": {
    "explain": {
      "mode": "foundation_model",
      "context": {
        "surface": "Emerald City gate",
        "decision": "May Dorothy enter?",
        "rule": "Dorothy may enter when she has ruby slippers and is not under a sleep spell."
      },
      "value": {
        "{returns}": {
          "item": ["has_ruby_slippers"]
        }
      }
    }
  }
}
```

When local generation succeeds, the response includes an additional `explanation` string. In the run above, the simple gate decision produced:

```json
{
  "explanation": "You are seeing this because you have ruby slippers and are not under a sleep spell."
}
```

The generated wording can vary by model and availability, but the structured trace remains the source of truth.

## When to Use It

Use `explain` for:

- eligibility decisions
- feature access
- ranked or filtered lists
- safety or compliance decisions
- UI copy that needs to justify itself
- support tooling where a human needs to understand what happened

The wrapped compute document remains the source of truth. `explain` makes the decision legible.
