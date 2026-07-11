# Fundamentals

A prompt is a specification. The clearer the spec, the less the model has to guess — and guessing is where quality dies. Five levers, in rough order of impact.

## 1. Be explicit about the goal, the constraints, and the format

Models don't read minds; they read tokens. State what you want, what to avoid, and how the answer should be shaped.

**Weak:** "Summarize this."
**Strong:** "Summarize this in 3 bullets for a busy exec. Lead with the decision needed. No jargon."

## 2. Give context before instruction

Put the material first, the task last. The model reads top-to-bottom; ending on the instruction keeps it fresh when generation starts.

```
<document>
...long input...
</document>

Now: extract every dollar figure and who it's owed to, as a table.
```

## 3. Show, don't just tell

One good example teaches more than a paragraph of description. See [few-shot](few-shot-examples.md). This is the highest-leverage move for format and style.

## 4. Let it think before it answers

For anything with reasoning, ask for the reasoning first (or use a thinking step). Answers that jump straight to a conclusion are more error-prone. See [chain of thought](chain-of-thought.md).

## 5. Constrain the output

If you need JSON, say "output only JSON, no prose." If you need 200 words, say so. Unconstrained outputs drift. See [output control](output-control.md).

## The universal loop

Draft → run → inspect where it went wrong → fix the *spec*, not just the wording → repeat. Most "the model is dumb" moments are actually under-specified prompts.

## Portability note

These fundamentals hold across engines. GLM and Claude both reward explicitness, structure, and examples. Where behavior differs, it's usually in *how much* reasoning scaffolding a model needs — GLM often benefits from slightly more explicit step-by-step structure on complex tasks.
