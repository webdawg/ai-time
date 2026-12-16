# AI Time — Spec 0.1: Relativistic Adoption

## Thesis

**AI Time is relative.** The AI frontier and a business do not experience technological change at the same rate.

As AI—and eventually quantum computing—moves forward, a business may take two years to absorb what the frontier produces in six months.

This is not a claim about physical relativity. It is a model for organizational time dilation: the business is moving through a changing technology landscape while its own decision-making, risk, procurement, compliance, and training systems create drag.

## The base unit

Define the **AI Time ratio** as:

```text
AI Time ratio = business intake time / frontier evolution time
```

The first spec uses:

```text
AI Time ratio = 2 years / 6 months = 4×
```

In practical terms, when the frontier changes by one unit, the business needs four equivalent units of calendar time to understand, approve, integrate, and operationalize that change.

## What it means

1. **The target is moving while the business is evaluating it.** A capability reviewed today may be obsolete, commoditized, or transformed by the time procurement finishes.
2. **Adoption is cumulative, not instantaneous.** The business is not merely learning a tool; it is changing processes, controls, incentives, skills, and accountability.
3. **Acceleration increases the gap.** If frontier evolution speeds up while business intake remains constant, the ratio grows. A 4× ratio can become 8× without the business becoming slower in absolute terms.
4. **The cost is strategic latency.** Delayed adoption means missed productivity, slower decisions, duplicated experiments, and investments made against yesterday's capability set.
5. **The answer is not blind speed.** The goal is to reduce unnecessary organizational drag while preserving safety, security, governance, and judgment.

## A simple model

Let:

- `F(t)` be the capability level of the AI/quantum frontier at time `t`;
- `B(t)` be the capability level the business has safely absorbed;
- `τ` be the business intake delay.

A first approximation is:

```text
B(t) ≈ F(t - τ)
```

With `τ = 2 years`, the business is effectively operating on a two-year-old view of a frontier that has changed substantially in the meantime.

The gap is:

```text
Adoption gap(t) = F(t) - B(t)
```

AI Time exists to measure that gap, explain its causes, and identify ways to shrink it.

## The infrastructure problem: fiber, not phone lines

The adoption gap is often misdiagnosed as a software problem. A business tries to install AI on top of workflows and systems designed for an earlier era, just as installing a modern communications service over old phone lines would preserve the limits of the copper network.

The analogy is:

- **Phone lines:** siloed applications, manual handoffs, batch data, brittle integrations, identity scattered across systems, and approvals that require humans to move information between queues.
- **Fiber:** an AI-native foundation with accessible data, reliable APIs and events, strong identity, observable workflows, policy enforcement, adequate compute, and interfaces designed for both people and agents.
- **AI applications:** the services that run on that foundation.

The strategic mistake is to start with isolated AI features before building the substrate that lets intelligence move through the business. The result is a collection of demos connected to yesterday's infrastructure: impressive locally, slow and expensive at scale.

The principle is therefore:

> **Do not install AI phone lines. When rebuilding the infrastructure, start with fiber.**

This does not mean replacing everything at once or ignoring legacy systems. It means designing the transition layer around the capabilities the next generation requires, so legacy systems become connected endpoints rather than the architecture's permanent center.

## Open questions

- What counts as a meaningful unit of frontier evolution: benchmark, capability, cost, reliability, or business outcome?
- Which parts of intake create the most delay?
- How should the ratio account for safety and governance work that should not be removed?
- Does quantum progress change the frontier directly, or mainly change the kinds of problems AI can address?
- What is the minimum safe adoption loop for a business?
