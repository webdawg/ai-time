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

## The human infrastructure problem: fiber, not phone lines

The core bottleneck is not initially the software infrastructure. It is the **human infrastructure of the business**.

A business of 5,000–6,000 people has a finite capacity to notice, understand, discuss, validate, teach, approve, and apply change. If six months of AI news takes that organization two years to consume, then the collective business is operating at a 4× delay relative to the frontier.

The analogy is:

- **Phone lines:** information travels slowly through existing organizational paths—meetings, presentations, email, training, policy review, budgets, and management layers.
- **Fiber:** the organization can rapidly distribute context, build shared understanding, test implications, and route useful knowledge to the people who can act on it.
- **AI adoption:** not merely installing a tool, but collectively metabolizing what the tool changes.

The strategic problem is therefore one of **collective cognition and attention bandwidth**. The news arrives continuously, but the business can only consume it through human processes. By the time the organization understands one wave, the frontier has moved several waves ahead.

The principle is:

> **Do not install phone lines for knowledge. Start with fiber for collective understanding.**

The goal is not to force 5,000 people to read everything. It is to create a system that compresses signal, builds shared mental models, identifies which roles are affected, and turns relevant discoveries into safe experiments and decisions.

Technology infrastructure still matters, but it is downstream of this human intake problem. The first question is not “Can we deploy the model?” It is “Can the organization consume and coordinate around what the model makes possible?”

## Open questions

- What counts as a meaningful unit of frontier evolution: benchmark, capability, cost, reliability, or business outcome?
- Which parts of intake create the most delay?
- How should the ratio account for safety and governance work that should not be removed?
- Does quantum progress change the frontier directly, or mainly change the kinds of problems AI can address?
- What is the minimum safe adoption loop for a business?
