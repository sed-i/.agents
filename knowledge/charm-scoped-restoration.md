# Why event handlers should restore model departure only for artifacts under their responsibility

Event handlers should restore manually-induced model departure only for artifacts that are under their responsibility.

## Problem statement

- Admins sometimes modify the workload on purpose for troubleshooting (e.g. editing a config file via `juju ssh`, stopping a service).
- A reconciler-style handler rebuilds everything on every event, so any unrelated hook silently reverts the admin's change and the troubleshooting window is lost.

## How this requirement helps

- This is the key difference between delta charming and a reconciler: a handler touches only the artifacts it owns, and only when its relevant event fires.
- The charm may be in an "inconsistent state" until a relevant hook fires or the `reconcile` action is run. This gives a convenient troubleshooting window plus a pre-programmed escape hatch (the `reconcile` action).

## Balancing against the reconciler pattern

This is a SHOULD, not a MUST. Per-event handlers have a cost: more code, an event-to-artifact matrix that is easy to get wrong, and races between handlers (e.g. an artifact that depends on the workload being up, which several events can race to create).

Prefer reconciling an artifact on every event (e.g. with `cosl.reconciler.observe_events`) when all of these hold:

- The operation is cheap (a single local HTTP call, a file compare, ...).
- It is idempotent: running it when nothing changed has no visible effect (no restart, no relation-changed on the remote side).
- Manual troubleshooting edits to that artifact are unlikely or unimportant.

Keep per-event (delta) handling for artifacts that are expensive to touch or that admins plausibly edit by hand, such as workload config files and pebble layers: a reconcile on every hook would silently revert the admin's change.

Whatever the choice, the `reconcile` action must still rebuild everything.

Related: `~/.agents/knowledge/charm-delta-charming.md`, `~/.agents/knowledge/charm-reconcile-action.md`

## References

- Holistic vs delta charms: https://canonical.com/juju/docs/ops/latest/explanation/holistic-vs-delta-charms/
