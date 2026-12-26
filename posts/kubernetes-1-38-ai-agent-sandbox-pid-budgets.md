---
title: "Kubernetes 1.38: Why AI Agent Sandboxes Need a PID Budget"
published: false
description: "Design process limits for agent sandboxes and CI runners, understand Kubernetes 1.38 alpha PID controls, and test node-level capacity safely."
tags:
  - kubernetes
  - devops
  - ai
  - architecture
---

A coding agent starts a compiler, a browser and a test runner. Each of those tools starts more processes or threads. The agent has a CPU limit and a memory limit, but neither tells you how many tasks it can create.

Now imagine dozens of these sandboxes sharing a worker node with infrastructure services. A failure to create another thread could prevent a perfectly healthy service from doing its job. Restarting the agent may temporarily clear the symptom without addressing the resource policy that allowed it.

Process capacity deserves its own budget.

On December 23, 2026, the Kubernetes project [published a technical explanation of per-Pod PID limits](https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/), an alpha capability introduced in Kubernetes 1.38 on [December 16](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/). The interesting architectural change is not that Kubernetes can limit processes for the first time. It is that workload authors can now express different ceilings within the same node policy.

## Why CPU and memory budgets are insufficient

CPU limits constrain execution time; memory limits constrain memory consumption. Neither is an explicit limit on the number of Linux tasks a workload can create.

For a browser-based agent, counting the number of commands it runs is particularly misleading. A single command can start a tree of child processes, and multithreaded tools consume task capacity too. The Linux PID controller counts tasks, including threads, rather than just the process groups a developer might see in a simplified process listing.

A sandbox can therefore have acceptable CPU and memory usage while approaching its process ceiling. The first visible failure might be a test runner that cannot launch a subprocess, rather than a CPU throttling alert.

The design implication is that process capacity belongs beside memory, CPU, storage and execution time in the sandbox's resource envelope.

## What actually changes in Kubernetes 1.38

Historically, the kubelet has been able to enforce a common per-Pod ceiling through its node configuration. That is useful, but a node running a lightweight automation worker and a thread-heavy build service must accommodate both with the same default.

The new alpha API accepts a Pod-specific ceiling at the path spec.resources.limits.pids. Think of it as a way to tighten the existing node policy for a particular workload.

For a node with a positive kubelet PID ceiling, the effective budget is the smaller of that ceiling and the requested Pod value. A Pod cannot use this field to grant itself more capacity than its node permits.

Here is an illustrative policy calculation, not a measured cluster configuration:

| Workload | Node ceiling | Pod ceiling | Effective ceiling |
| --- | ---: | ---: | ---: |
| Small automation worker | 2,048 | 256 | 256 |
| Browser test sandbox | 2,048 | 768 | 768 |
| Infrastructure service | 2,048 | Not specified | 2,048 |
| Oversized request | 2,048 | 4,096 | 2,048 |

The numbers are examples, not recommended defaults. All containers in a Pod consume its common allowance. A sidecar, therefore, is part of the same calculation as the primary worker.

The new field expresses a maximum, not a reservation. It does not make the scheduler allocate PID capacity the way it allocates CPU or memory requests. This distinction matters more than the syntax.

## A Pod budget is not a node capacity plan

Consider a hypothetical dedicated worker node with a usable workload task budget of 12,000 after allowing for operating system services, Kubernetes components and an operational safety margin.

Suppose a platform allows 20 browser sandboxes, each with a ceiling of 768. Their combined ceilings total 15,360. That is already above the assumed usable budget, before accounting for other Pods.

Every individual sandbox may obey its limit and the node may still run out of task capacity.

The platform needs a separate admission or concurrency policy. For example, with 2,000 tasks reserved for other workloads inside that illustrative 12,000 budget, a conservative maximum is 13 browser sandboxes: 13 × 768 = 9,984. A fourteenth would exceed the remaining 10,000.

This is deliberately a worst-case arithmetic model, not a Kubernetes scheduling guarantee. Real capacity depends on kernel and cgroup constraints, infrastructure demand and workload behavior. If you choose to overcommit, make the risk explicit and measure it.

I would start with a dedicated node pool for execution-heavy workloads and an orchestrator that limits concurrent runs. A queue is preferable to accepting more work than the pool can safely execute.

