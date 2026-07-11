# XML structuring

Wrapping distinct parts of a prompt in tags is the single highest-ROI formatting habit. It removes ambiguity about where the data ends and the instruction begins, and it makes long prompts legible to both you and the model.

## The pattern

```xml
<context>
Background the model needs but shouldn't treat as instructions.
</context>

<data>
The actual thing to operate on.
</data>

<instructions>
What to do with the data.
</instructions>

<format>
Exactly how to shape the output.
</format>
```

## Why it works

- **Unambiguous boundaries.** No more "is this line part of the document or a command?"
- **Referenceable.** You can say "quote only from `<data>`" or "follow the schema in `<format>`."
- **Robust to length.** In a 5,000-token input, tags keep the structure clear where prose would blur.
- **Nestable.** `<examples><example>...</example></examples>` scales cleanly.

## Tag names are free — use meaningful ones

`<user_email>`, `<style_guide>`, `<prior_attempt>` communicate intent. Generic `<text1>` wastes the affordance.

## Especially powerful for

- **Extraction:** "Pull every figure from `<report>` into `<output>` as JSON."
- **Comparison:** wrap each item in its own tag so the model can address them individually.
- **Grounding:** "Answer using only `<sources>`; if it's not there, say so." This is a strong hallucination guard.

## Portability

Tag-structured prompts work well on both Claude and GLM. It's a plain-text convention, not a model feature — which is exactly why it's portable.
