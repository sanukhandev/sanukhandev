---
title: "The Cheapest LLM Is Not Always the Cheapest Next Turn"
description: "Design cache-aware model routing for multi-turn AI agents using session affinity, switching costs, and reproducible evaluations."
tags: [ai, architecture, llm, programming]
published: false
---

A coding agent spends ten minutes reading a repository, inspecting tests and narrowing down a regression. The next user message is two words: "Go ahead."

A router looking only at those two words might select a cheap model. But the actual work is to implement a change using the context accumulated over the previous ten minutes. Moving the conversation can also mean paying to process that context again.

The price of a model is not the price of switching to it.

On December 26, 2026, Vercel [announced public beta availability of Auto Routing in AI Gateway](https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway). Its approach combines request difficulty with the economics of cached context. The [technical documentation](https://vercel.com/docs/ai-gateway/models-and-providers/auto-routing), updated December 23, describes how model selection interacts with session affinity.

This is a useful occasion to examine a broader architecture problem: how should an agent platform decide whether to change models halfway through a task?

## Route a unit of work, not a sentence

A single-turn classification system can often treat each request independently. An agent is different. Its next action depends on a sequence of observations, decisions and tool results.

Consider a support agent investigating a failed payment. It retrieves transaction records, reads an operational policy and asks the operator to confirm the next step. The confirmation is linguistically simple but operationally significant.

Difficulty estimation should consider the outstanding task, not merely the length of the latest message. A useful routing input includes the task phase, required capabilities, remaining context, risk classification and whether an operation is already underway.

That does not mean every step needs the strongest model. It means the router must distinguish a cheap independent subtask from a short continuation of an expensive task.

For example, extracting a known field from a tool result might be delegated to a smaller model with a minimal input. Transferring the entire investigation to that model is a different decision with a different cost.

## Put a price on losing the cache

Prompt caching can reduce the cost of processing a repeated prefix. Its actual economics depend on the provider, model, cache eligibility, retention and pricing. A cache is not a portable copy of the conversation that every provider can reuse.

Here is a deliberately simplified example. Assume the next turn contains 60,000 reusable input tokens, 2,000 new input tokens and 1,000 output tokens. Model A has a warm cache for the prefix. Model B has no reusable cache.

The following rates are hypothetical dollars per million tokens, not current vendor prices.

| Rate | Model A | Model B |
| --- | ---: | ---: |
| Uncached input | 3.00 | 1.00 |
| Cached input read | 0.30 | Not available for this turn |
| Output | 12.00 | 4.00 |

Keeping A costs 60,000 × 0.30 / 1,000,000 for cached input, plus 2,000 × 3 / 1,000,000 for new input, plus 1,000 × 12 / 1,000,000 for output. The total is $0.036.

Switching to B costs 62,000 × 1 / 1,000,000 plus 1,000 × 4 / 1,000,000. The total is $0.066.

The model with the lower published input and output rates is more expensive for this particular turn.

This calculation excludes decision calls, cache writes, retries, tool charges and latency. It assumes the cached prefix is eligible and actually hits. It also assumes both models can complete the task acceptably. These are important conditions, not implementation details.

The conclusion can reverse over subsequent turns. If B establishes its own cache and the task continues, the initial switching cost might be recovered. A router should consider the expected remaining work, not assume the next turn is the last one.

## Make session affinity a policy, not a permanent lock

Vercel's beta is an example of a managed router that considers cache state. Its documented behavior favors continuity during a warm session, retains the target during tool-result continuations and permits a new selection when the session becomes cold. A routing decision can itself incur token charges.

For a platform implementing its own policy, I would separate three decisions:

1. Eligibility: which models and providers satisfy context, tool, data-handling and task requirements?
2. Continuity: can the existing target complete the next phase without losing useful state?
3. Economics: does the expected improvement justify switching and any additional evaluation cost?

Eligibility must come first. A warm cache cannot justify using a provider that violates a tenant's data policy. Likewise, a cheap target is not a valid choice if it lacks the required structured output or tool capabilities.

The routing policy should also have hysteresis: a small estimated improvement should not trigger a switch every time the difficulty estimate changes. A minimum expected saving or a meaningful quality improvement can justify a transition. The threshold should be calibrated with real traffic rather than copied from an unrelated benchmark.

Affinity should expire or be explicitly reset at a sensible task boundary. Otherwise a single difficult step can leave a long-running conversation on an unnecessarily expensive target.

## Keep the execution state outside the model

A conversation transcript is not an execution ledger.

Suppose an agent requests a refund through a tool and the network connection fails before the result reaches the model. Changing models does not establish whether the refund happened. Retrying the entire tool loop may repeat the operation.

Persist the operation identity, arguments, authorization and observed result independently of the model session. When a provider fails, the orchestrator can reconcile the operation before resuming. If the downstream API supports idempotency keys, reuse the key for the same intended operation.

A model switch should be allowed at a well-defined boundary, such as after an outstanding tool operation has been reconciled. Where the provider requires opaque continuation state that cannot be transferred, the orchestrator should either preserve the original target or start a supported new turn from durable application state.

This is why session affinity is helpful but insufficient. It improves continuity; it does not provide transaction semantics.

## Evaluate the routing policy as a system

A router introduces a new source of variation. Even when the application prompt is unchanged, the selected target may differ because of cache state, provider availability or changes to the candidate lineup.

Start with a fixed-model baseline. Replay a representative set of multi-turn tasks against that baseline and the proposed routing policy. Use isolated or simulated tools for operations that could otherwise have external effects.

Include long-context continuations, brief approvals, cold sessions, warm sessions, provider failures and tasks that genuinely require escalation. Record the actual served model and provider, not just the logical routing alias.

Measure accepted task outcomes, total cost per accepted outcome, end-to-end latency, cache usage, model switches and duplicate or unresolved tool operations. Include the cost of failed attempts. A cheaper answer that needs a second attempt is not necessarily a cheaper task.

For reproducibility, record the routing policy version, candidate lineup and evaluation inputs. Vercel's documentation explicitly distinguishes automatic selection from direct model calls for workloads requiring a fixed target. The same distinction applies to an internal router.

I would reject a routing policy that reduces token spending while increasing unresolved operations or degrading an agreed quality threshold. Cost is an optimization objective inside those constraints, not a substitute for them.

## Roll out by task class

Start with low-risk, read-only workloads. Compare the router against a fixed target before allowing it to control more consequential tool workflows. A shadow evaluation can estimate routing decisions without executing a second copy of a side-effecting task.

Keep an explicit fixed-model escape hatch. Record why a target changed, but avoid logging raw prompts or secrets merely to explain the decision.

Managed routing can remove a substantial amount of provider-selection logic. It does not remove the application's responsibility for authorization, durable execution state or acceptance criteria. In particular, the Vercel feature discussed here is still in public beta; its documented limitations include lack of bring-your-own-key support.

The useful abstraction is not "always choose the cheapest model." It is "choose the least expensive eligible execution path that meets the task's requirements."

Sometimes that means staying exactly where you are.

## References

- [Vercel: Auto Routing is now available on AI Gateway, December 26, 2026](https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway)
- [Vercel: AI Gateway Auto Routing documentation, updated December 23, 2026](https://vercel.com/docs/ai-gateway/models-and-providers/auto-routing)

*AI assisted with research and drafting this article. The pricing example and proposed evaluation design are illustrative, not measured production results.*

## About the Author

I write about software architecture, AI, automation, and real-world engineering challenges.

Explore more of my work and technical insights at [sanukhan.dev](https://sanukhan.dev/).
