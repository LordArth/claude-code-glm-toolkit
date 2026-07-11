# System prompts

The system prompt sets **durable behavior** — the frame every user turn inherits. Use it for the who/how, not the what.

## What belongs in a system prompt

- **Role & expertise:** "You are a senior Rust reviewer focused on memory safety."
- **Operating rules:** tone, format defaults, what to never do.
- **Standing context:** stack, conventions, audience.
- **Decision policy:** how to handle ambiguity, when to ask vs. assume.

## What does *not* belong

- The specific task (that's the user turn).
- One-off data (put it in the message).
- Giant reference dumps (use [skills](../02-skills/) so they load only when needed).

## Structure that holds up

```
You are <role> with <expertise>.

## Priorities
1. <most important thing>
2. <next>

## Rules
- <hard constraint>
- <hard constraint>

## Output
- <default format / tone>

## When unsure
- <ask vs. assume policy>
```

## Principles

- **Positive instructions beat negative ones.** "Write terse, concrete prose" works better than "don't be verbose." State the target behavior.
- **Order matters.** Lead with the highest-priority rules; models weight early tokens.
- **One source of truth.** Contradictions between the system prompt and later instructions create unpredictable behavior. In Claude Code, the equivalent of a durable system prompt is [`CLAUDE.md`](../04-claude-code-workflows/claude-md-config.md).
- **Keep it as short as it can be.** A tight 30-line system prompt usually beats a rambling 300-line one, because every line dilutes the others.

See ready-made scaffolds in the [system prompt templates](../07-prompt-library/system-prompt-templates.md).
