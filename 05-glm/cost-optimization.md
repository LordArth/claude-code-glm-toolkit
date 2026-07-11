# Cost optimization

How to actually capture GLM's savings without stepping on the rakes.

## The headline

Routing short-loop, high-volume work to GLM runs at roughly **2–5%** of frontier per-token cost. On a heavy coding workload that's the difference between a hobby-killing bill and a rounding error. But the savings only materialize if you route well and don't fight the pricing model.

## Levers

**1. Route by task shape.** The single biggest lever. Don't run everything on the frontier model "to be safe"; don't run everything on GLM and eat quality loss on hard tasks. Use the [routing table](../04-claude-code-workflows/multi-model-delegation.md).

**2. Use the cheap model for the cheap slot.** Put `glm-4.7` in the Haiku slot so routine internal calls don't hit the flagship. Reserve `glm-5.2` for real work.

**3. Mind peak hours.** GLM pricing can carry multipliers in peak windows and discounts off-peak, with periodic promos. Schedule big automated jobs (batch reviews, codegen sweeps) for off-peak. If you run CI-heavy agent tasks, this compounds.

**4. Keep context lean.** Cost scales with tokens. A bloated `CLAUDE.md` and pasted reference material tax every turn. Lean context is cheaper *and* better — see [context management](../04-claude-code-workflows/context-management.md).

**5. Don't reach for 1M context by default.** The `glm-5.2[1m]` window is great for genuinely huge inputs, but larger context = more tokens = more cost, and a focused context usually beats a giant one. Use it deliberately, not habitually.

**6. Consider Coding Plan vs. pay-as-you-go.** If your usage is steady and heavy, a subscription Coding Plan often beats metered billing. If it's spiky, metered may win. Do the arithmetic on *your* volume.

## Where the frontier model still earns its cost

Cheap output that's wrong isn't cheap — it costs rework, review time, and sometimes production incidents. For long-horizon, judgment-heavy, or ship-unreviewed work, the frontier model's reliability is often the cheaper choice *all-in*. Optimize total cost of correct output, not sticker price per token.

## The meta-point

Build the re-check into your routine: model names, defaults, and prices in this space change on the scale of weeks. A routing setup that was optimal last month may not be this month. Keep the shell function and the table; revisit the numbers.
