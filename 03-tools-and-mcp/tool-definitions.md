# Tool definitions

The model can only use a tool as well as you describe it. A tool definition is a prompt in disguise — the `description` and schema are what the model reads to decide *whether*, *when*, and *how* to call it.

## The three parts

```json
{
  "name": "search_orders",
  "description": "Search customer orders by email or order ID. Use when the user asks about the status, contents, or history of an order.",
  "input_schema": {
    "type": "object",
    "properties": {
      "query": { "type": "string", "description": "An email address or an order ID like ORD-12345." },
      "status": { "type": "string", "enum": ["open","shipped","cancelled"], "description": "Optional filter." }
    },
    "required": ["query"]
  }
}
```

## Rules for good definitions

1. **Describe *when* to use it, not just what it does.** "Use when the user asks about order status" beats "searches orders." This is the same principle as [skill descriptions](../02-skills/skill-descriptions.md).
2. **Document every parameter.** Each property needs a `description` with format and examples. `ORD-12345` tells the model the shape; "an order id" doesn't.
3. **Use `enum` for closed sets.** Constrain the model to valid values instead of hoping it guesses them.
4. **Mark `required` honestly.** Required fields the model can't infer will make it hallucinate values — better to prompt the user.
5. **Keep tools single-purpose.** One clear job per tool. A do-everything tool with a mode flag confuses routing.

## Naming

Verb-noun, lowercase, specific: `create_ticket`, `list_invoices`, `run_query`. Avoid vague names like `handle` or `process`.

## Errors are part of the interface

Return structured, informative errors ("no order found for that email") rather than throwing. The model can recover from a clear error — it can't recover from a stack trace it can't parse.
