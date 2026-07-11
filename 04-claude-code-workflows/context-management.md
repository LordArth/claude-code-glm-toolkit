# Context management

The context window is the agent's working memory — and it degrades as it fills. Managing it is one of the highest-impact skills for getting good results over long sessions.

## Why it matters

As context grows, three things happen: cost per turn rises, latency rises, and — most importantly — the model's attention spreads thin. Important early instructions get diluted by pages of intermediate tool output. A fresh, focused context almost always outperforms a bloated one.

## Practical tactics

**Start fresh for new tasks.** Don't run a marathon session across unrelated work. When you switch tasks, start a new session. The old exploration isn't helping the new problem.

**Delegate noisy work to [subagents](subagents.md).** Big exploration or research generates lots of intermediate reading. Run it in a subagent so only the summary returns to your main context.

**Keep `CLAUDE.md` lean.** It's in context every turn. Bloat here taxes every interaction. Push procedures into on-demand [skills](../02-skills/).

**Use progressive disclosure.** Skills and referenced files load only when needed — that's the whole point. Don't paste reference material you could bundle.

**Compact deliberately.** When a long session is still on one task but getting heavy, summarize progress and continue from the summary rather than dragging the full history.

**Reference files, don't paste them.** Point the agent at a path and let it read what it needs, instead of dumping whole files into the prompt.

## Signs your context is too full

- The agent "forgets" an instruction you gave early.
- It re-reads files it already read.
- Responses get slower and vaguer.
- It contradicts an earlier decision.

When you see these, it's time to summarize-and-restart, not to repeat yourself louder.

## Engine note

Smaller/cheaper engines like GLM feel context pressure sooner than frontier models. If you're routing to GLM, lean harder on tight context: shorter sessions, more subagent delegation, leaner `CLAUDE.md`. The [1M-context option](../00-getting-started/running-glm-with-claude-code.md) helps for genuinely large inputs, but a big window is not a substitute for a *focused* one.
