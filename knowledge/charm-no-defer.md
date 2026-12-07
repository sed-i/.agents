# Why a charm should not defer events

Do not defer events. Event deferral is an ops thing, not a juju thing.

## Problem statement

1. Deferral isn't a Juju concept. On upgrade all deferred events are lost, and the upgrade sequence emits no relation events, so the logic those events would have run is silently dropped.
2. Events are most relevant when emitted. A deferred event is re-emitted at the next hook, in the worst case `update-status` (anywhere from ~10s to 1h), so processing is delayed non-deterministically.
3. If the charm depends on `update-status` anyway, the logic can live there instead, with the same effect.
4. `defer()` encourages inter-event flow control, which breaks on upgrade.
5. A deferred event is always the first to run on the next charm re-init, so no new logic can run between `defer()` and the re-emit.
6. A `defer()` pattern can put the charm in error state: "two objects claiming to be X have been created".

## How this requirement helps

- Handlers act on the event when it fires, or are re-triggered by the event that makes the precondition true, rather than by an ops-only replay mechanism.
- Behavior does not depend on ops-internal deferred event storage, which is lost on upgrade.

## References

- Deprecate event deferral (ops maintainers decided not to deprecate `defer()`, but the problems above remain): https://github.com/canonical/operator/issues/966
- Holistic vs delta charms (suggests considering the reconciler pattern when `defer` spreads across a charm): https://canonical.com/juju/docs/ops/latest/explanation/holistic-vs-delta-charms/
