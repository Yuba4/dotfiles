---
name: simplify-first
description: Use when designing or reviewing code and systems, choosing between implementation approaches, or when a change introduces a new abstraction, layer, dependency, service, or configuration option. Enforces the simplest design that satisfies the requirements that exist today.
---

# Simplify First

Simplicity is the default. Complexity must be justified by a requirement that exists **now**, not one that might exist later.

## The Core Question

Before writing or accepting any design, answer:

1. What is the simplest thing that satisfies the actual requirement?
2. What does this design add on top of that?
3. Which present-day requirement forces that addition?

If step 3 has no concrete answer, build step 1.

## Escalation Ladder

Start at the top. Move down only when the current rung provably fails.

**Code shape**
```
literal value → local variable → function → module → interface → class hierarchy / framework
```

**State**
```
argument → local variable → struct field → module-level state → global / singleton
```

**Data**
```
in-memory value → file → embedded DB (SQLite) → managed DB → DB + cache → DB + cache + queue
```

**Deployment**
```
single process → single process + worker → few services → many services
```

Skipping rungs is the most common source of permanent complexity: escalating is easy, de-escalating almost never happens.

## Rules

**Solve the problem in front of you.** No hooks, options, or extension points for hypothetical futures. Speculative flexibility is a cost paid every day for a benefit that usually never arrives.

**Rule of three.** Two similar pieces of code stay duplicated. Abstract on the third occurrence, when the real axis of variation is visible. Premature abstraction locks in the wrong axis.

**Prefer deleting to adding.** When a bug or requirement appears, first ask whether removing code fixes it. A design that removes a concept beats one that adds a concept.

**Prefer boring.** Standard library over a dependency, a dependency over a homegrown framework. Add a dependency only when it removes materially more code than it adds.

**Wrong duplication is cheaper than wrong abstraction.** Duplication is visible and local. A wrong abstraction spreads and hides.

**Make the data structure right first.** Complicated logic over a bad data shape is a symptom, not a problem. Fix the shape; the logic collapses.

**Explicit over clever.** No metaprogramming, reflection, or dynamic dispatch where a plain call works. Code is read far more than written.

**Flat over nested.** Guard clauses and early return over nested conditionals. Nesting depth beyond three is a signal to extract or invert.

**Fewer moving parts.** Fewer files, fewer layers, fewer states, fewer configuration knobs, fewer network hops. Every part is a thing that can break and must be understood.

**No configuration for a single caller.** A parameter with one call site and one value is a constant. A "pluggable" system with one plugin is indirection.

**Cut the size of the problem before optimizing the solution.** Narrower requirements beat cleverer code.

## Complexity That Is Justified

Complexity is not the enemy — unjustified complexity is. Accept it when:

- The requirement is real and present (an actual second implementation, an actual regulatory need).
- A measurement demands it (a profiled bottleneck, an observed load level) — never a guess.
- It removes more complexity than it adds (a library that deletes 500 lines of hand-rolled parsing).
- Correctness or safety requires it (a transaction, a lock, a validation boundary).

When accepting it, say so explicitly: what was added, and which requirement forced it.

## Common Anti-Patterns

| Pattern | Simpler default |
| --- | --- |
| Interface with one implementation | Concrete type; extract the interface when the second one arrives |
| Wrapper layer around a library "in case we swap it" | Call the library directly |
| Generic base class / inheritance hierarchy | A function taking parameters, or composition |
| Config file driving code paths | Hard-code the value; make it a constant |
| Cache added "for performance" | Measure first; most reads are fast enough |
| Queue / event bus for in-process work | A direct call |
| Microservice split by layer | One deployable until team or scaling boundaries force a split |
| DTO mirroring every domain type | Use the domain type until the shapes actually diverge |
| Custom abstraction over a well-known standard | Use the standard |
| Manager / Helper / Util class collecting behavior | Put the behavior on the type that owns the data |

## Review Checklist

- Could this be one function instead of several types?
- Could this be a value instead of a parameter?
- What breaks if this layer is deleted? If nothing, delete it.
- How many places must a reader visit to follow one request end to end? Fewer is better.
- Is any of this driven by a requirement nobody has stated?
- Is there a shorter path to the same behavior with the same guarantees?

## How to Report

When a simpler alternative exists, state it as: **the current design, the simpler design, and what the simpler one gives up.** If it gives up nothing that is required today, recommend it directly.
