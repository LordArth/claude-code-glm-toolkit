# Tool design patterns

Patterns that make tools the model actually uses well — and anti-patterns that make it flail.

## Do

**Single responsibility.** One tool, one job. `create_invoice`, not `manage_billing(action=...)`. Clear routing beats clever generality.

**Rich descriptions with trigger conditions.** Say *when* to use it. The description is read by the model exactly like a [skill description](../02-skills/skill-descriptions.md) — treat it as the trigger.

**Typed, documented parameters with examples.** `enum` for closed sets; example values in every description; honest `required` flags.

**Structured, parseable results.** Return JSON or clearly delimited text. The model reasons over what you return — make it legible.

**Actionable errors.** "No customer found for that email" lets the model recover or ask the user. A raw exception does not.

**Idempotency where it matters.** For write actions the agent might retry, design so a repeat call is safe or clearly rejected.

## Don't

**Overload one tool with a mode flag.** `do_thing(mode)` forces the model to reason about modes instead of tasks. Split it.

**Expose dozens of near-duplicate tools.** The menu becomes noise; routing accuracy drops. Consolidate or gate behind context.

**Return giant blobs.** Dumping 10k lines into context is expensive and drowns the signal. Paginate, summarize, or let the model request detail.

**Hide side effects.** If a tool sends an email or deletes data, the description must say so. Surprising side effects are how agents cause real damage.

**Assume the model will guess formats.** If an ID looks like `ORD-12345`, say that. Unspecified formats get hallucinated.

## The "would a new hire understand it?" test

Read your tool list as if you're a competent new employee with no other context. Could you tell which tool to use for a given request, and what to pass it, from the names and descriptions alone? If not, the model can't either. This is the same onboarding-doc instinct behind good skills.

## Weaker engines punish bad tools first

When routing GLM (or any smaller model) through the same harness, sloppy tool schemas degrade faster than they do on a frontier model. Tight tool design is the cheapest way to make a cheaper engine perform.