## Choose a budget from the workload, not the model

An agent's model size does not determine the number of local tasks its tools create. A small model can invoke a large build; a large model can perform a text-only task.

Classify execution environments by their toolchain instead:

- Text processing and simple API calls.
- Compilation and package installation.
- Browser automation and end-to-end tests.
- Parallel test suites or multi-language builds.

Measure the maximum concurrent task count during startup, normal work, cleanup and error handling. Include sidecars and the short-lived processes required by probes or shutdown hooks.

Suppose a representative browser workload peaks at 430 tasks. A ceiling of 512 leaves 82 tasks of headroom; a ceiling of 768 leaves 338. Neither is automatically correct. The smaller value offers stronger containment but could reject legitimate bursts. The larger value accommodates variability but reduces safe node concurrency.

The right answer depends on the distribution of peaks and the acceptable failure rate. Re-run measurements when the browser, compiler or test runner changes.

## Observe exhaustion before it becomes an incident

The Linux cgroup v2 PID controller exposes the current task count, configured ceiling and limit-hit events. A platform collector can read these signals from the appropriate Pod cgroup and associate them with the workload identity.

I would monitor three distinct conditions:

- A Pod approaching its effective ceiling for a sustained period.
- An increase in PID limit-hit events, correlated with tool failures.
- Declining node-wide PID headroom, even when individual Pods appear healthy.

Avoid assuming a requested limit in the manifest is the enacted limit. The node may enforce a smaller ceiling. In the alpha implementation, Kubernetes does not expose the enacted PID value through the Pod resource status, so verify the actual cgroup configuration.

Also avoid using an automatic restart as the only response. If a workload repeatedly reaches its ceiling, restarting it can create another burst of process creation. Bound retries, capture diagnostic evidence and classify whether the task is too large for its execution class or the toolchain is leaking resources.

## Treat the alpha feature as an experiment

The [official PID limiting documentation](https://kubernetes.io/docs/concepts/policy/pid-limiting/) and [configuration guide](https://kubernetes.io/docs/tasks/configure-pod-container/assign-pod-pid-limit/) identify important prerequisites and restrictions.

For a platform evaluation, check that the feature is enabled on both the API server and kubelet, that eligible workers use Linux with cgroup v2, and that Pod cgroups are actually enabled. In particular, disabling Pod-level cgroups can leave a Pod admitted without the intended enforcement.

The alpha API also lacks namespace LimitRange support for this resource and does not support changing its value through in-place resize. A platform policy must supply its own validation and a replacement strategy for changing budgets.

Before any rollout, use an isolated test cluster and a bounded workload generator. Verify that normal builds succeed, that the effective ceiling matches policy, that a workload hitting its ceiling fails predictably, and that a neighboring service remains healthy. Test aggregate pressure and feature-gate rollback separately. Do not run uncontrolled process-exhaustion experiments on shared infrastructure.

These are proposed acceptance tests, not results from a live cluster.

## The boundary of the protection

A PID ceiling is a resource containment mechanism. It does not prevent unauthorized network access, credential exposure, filesystem access or excessive API spending. It also does not guarantee that a shared node remains healthy under aggregate load.

For untrusted agent execution, combine it with an appropriate isolation runtime, restricted identities, network policy, storage limits and bounded execution time. Keep the control plane that accepts jobs separate from the workers that execute them.

The practical lesson from Kubernetes 1.38 is that the resource budget of an AI agent should describe what its tools can consume, not merely what its model can generate.

A sandbox is only as predictable as the limits the execution environment actually enforces.

## References

- [Kubernetes 1.38 release announcement, December 16, 2026](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)
- [Per-Pod PID limits in alpha, December 23, 2026](https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/)
- [Process ID limits and reservations](https://kubernetes.io/docs/concepts/policy/pid-limiting/)
- [Assign a PID limit to a Pod](https://kubernetes.io/docs/tasks/configure-pod-container/assign-pod-pid-limit/)

*AI assisted with research and drafting this article.*

---

## About the Author

I write about software architecture, AI, automation, and real-world engineering challenges.

Explore more of my work and technical insights at [sanukhan.dev](https://sanukhan.dev/).
