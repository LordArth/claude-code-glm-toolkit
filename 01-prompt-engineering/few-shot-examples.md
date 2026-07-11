# Few-shot examples

Demonstration is the most reliable way to control format, style, and edge-case handling. When words fail to pin down what you want, show two or three examples and let the pattern do the work.

## Zero-shot vs. few-shot

- **Zero-shot:** just the instruction. Fine for simple, unambiguous tasks.
- **Few-shot:** the instruction plus worked examples. Use it whenever output *shape* or *style* matters, or when there are tricky cases.

## Anatomy of a good example set

```xml
<examples>
<example>
<input>hello world</input>
<output>{"lang": "en", "words": 2}</output>
</example>
<example>
<input>bonjour</input>
<output>{"lang": "fr", "words": 1}</output>
</example>
</examples>

<input>hola amigo</input>
```

## Rules that make examples work

1. **Cover the edges, not just the happy path.** Include the tricky case you keep getting wrong — empty input, multiple items, an exception to the rule.
2. **Be consistent.** Every example must follow the exact format you want back. One sloppy example poisons the pattern.
3. **2–5 is usually the sweet spot.** More helps on genuinely hard mappings; past that you get diminishing returns and wasted context.
4. **Match the real distribution.** If real inputs are messy, your examples should be too.
5. **Show the reasoning if you want reasoning.** If the output should include a rationale, demonstrate that in the examples.

## Negative examples

Sometimes the fastest way to kill a recurring mistake is to show it and label it wrong:

```xml
<bad_example reason="editorialized instead of quoting">
<output>The author brilliantly argues...</output>
</bad_example>
```

## Portability

Few-shot is one of the most transferable techniques across models. If a GLM prompt underperforms a Claude one, adding one or two more examples is often the cheapest fix.
