---
title: "How to Benchmark a Coding Agent on Your Own Codebase"
published: false
description: "A practical scorecard for testing coding agents on real changes, from browser acceptance to reviewer time and cost per accepted patch."
tags:
  - ai
  - testing
  - softwareengineering
  - devops
---

A patch can compile and still leave a page blank. During [a route-loading optimization on my portfolio](https://github.com/sanukhandev/sanu-khan-portfolio/pull/5), delaying the metadata request exposed a race on the Services page. The route could mount before its metadata was ready, and the later update could clear the view. A green build didn’t test that sequence. The Chromium check did.

That is the kind of failure I want a coding-agent benchmark to catch. I don’t want to know only whether the agent wrote code that ran. I want to know whether I could accept the change with the review and verification my team can realistically afford.

## Take the tasks from your own backlog

[Uber Engineering published its SWE benchmark on December 16](https://www.uber.com/us/en/blog/uber-swe-benchmark/). It describes 1,075 tasks taken from merged pull requests in three of its monorepos, with 19 models scored across all three. The results varied by repository. The takeaway isn’t to import Uber’s leaderboard. It’s to borrow the idea of replaying changes that matter on your own code.

Start with six to ten tasks if you want to set up a pilot. Pick a mix rather than drawing everything from your best-documented service:

- **A regression:** the build already passes, but a specific user action breaks.
- **A reuse task:** add a capability that should fit an existing module or API contract, rather than copying its logic.
- **A cross-layer change:** a small adjustment where the UI, application logic and stored data must agree.
- **A negative case:** an unsuccessful operation must leave the previous state intact and tell the user what happened.

Use recent changes whose intent a reviewer can still explain. Pin the repository before each change. Make the original requirements available, but hold the merged patch and the acceptance tests outside the agent workspace. The task should be solvable without seeing the answer. A different implementation can still pass if it meets the contract.

If a replay needs production data or credentials, replace them with synthetic fixtures. Check that the target behavior actually fails on the starting revision and that a known-good revision passes. Otherwise a green result might measure a broken test.

## Grade the behavior, not the patch shape

Turn the requirements into observations a reviewer can reproduce. For the Services case, I would separate four checks:

| Check | What it catches |
| --- | --- |
| Production build succeeds | Compile-time errors and missing build inputs |
| With metadata delayed, navigating to Services ends with one usable Services view | A timing bug that a fast request can hide |
| The canonical URL points to Services after navigation | The visible view and document metadata drifting apart |
| Browser Back restores the previous view | A late result replacing the route the visitor chose |

A test should wait for a meaningful condition, such as a request being held and then released, rather than sleeping for a fixed number of milliseconds and hoping the race happens. Do the same for other task types: test a denied action through its real entry point, or test a retry by replaying the same operation and checking the saved result.

Then add a second gate: **would an engineer accept this patch?** Give reviewers a short rubric. Did the change stay in scope? Did it reuse the right abstraction? Did it move complexity elsewhere, disable a safeguard, or add a workaround that another team will inherit? Record the first reason for rejection. “Failed on a slow response” is more actionable than “agent did poorly.”

## Put review time next to the pass rate

Run candidates under the same conditions: the same starting revision, instructions, tool access, time limit and hidden acceptance tests. Record model and agent versions. If an outcome swings from pass to fail between attempts, repeat it and show the variation rather than rounding it into a confident ranking. Treat a small pilot as a signal for further testing, not as a statistically settled leaderboard.

For each task, keep one row with the build result, acceptance result, reviewer decision, elapsed time, reviewer minutes and attempt cost. I would use the first pilot to answer three questions:

1. Which categories pass without a human rewriting the patch?
2. Which failures cost reviewers the most time?
3. Which tests would catch those failures even if a human wrote the change?

Uber reports cost per task. For a team deciding what work to hand off, I would also track **cost per accepted change**: divide the total cost of all attempts, including failures, by the number of changes that clear both gates. If none are accepted, report zero accepted and the total spent; there is no meaningful per-acceptance figure. Keep reviewer time separate unless you explicitly include it on both sides of the comparison.

## Use the results to decide what to delegate

A pilot can tell you that your agent handles bounded regressions well but needs an engineer to design cross-layer changes. It can also tell you something less exciting and more useful: your test suite doesn’t cover the behavior you were about to delegate.

Start with one change whose failure you can recognize from the outside. Write down exactly what must happen, then replay it. For the portfolio, that meant loading Services under a slow response, checking the page and canonical, and using Back. The important result was not that a patch compiled. It was that a visitor could get to Services and back again.

*Disclosure: AI assisted with researching and drafting this article.*

About the Author

I write about software architecture, AI, automation, and real-world engineering challenges.

Explore more of my work and technical insights at sanukhan.dev.
