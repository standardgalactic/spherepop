# Spherepop

[Beyond Parentheses](https://standardgalactic.github.io/spherepop/textbook/beyond-parentheses.pdf)

* [Replacing Parentheses with Spherepop Calculus](https://standardgalactic.github.io/spherepop/textbook/)

[Circle Laboratory](https://standardgalactic.github.io/spherepop/experiments/circles/) — *Interactive Experiments*

[An Introduction to Spherepop](https://standardgalactic.github.io/spherepop/an_introduction_to_spherepop.pdf)


[Duplication and Universality in the Circle Calculus](https://standardgalactic.github.io/spherepop/experiments/combinators/essay/duplication-and-universality.pdf)

An exploration of how duplication takes Spherepop from a terminating circle calculus to universal computation, with formal proofs, executable experiments, and an explicit account of the remaining proof obligations.

[Averaging and Correcting](https://standardgalactic.github.io/spherepop/averaging_and_correcting.pdf)

[Curriculum Overview](https://standardgalactic.github.io/spherepop/curriculum-overview.pdf) — *In Progress*

A beginner curriculum in five subjects: forty-five short illustrated books with stories, experiments and puzzles. Each one teaches how to check, correct and explain your work.

[Choose the Next Pop](experiments/circles/) — an interactive companion to the introduction: select reductions, substitute symbols, compose images, and compare evaluation orders.

[Spherepop Theory](https://standardgalactic.github.io/spherepop/dynamics/spherepop.pdf)

[Formal Logic](textbook/README.md)

[Recursive Containment and Deferred Closure](https://standardgalactic.github.io/spherepop/dynamics/spherepop_scope_dynamics.pdf)

* [Cognitive Topology](https://standardgalactic.github.io/spherepop/dynamics/Cognitive_Topology.pdf) — *Notes*

* [The Geometry of Nested Mental Bubbles](https://standardgalactic.github.io/spherepop/dynamics/) — *Audio Overview*

[Geometry, Cognition, and the Transparency of Computation](https://standardgalactic.github.io/spherepop/admissibility/spherepop-monograph.pdf)

* [The Geometry of Computation](https://standardgalactic.github.io/spherepop/admissibility/The_Geometry_of_Computation.pdf) — *Notes*

* [How Nested Bubbles Fix Flat Math](https://standardgalactic.github.io/spherepop/admissibility/) — *Audio Overview*

---
[Music](https://standardgalactic.github.io/spherepop/music/)

[Implementation in C](compiler/README.md)

[spherepop-kernel](https://github.com/standardgalactic/spherepop-kernel)

An executable reduction language in Go for the circle calculus, with independently checkable traces. It is a separate repository from the `spherepop-kernel/` directory here; see [Implementations](#implementations).

---

[History as Identity](https://standardgalactic.github.io/spherepop/History%20as%20Identity.pdf)

[Structured Irreversibility](https://standardgalactic.github.io/spherepop/Structured%20Irreversibility.pdf)

**Spherepop is an event-driven, visual and formal framework for building meaning, computation, and structure through irreversible actions.**

Instead of starting from *sets, states, or representations*, Spherepop starts from **events**: things that happen once, change what is possible next, and leave an auditable history behind.

At its core, Spherepop replaces static foundations with a **constructive, history-based mereology** (part–whole relations built over time).

![](scope-intro.gif)

Play the [Spellpop mini-game](https://standardgalactic.github.io/spherepop/spellpop.html)

[Spherepop Game Engine](https://standardgalactic.github.io/spherepop/game-engine.html) — *Playable Demo*

[Same State, Different History](https://standardgalactic.github.io/spherepop/history-comparator.html) — *Interactive Comparator*

---

## What Spherepop Is

Spherepop is simultaneously:

- a **formal calculus** for event-sourced structure,
- a **visual programming model** based on nested scopes ("bubbles"),
- and a **foundational alternative** to set-theoretic thinking.

Meaning, identity, and computation arise from *what has been done*, not from timeless axioms.

![](stack-explode.gif)

---

## Core Ideas (Short Version)

### 1. Events before objects
Nothing exists by assumption. Objects, relations, and identities exist **only if introduced by events**.

### 2. Part–whole instead of membership
Spherepop replaces set membership (`∈`) with a **time-indexed part-of relation**, built incrementally from events.

### 3. Four primitive events, nothing else
All structure arises from a replayable log of irreversible operations built from exactly four primitives:

- **Pop** — commit to a specific option, removing it from what remains possible
- **Refuse** — document that an option is inadmissible, *without* removing it from what remains possible
- **Bind** — couple two elements as dependent, without identifying them
- **Collapse** — observe the history under a chosen rule, projecting it onto that rule's quotient space

Everything else — Sphere, Merge, Choice, Link, Unlink, Nest, SetMeta — is derived: each is a fixed composition of the four above, not an independent primitive. Merge, for instance, is nothing more than a Collapse of a Bind under a rule that identifies its two ends.

Two independently-generated histories can also be combined structurally via **Meld**, the free monoidal composition of histories — but this is a fact about how the history monoid composes, not a fifth primitive. Ordinary concurrency is already expressible through Bind alone.

Existence is historical, not axiomatic.

### 4. Identity is historical
Two things are the same if they have the same event history.
There is no notion of identity independent of construction.

### 5. No classical paradoxes
Russell-style paradoxes cannot arise because Spherepop has:

- no global membership relation,
- no unrestricted comprehension,
- no predicate-generated objects.

If something exists, you can point to the event that made it.

### 6. Scales with reality, not hypotheticals
Spherepop replaces power sets and hypothetical infinity with **linear event logs**.
Complexity grows with *what actually happens*, not with what could have happened.

---

## Spherepop as a Visual Language

Spherepop also exists as an **interactive visual system**.

- Expressions are drawn as **nested bubbles** (scopes).
- Each bubble represents a local context or subexpression.
- **Popping a bubble** explicitly evaluates that scope.
- Computation proceeds by deliberate traversal, not automation.

This makes scope, order of evaluation, and dependency *visible*.

---

## Why This Matters

Spherepop is motivated by a simple observation:

> Real systems—cognitive, computational, social—are not defined by states.
> They are defined by **irreversible history**.

By making commitment, exclusion, coupling, and observation explicit, Spherepop provides:

- a clearer model of computation,
- a more faithful account of agency,
- and a foundation aligned with how real systems evolve.

---

## Implementations

The four-primitive event model of [SPEC.md](SPEC.md) has four implementations in this repository that are held to the same fixtures: a Rust reference kernel in [`spherepop-kernel/`](spherepop-kernel/), an independent Go module in [`spherepop-go/`](spherepop-go/), a C port under [`compiler/`](compiler/README.md), and a Python runner in [`experiments/flat/`](experiments/flat/). They exchange replayable worlds in the canonical SPHIST/1 wire format ([`experiments/flat/HISTORY-WIRE-V1.md`](experiments/flat/HISTORY-WIRE-V1.md)), and each one decodes the envelope, replays it from a fresh state and checks the same digest.

The repository [standardgalactic/spherepop-kernel](https://github.com/standardgalactic/spherepop-kernel) is a separate project, and it should not be confused with the `spherepop-kernel/` directory here, which is the Rust implementation above. It is an executable reduction language in Go for the circle calculus: SK-style combinators extended with brackets and a scope constructor, where the permission to contract a term depends on the chain of brackets around it. It keeps three things apart. A term is an immutable, hash-consed structural object. A reduction step is the application of an explicit rule that a checker can verify without running the reducer. A host, such as a game entity, is only one place a reduction can run. Every run can emit a trace with a SHA-256 hash chain, and traces, scheduler logs and effect logs are replayed by an independent Python verifier that shares no code with the Go packages, against a shared conformance corpus of valid, malformed, truncated and deliberately mutated records. The command line needs no engine, graphics or network, and its host boundary, made of typed effect requests, a schema, an authorizer and an append-only disposition log, lets a game propose effects without the language depending on the game.

That repository is explicit about what is proved. Confluence is proved for every permission structure under the settled absorption and scope modes, in which both boundary rules fire only on arguments that contain no steps, and a bounded search of tens of millions of parallel-reduction pairs agrees with the proof. The `safe` scope mode, the default `u` absorption mode and the unrestricted scope rule used in the essays are outside that theorem, and its `notes/claim-status.md` lists every claim with the evidence behind it and every open obligation.

## Learn More

- [The History of Spherepop](https://standardgalactic.github.io/spherepop/The%20History%20of%20Spherepop.pdf)

- [Operational Mereology via Event-Sourced Semantics](https://standardgalactic.github.io/spherepop/Operational%20Mereology.pdf)

- [The Joy of Spherepop](https://standardgalactic.github.io/spherepop/Joy-of-Spherepop.pdf)

- [The Architecture of Meaning](architecture-of-meaning/README.md)

- [Platform Dynamics](analysis/README.md)

- **Demos and visuals:**
  See the animations and screenshots in this repository for interactive examples of nested scopes, popping, and collapse.

---

# ░▒▓ SPHEREPOP AT A GLANCE ▓▒░

```
Traditional                 Spherepop
─────────────────────────────────────────────────────
State                  →    History
Context Γ              →    Ordered Event History H
Assignment             →    Constructive Event
Mutation               →    Monotone Growth
Delete                 →    Refuse
Equality               →    Collapse
Substitution           →    Historical Substitution
Function               →    History Transformer
Type                   →    Refusal Structure
Proof                  →    Replayable History
Compilation            →    History Construction
Verification           →    Deterministic Replay
Concurrency            →    Bind-Coupled Proposal Streams
                             (Meld: structural composition
                              of independent histories)
```

## The Four Primitive Operations

```
            ○ Pop
             │
             ▼
        Choose History
             │
      ┌──────┴──────┐
      ▼             ▼
 Refuse ✕      Bind ○──────► Dependency
      │             │
      └──────┬──────┘
             ▼
       Collapse ◎────► Observed Quotient
                        (identification / Merge is the
                         special case where the rule
                         quotients bound elements together)
```

Meld — the structural, monoidal composition of two independent histories — sits outside this diagram: it combines logs rather than transforming one, and is not required to derive concurrency, which already follows from Bind.

## Historical Type Theory

```
Traditional

Γ ⊢ t : A

Static assumptions
        │
        ▼
Type checking


Spherepop

H ⊢ t : A

Historical replay
        │
        ▼
Admissible continuation
        │
        ▼
Extended history
```

## Types are Refusal Structures

```
Candidate Continuation

        │
        ▼

   ┌──────────────┐
   │ Refusal Type │
   └──────────────┘

      │     │     │
      │     │     │
      ▼     ▼     ▼

   Admit  Defer  Refuse
     │              │
     ▼              ▼

 Continue      Stop History
```

## Historical Identity

```
History A ─────────────┐
                       │
                       ▼
                  Collapse
                       ▲
                       │
History B ─────────────┘

Equality is discovered,
not assumed.
```

## The Kernel

```
Parse
  │
  ▼
Elaborate
  │
  ▼
Replay
  │
  ▼
Normalize
  │
  ▼
Verify
  │
  ▼
Commit
```

---

```
Programs  = Histories

Types     = Refusal Structures

Proofs    = Replayable Histories

Functions = History Transformers

Computation = Admissible Growth

Truth = Verified Construction
```

> **Spherepop:** *Computation is not the transformation of state, but the irreversible growth of an admissible history.*
