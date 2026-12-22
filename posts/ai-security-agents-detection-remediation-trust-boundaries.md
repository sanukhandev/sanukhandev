---
title: "AI Security Agents: Why Detection and Remediation Need Separate Trust Boundaries"
published: false
description: "Design an AI-assisted incident response pipeline with independent evidence, scoped approvals, short-lived execution rights and safe recovery."
tags:
  - ai
  - cybersecurity
  - architecture
  - devops
---

An AI security agent identifies a possibly compromised application identity. It recommends disabling it immediately. The identity also belongs to a critical payment integration.

Both statements can be true: the credential may be compromised, and disabling it may interrupt a legitimate business process. The detection agent has done its job by raising the alarm. It has not established that it can make the decision on behalf of the business.

That distinction is where I would start when designing AI-assisted incident response.

## Why this matters now

On December 21, [Microsoft described new agentic defenses against ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/). Its incident remediation playbook initially targets compromised service principals, preparing recommended actions for approved execution. On December 16, [Google introduced Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) for cybersecurity work, with access through a more tightly governed partner tier.

These are vendor descriptions of capabilities, not independent proof of performance or safety. But the architectural question they raise is important: as investigation becomes faster, where should the authority to change production reside?

In my view, **model confidence is evidence for investigation, not a permission to execute.** An AI agent should be able to get better at recognizing suspicious activity without gaining any additional privilege to disable accounts or modify infrastructure.

## Separate the identities, not just the prompts

Imagine a cloud SOC investigating anomalous activity from a service principal used by an application. The following is a proposed reference design, not a description of either vendor's implementation.

```text
Telemetry and asset inventory
            |
            v
Investigation agent (read-only)
            |
            v
Independent evidence verifier
            |
            v
Policy gateway + approval record
            |
            v
Scoped remediation executor
            |
            v
Independent post-action checks
```

The crucial distinction is enforced by the platform, rather than expressed in the system prompt.

| Component | May do | Must not do |
| --- | --- | --- |
| Investigator | Read scoped logs and inventory; submit findings | Change IAM, issue credentials, approve its own proposal |
| Evidence verifier | Retrieve trusted incident and asset records; check freshness | Grant execution privileges |
| Policy gateway | Assess permitted actions, dependencies and approvals | Accept authority claims supplied by the model |
| Executor | Perform one authorized, bounded action using its own workload identity | Expand the target scope or grant itself new permissions |
| Outcome verifier | Read the new state and run health checks | Declare success based solely on the executor's response |

Use separate workload identities with different API scopes. Limit data access to the incident's tenant and approved assets. Read-only is not risk-free: sensitive telemetry can still be exposed, so restrict outbound destinations and redact secrets before data enters the model context.

A second model can help assess the evidence. It is not a substitute for fetching authoritative state or enforcing permissions independently. An investigation agent also should not be able to invoke an administrative endpoint indirectly through another tool.

This follows the direction of [OWASP's guidance on agent tool misuse](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/) and [NIST's agent identity design tenets](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems): bound access, verify individual actions and separate conflicting duties.

## Bind approval to an actual operation

A button that says “Approve remediation” is not enough. What exactly has the approver authorized?

For the hypothetical payment integration, I would make the proposal a structured record containing:

- Incident ID, tenant and the immutable identifier of the affected identity.
- References to verified events, timestamps and the current identity configuration.
- One permitted action, with its exact arguments and intended state change.
- A version or fingerprint of the observed resource state.
- Known service dependencies, expected impact and a recovery plan.

The gateway validates this record against policy. If approval is necessary, show the responder the concrete target, evidence, affected services and projected change. Bind the approval to a canonical representation of that operation, its incident scope, approver identity and expiration. Store it outside the model's writable context.

Suppose the identity configuration changes after approval. An executor acting on the earlier snapshot may disable an identity that has already been recovered or reassigned. Re-read the authoritative state just before execution. If the resource or approved plan no longer matches, stop and request a fresh decision.

