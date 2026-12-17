---
title: "Introducing ZaakiyJS: A Compiler-First, Signal-Driven TypeScript Framework"
published: true
description: "Why I built ZaakiyJS, how its compiler and native DOM reactivity work, and what its modular architecture, SSR, SEO, and developer tooling offer."
tags:
  - javascript
  - typescript
  - webdev
  - opensource
---

What if a frontend framework could know exactly which part of the DOM needs to change, without asking an entire component to render again?

That question became one of the starting points for **ZaakiyJS** — an independent, open-source TypeScript frontend framework I have been building around compiler-first rendering, fine-grained reactivity, native browser APIs and maintainable application architecture.

I have worked with frontend frameworks, enterprise integrations and applications that need to remain maintainable long after their first release. Framework selection is rarely just about rendering speed. It also affects how we manage state, asynchronous operations, ownership, application boundaries and production troubleshooting.

ZaakiyJS is my exploration of how those concerns can fit together in a single, modular framework.

**Explore the project:**

- [ZaakiyJS website and interactive demo](https://zaakiy-js-home.vercel.app/)
- [Developer documentation](https://zaakiy-js-home.vercel.app/docs/)
- [Compiler playground](https://zaakiy-js-home.vercel.app/playground/)
- [Open-source framework repository](https://github.com/sanukhandev/zaakiyjs)

The name Zaakiy is personal: it comes from my son's last name. The project is part of a wider initiative I call ZaakiyV3RSE.

## 1. The compiler should do more work than the browser

ZaakiyJS uses TypeScript and TSX for declarative UI development, but its rendering model is not a React runtime wrapper.

The compiler analyzes supported TSX constructs, creates an intermediate representation (IR), applies deterministic transformations and emits JavaScript that targets native DOM operations.

```text
TypeScript / TSX
       |
       v
AST and semantic analysis
       |
       v
Versioned intermediate representation
       |
       v
Deterministic optimization
       |
       v
Native DOM bindings + JavaScript / CSS
```

Static elements can be separated from dynamic bindings. Reactive text, attributes, properties, classes and styles can be updated independently.

For supported compiled components, the runtime does not need to create and reconcile a virtual DOM tree on every state change. Instead, it connects reactive reads to the DOM bindings that consume them.

The browser still has to perform layout, painting and other rendering work. Compiling away general-purpose reconciliation is not the same as eliminating those costs. The objective is to avoid unnecessary work before the browser reaches that stage.

## 2. Fine-grained reactivity with signals

ZaakiyJS uses signals as its fundamental reactive primitive. A signal holds a value; a computed value derives state; an effect observes dependencies.

Here is an example using the documented Signals API:

```ts
import {
  signal,
  computed,
  effect,
  batch,
  flushSync,
} from "@zaakiyjs/signals";

const quantity = signal(2);
const unitPrice = signal(25);

const total = computed(
  () => quantity.value * unitPrice.value,
);

const subscription = effect(() => {
  console.log("Order total:", total.value);
});

batch(() => {
  quantity.value = 3;
  unitPrice.value = 30;
});

flushSync(); // Order total: 90
subscription.dispose();
```

The computed value tracks the signals it actually reads. Batching groups writes, and effects are scheduled without forcing developers to manually enumerate dependency arrays.

In a compiled UI, that reactive model can connect directly to the affected text node or DOM property. A change in a product quantity does not inherently require unrelated parts of the page to render again.

The Signals package is independent of the DOM and can also be used for standalone reactive logic once the relevant package is available.

## 3. Ownership and lifecycle are architectural concerns

Reactivity alone does not solve memory management.

Applications accumulate subscriptions, event listeners, requests and cached state as users navigate. If those resources outlive the feature that created them, the result can be stale updates, memory retention and difficult-to-reproduce defects.

ZaakiyJS uses hierarchical ownership scopes to associate reactive bindings and other resources with their lifetimes.

```text
Application owner
  └── Route owner
       └── Feature owner
            └── Component owner
                 ├── Reactive bindings
                 ├── Event listeners
                 └── Owned asynchronous resources
```

When a scope is disposed, resources registered with that owner can be cleaned up together. This does not automatically prevent every possible memory leak; application code must still follow the ownership contracts.

The design also favors SOLID principles and MVVM for complex features:

- **Model:** domain entities, invariants and repository contracts.
- **ViewModel:** reactive state, derived values, actions and validation.
- **View:** declarative TSX and user interaction.
- **Page adapter:** route context, data loading and feature composition.
- **Infrastructure:** HTTP clients, storage and external service implementations.

Simple presentational components do not need their own ViewModel. The goal is separation of concerns where it improves the design, not architecture for its own sake.

## 4. A modular frontend ecosystem

I want teams to assemble the capabilities they need rather than import a large runtime for features they never use.

ZaakiyJS has 24 internal packages covered by its documented packed-consumer validation. The modules span several areas:

| Area | Packages under `@zaakiyjs/` |
| --- | --- |
| Foundation | signals, core, dom, compiler, compat |
| Developer tooling | vite-plugin, cli |
| Application state and navigation | store, forms, router, async |
| Networking | http, proxy |
| Design and UI | styles, ui-primitives, ui, templates, motion, image |
| Rendering and discoverability | ssr, seo |
| Optional integrations | analytics, ads, consent |

These are source package boundaries, not a claim that every package is available on the public npm registry or that every API has completed production certification.

Some capabilities worth highlighting:

- **Brand-driven CSS:** typed brand configuration and utility generation, with native CSS and no required Tailwind runtime.
- **UI and motion:** optional reusable primitives, templates and animation helpers.
- **HTTP and asynchronous operations:** typed request handling, interceptors, resources, tasks, cancellation and stale-result protection.
- **Routing and code loading:** navigation, route adapters and lazy-loading patterns within supported integration contracts.
- **SSR and hydration:** server rendering and browser adoption of existing DOM for supported compiler/runtime paths.
- **Dynamic SEO:** metadata, canonical URLs, structured data, robots and sitemap tooling.
- **Consent-aware integrations:** separate analytics, advertising and consent modules rather than mandatory tracking in the core.
- **Server-only proxy:** upstream API integration with explicit security boundaries, without exposing server secrets to browser bundles.

The [framework documentation](https://github.com/sanukhandev/zaakiyjs/tree/main/docs) explains package contracts and limitations in more detail.

## 5. Server rendering, hydration and SEO

A frontend framework should not make discoverability an afterthought.

For public content, the architecture supports server-rendered markup and SEO metadata without requiring a browser to execute JavaScript just to discover basic page content.

ZaakiyJS includes an SSR and hydration package with optimized attachment paths for supported markup. Its SEO tooling covers metadata and static sitemap generation.

The long-term direction includes broader static, hybrid and on-demand rendering workflows. Those should not be confused with fully certified functionality today: rendering behavior depends on the route, compiler support and integration contracts.

## 6. What does the performance evidence say?

Performance claims should be accompanied by reproducible measurements, not just a small hello-world demo.

The framework's November 26, 2026 integration certificate documents a production SSR/hydration benchmark using a scalar-list workload. The 10,000-row case used 50 measured samples and 10 warmups per case.

| Browser | ZaakiyJS p95 | React p95 | Vue p95 |
| --- | ---: | ---: | ---: |
| Chromium | 22.86 ms | 30.86 ms | 32.00 ms |
| Firefox | 17.00 ms | 19.55 ms | 26.00 ms |
| WebKit | 24.00 ms | 438.00 ms | 40.00 ms |

The same evidence record reports:

- **11.28 KiB gzip** for clean application hydration JavaScript, excluding benchmark instrumentation.
- **62.26 KiB gzip** for combined 10K SSR HTML and full hydration JavaScript.
- **36 of 36** hydration matrix cases passing, with zero initial ZaakiyJS hydration DOM mutations in those cases.
- **1,035 automated tests passing**, one skipped and zero failing in the recorded candidate.

There were misses too. The full benchmark hydration JavaScript was 13.40 KiB gzip against a 12 KiB target, and the CSR application's combined JS/CSS was 8.44 KiB against an 8 KiB target.

These are historical, workload-specific CI measurements, not fresh benchmarks, real-user performance data or a universal ranking of frameworks. React and Vue have different rendering contracts, ecosystems and optimization trade-offs.

Read the [integration certificate and benchmark methodology](https://github.com/sanukhandev/zaakiyjs#main-integration-certificate--2026-11-26), including its limitations and linked CI artifacts.

## 7. AI-assisted development without an AI-dependent runtime

AI-assisted development should help engineers build and review software, not become a hidden runtime requirement.

ZaakiyJS keeps its standard compiler deterministic. Its AI direction treats model-generated suggestions as optional candidates that must pass local validation, tests, performance checks and developer review.

The project also includes an [agentic development skill](https://github.com/sanukhandev/zaakiyjs/tree/main/.agents/skills/zaakiyjs-builder) intended to help coding assistants understand framework-specific conventions, scaffolding, native TSX contracts and application architecture.

The [Antigravity resource page](https://zaakiy-js-home.vercel.app/plugins/antigravity/) introduces the developer tooling direction. AI optimization and broader diagnostics have their own implementation and release gates; they are not required for an ordinary browser application.

## 8. How to explore ZaakiyJS today

Rather than asking developers to trust a framework announcement, I built the project's homepage using ZaakiyJS itself.

It includes a live signal counter, a compiler playground with trusted TSX fixtures, developer documentation, examples and benchmark explanations. The homepage uses static HTML for informational content and compiled native components for interactive sections. It is not a demonstration of full-page SSR hydration.

To run the reference application locally, use Node 22 and pnpm 10.20.0:

```bash
git clone https://github.com/sanukhandev/zaakiyJs-home.git
cd zaakiyJs-home
pnpm install --frozen-lockfile
pnpm dev
```

The repository uses pinned pre-release package tarballs, so this workflow does not depend on the framework's public npm publication.

The framework CLI is designed around `start --project`, with Minimal, Standard and Enterprise starter presets and generators for components, features, ViewModels and other application artifacts. To scaffold a minimal app with the public beta, run:

```bash
npx --yes @zaakiyjs/cli@0.1.0-beta.0 start --project my-app --template minimal --package-manager npm
```

This command pins the beta explicitly because npm’s `latest` tag still points to a placeholder release. The reference application above is an alternative if you’d rather explore an existing project.

## Is ZaakiyJS a replacement for React, Vue or Angular?

Not for every project.

Established frameworks have extensive libraries, experienced developer communities and years of production adoption. Those advantages matter, especially when maintaining large systems with multiple teams.

ZaakiyJS offers a different architectural choice:

| Concern | ZaakiyJS approach |
| --- | --- |
| Rendering | Compiler-generated native DOM bindings |
| State | Fine-grained signals and computed values |
| Lifecycle | Hierarchical resource ownership |
| Architecture | Optional SOLID/MVVM conventions |
| Build tooling | TypeScript, compiler and Vite integration |
| Dependencies | Modular, opt-in package boundaries |

For teams interested in compiler-first rendering, explicit lifetimes and direct control over reactive browser updates, that is a direction worth evaluating.

For business-critical applications today, I would still evaluate ecosystem requirements, browser coverage, accessibility, deployment support and release maturity before adopting it.

## What's next?

The project is MIT-licensed. Its source includes a UAT-certified runtime baseline and a pre-release package ecosystem, with public publication and broader acceptance gates tracked separately.

My immediate focus is developer experience, application-level validation, documentation and making framework behavior easier to inspect and verify. I am particularly interested in feedback from developers building dashboards, content platforms and complex enterprise applications.

Try the [website and playground](https://zaakiy-js-home.vercel.app/), explore the [source code](https://github.com/sanukhandev/zaakiyjs), and share issues, ideas or contributions through GitHub.

What would make you consider using a compiler-first frontend framework in your next project? Smaller runtime output, predictable state management, architecture tooling, or something else entirely?

---

## About the Author

I write about software architecture, AI, automation, and real-world engineering challenges.

Explore more of my work and technical insights at [sanukhan.dev](https://sanukhan.dev).
