# Why code should be split into "fetch" -> "compute" -> "apply"

Split code into three parts, run in this order:

1. **Fetch** (imperative shell): read everything needed from the outside world (files, network, databases, clocks, env, hook tools, APIs) into plain data.
2. **Compute** (functional core): a pure function from the fetched data to a description of what to do (desired state, a plan, a list of actions). All the decision-making lives here.
3. **Apply** (imperative shell): execute the computed result against the outside world.

Fetch and apply should be maximally dumb: no branching on business logic, just I/O. Compute should be maximally smart: all the logic, no side effects (no I/O, no mutation of inputs, no reading of clocks or randomness; pass them in as data).

## Problem statement

- Logic interleaved with I/O can only be tested by mocking or standing up the real dependencies. Tests are slow, brittle, and tend to cover only the happy path.
- Interleaved code hides ordering assumptions and makes partial failures hard to reason about: it is unclear which side effects already happened when something fails.

## How this helps

- Testability: compute is a pure function, so tests are plain input -> output assertions with no mocks, fixtures, or setup. Edge cases are cheap to enumerate.
- Dumb shell code has little logic to get wrong, so it needs few or no tests of its own beyond a thin integration check.
- Failures in fetch happen before any side effect. Failures in apply are confined to a computed, inspectable plan.
- The computed result can be logged, diffed, or dry-run without applying it.
