# Output control

Getting the right *content* isn't enough if the *shape* is wrong. Controlling output format is what makes model calls usable inside pipelines and pleasant to read.

## Specify the format explicitly

- **Length:** "in 3 bullets", "under 100 words", "one paragraph".
- **Structure:** "as a markdown table with columns X, Y, Z".
- **Register:** "terse and technical", "plain language for a beginner".

## Getting clean JSON

Three things make JSON reliable:

1. **Say "output only JSON, no prose, no markdown fences."** Preamble is the usual culprit.
2. **Give the schema** — either a typed sketch or a filled example:

```
Respond with only this JSON shape:
{"name": string, "risk": "low"|"med"|"high", "reasons": string[]}
```

3. **Parse defensively.** Even with instructions, strip stray fences before parsing:

```js
const clean = text.replace(/```json|```/g, "").trim();
const data = JSON.parse(clean);
```

## Prefilling the start of the answer

If your harness allows it, seeding the beginning of the model's reply (e.g. with `{`) forces it straight into the format and skips the chatty intro. Very effective for JSON and for "answer with just the value."

## Controlling what to leave out

Negative space matters: "Don't include an intro or a summary — just the table." Models default to helpful framing; suppress it when you're feeding a machine.

## Steering length honestly

"Be concise" is vague. "Max 3 sentences" is enforceable. Prefer hard, checkable limits over adjectives.

## Portability

Format control transfers well across engines, but GLM can be a little more prone to wrapping JSON in prose or fences — the "output only JSON, no fences" instruction plus defensive parsing handles it cleanly.
