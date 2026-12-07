# Why a charm must have a `reconcile` action

A charm must have a `reconcile` action to "recreate the world" at any time.

## Problem statement

Charming is tricky and charm devs make mistakes that admins need to be able to easily recover from. Examples:

- An admin has a unit in error due to a Traceback in `juju debug-log`, and runs `juju resolve --no-retry`, causing model departure.
- A charm dev had an incorrect early return that ended up ignoring a relation-changed event, and the juju admin prefers to avoid re-creating the relation.

## How this requirement helps

- To make sure everything is consistent again (e.g. relation data from a previously skipped relation-changed event is processed), admins need a safe escape hatch to attempt after something went wrong.
- It allows having -- and recovering from -- admin-induced model departure (e.g. manual file modifications via `juju ssh`).

## References

- Holistic vs delta charms: https://canonical.com/juju/docs/ops/latest/explanation/holistic-vs-delta-charms/
