# Tool use basics

Tool use (function calling) turns the model from a text generator into something that can query a database, hit an API, or run a calculation — and then reason over the result.

## The loop

1. **You** send a message plus a list of available tools (each with a name, description, and input schema).
2. **The model** decides whether to call a tool. If so, it emits a structured `tool_use` block: the tool name and JSON arguments.
3. **Your code** executes the tool and returns a `tool_result` with the output.
4. **The model** reads the result and either calls another tool or produces its final answer.

The model never runs your code — it just *requests* a call. You stay in control of execution, which is the whole safety model.

## Minimal shape (Anthropic Messages API)

```json
{
  "tools": [{
    "name": "get_weather",
    "description": "Get current weather for a city.",
    "input_schema": {
      "type": "object",
      "properties": { "city": { "type": "string" } },
      "required": ["city"]
    }
  }],
  "messages": [{ "role": "user", "content": "Weather in Timișoara?" }]
}
```

The model replies with a `tool_use` block requesting `get_weather({city:"Timișoara"})`. You run it, return a `tool_result`, and it composes the final answer.

## Multi-tool & chained calls

The model can call several tools in sequence, using each result to decide the next step. Return every `tool_result` before expecting the final answer, and keep the full message history so it has context for later calls.

## Why this matters for GLM

Claude Code relies heavily on structured tool calling to drive its loop. When you [run GLM under Claude Code](../00-getting-started/running-glm-with-claude-code.md), tool-calling quality is what determines whether multi-file edits land cleanly. Strong, well-described tools help any engine; weak schemas hurt the weaker engine first.
