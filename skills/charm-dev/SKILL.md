---
name: charm-dev
description: Developing Juju charms.
---

# Requirements

## A charm must have a `reconcile` action to "recreate the world" at any time

Every charm MUST expose a `reconcile` action that re-runs the full reconcile logic and rebuilds all workload/config/relation-derived state from scratch, regardless of which event (if any) triggered it.

Rationale and examples: `~/.agents/knowledge/charm-reconcile-action.md`

## Event handlers that side-effect through Pebble or the Juju controller should be "delta-charming"

Handlers that act on Pebble or the Juju controller SHOULD only act on what changed for the triggering event, avoiding unnecessary hook tool calls such as `relation-{get,set}`. Beware of status overwrites from hook to hook.

Rationale and caveats: `~/.agents/knowledge/charm-delta-charming.md`

## Relation data writes and pebble layer configs must be deep-sorted

Relation data writes and pebble layer configs MUST be deep-sorted (nested keys and order-insensitive lists) to avoid unnecessary relation-changed events or pebble restarts.

Rationale and examples: `~/.agents/knowledge/charm-deep-sorted-writes.md`

## Use flaplint as part of static checks in CI

Run flaplint as part of the static checks in CI.

## Compute unit status in one place, on every hook

Unit status MUST have an up-to-date value on every hook. It MAY be computed with the `collect_unit_status` event. An alternative is a centralized status setting in the reconciler: one function that computes and sets the status, called at the end of every hook.

Rationale, caveats and the alternative: `~/.agents/knowledge/charm-collect-unit-status.md`

## Result of expensive calculations should be persisted

Expensive status calculations (e.g. involving hook tools or pebble operations) SHOULD be persisted as "push status" in `StoredState` instead of recalculated as "pull status" in "collect unit status", which runs unconditionally. The charm MUST recalculate push statuses on `upgrade-charm` (or another event in the upgrade sequence), because stored state is lost across upgrades.

Rationale and caveats: `~/.agents/knowledge/charm-push-status.md`

## Event handlers should restore manually-induced model departure only for artifacts under their responsibility

Handlers SHOULD restore only the artifacts they own, and only when their relevant event fires. This allows manually-induced model departure for troubleshooting; the charm may stay in an "inconsistent state" until a relevant hook fires or the `reconcile` action is run.

Balance this against the simplicity and performance of the reconciler pattern: for cheap, idempotent artifacts (e.g. creating a bucket), reconciling on every event is acceptable.

Rationale, caveats and when to deviate: `~/.agents/knowledge/charm-scoped-restoration.md`

## Do not log from within (nested) loops

A `juju-log` call takes about 5ms. A charm SHOULD NOT log more than ~200 times per hook, to keep `juju-log` delays under 1 second.

Rationale and caveats: `~/.agents/knowledge/charm-no-loop-logging.md`

## Do not defer events

Charms MUST NOT call `event.defer()`. Event deferral is an ops thing, not a juju thing.

Rationale and caveats: `~/.agents/knowledge/charm-no-defer.md`

## Avoid emitting custom events

Charms SHOULD avoid emitting custom events. They are an ops thing, not a juju thing, and cause code ordering confusion. Use methods to communicate with charm libs instead.

Rationale and caveats: `~/.agents/knowledge/charm-no-custom-events.md`

## Charm code must address scaling of units

Charm code MUST address what happens when units are added or removed. In early stages of development, add boilerplate that puts every non-leader unit in `BlockedStatus` (and makes it skip side-effecting reconcile logic) until scaling is properly supported.

Rationale and boilerplate: `~/.agents/knowledge/charm-scaling.md`

## Integration tests must not fetch or assert on relation data

Integration tests MUST NOT fetch or assert on relation data (`relation-get`, `juju show-unit`, `juju exec` on relation hook tools, ...). That is a whitebox test. Cover relation data in unit tests; in integration tests assert on observable behavior: an action's result, the workload serving, the related charm going active and using what it was given.

Rationale and examples: `~/.agents/knowledge/charm-no-relation-data-in-integration-tests.md`