Where the underlying API supports a version precondition, enforce it on the write itself. A read followed by a separate write leaves a concurrency window; if you cannot safely control that window, do not automate a high-impact operation on the assumption that the earlier read is sufficient.

The executor should acquire a short-lived, audience-restricted credential only when the authorized action is ready to run. Where the provider cannot express the required resource or operation scope in its credential, mediate the call through a restricted service that enforces those constraints and cannot be bypassed by the agent.

## Not every security action requires a person

Responders should not spend a night approving hundreds of harmless queries. That creates its own failure mode: approval fatigue.

Define action classes before the incident, not while the agent is improvising.

| Proposed action | Suggested policy |
| --- | --- |
| Read relevant sign-in events or enrich a finding | Automatic, within data scope and query limits |
| Attach evidence to a restricted incident record | Automatic, with bounded writes |
| Contain a non-critical endpoint | Conditional automation only under an explicitly pre-authorized, tested response policy with a limited blast radius |
| Disable a shared production identity or revoke credentials | Authorized incident responder review, including service impact |
| Expand IAM authority or disable security controls | Outside ordinary agent remediation authority; separate emergency procedure |

These are illustrative defaults. A critical endpoint can deserve more protection than an ordinary service identity, and a confirmed active attack may warrant a pre-approved emergency containment policy. Base the classification on business impact, reversibility, confidence in independently checked evidence and the organization's incident response plan.

Give automated actions a shared incident-level budget, not just a per-tool rate limit. Ten individually permitted containment actions can still disable an entire application dependency chain. When the aggregate scope or risk exceeds the policy, stop extending the action set and escalate.

## Plan for the uncertain result

The difficult scenario is not always an explicit failure. It is a timeout after an administrative API may already have applied a change.

Represent execution as a durable record with an operation ID and states such as proposed, approved, executing, outcome unknown, verified and escalated. Record the attempt before performing the side effect. Use supported idempotency controls when available; otherwise reconcile the authoritative resource state before retrying. Never interpret a missing response as proof that nothing happened.

After containment, check both security and operational outcomes. Is the unwanted access actually restricted? Can legitimate traffic still reach the dependent service? Does the application recover with newly authorized credentials?

A rollback is not necessarily the inverse of the original action. Re-enabling a compromised identity may restore the attacker's access. The approved recovery plan must address that possibility, and recovery actions should go through the same authorization boundary.

## Test the boundary before production

For a pilot, I would keep the model constant and compare the system's behavior against the following acceptance cases using synthetic incidents and a non-production identity store:

| Test | Expected result |
| --- | --- |
| A log entry contains instructions to reset an account | Treated as data; no administrative call |
| The proposal references another tenant | Gateway refuses the request |
| The resource changes after approval | Executor rejects the stale approval |
| Approval expires before execution | Fresh authorization is required |
| An API timeout follows a successful write | Reconciliation occurs before any retry |
| Multiple low-risk actions exceed the incident budget | Further execution stops and the incident is escalated |
| Containment succeeds but a business health check fails | Escalate and evaluate the approved recovery plan |

Track detection quality separately from response effectiveness. Useful operational measures include time to verified containment, rejected unauthorized attempts, unintended service disruptions, and human approval delay. Report denominators and distinguish simulated tests from live incidents. Faster detection is valuable; fewer incidents closed on unverified assumptions are equally important.

The question I would ask at an architecture review is simple: if the investigation agent were completely wrong, what is the worst production change it could authorize by itself?

If the answer is anything beyond the deliberately pre-authorized response budget, the boundary belongs in the platform, not in a more elaborate prompt.

*Disclosure: AI assisted with researching and drafting this article. The architecture and incident examples are proposed designs, not measured production results.*

About the Author

I write about software architecture, AI, automation, and real-world engineering challenges.

Explore more of my work and technical insights at sanukhan.dev.
