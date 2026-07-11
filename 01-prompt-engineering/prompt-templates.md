# Prompt templates

Once a prompt works, don't rewrite it from scratch next time — parameterize it. A template is a proven scaffold with slots.

## Anatomy

```
<role/frame>

<context>
{{ project_context }}
</context>

<task>
{{ specific_ask }}
</task>

<constraints>
- {{ constraint_1 }}
- {{ constraint_2 }}
</constraints>

<format>
{{ output_shape }}
</format>
```

## A reusable extraction template

```
<document>
{{ text }}
</document>

Extract every {{ target }} mentioned above.
Return only JSON: an array of {"value": string, "context": string}.
If none are present, return [].
```

## A reusable review template

```
<diff>
{{ diff }}
</diff>

Review the change above. Prioritize: correctness, then security, then clarity.
For each issue: file:line, severity (blocker/warn/nit), and the minimal fix.
End with a one-line verdict: ship / fix-first / needs-discussion.
```

## Where templates live in practice

- **In your prompt library** for chat-style use (see [07](../07-prompt-library/)).
- **As a [skill](../02-skills/)** when you want Claude Code to load it automatically for a class of task.
- **As a [slash command](../04-claude-code-workflows/slash-commands.md)** when you want to invoke it explicitly by name.

The moment you paste the same shape twice, promote it to one of the above.
