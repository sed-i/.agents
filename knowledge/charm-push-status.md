# Why expensive results should be persisted as "push status"

Result of expensive calculations should be persisted. Expensive status calculations (e.g. those involving hook tools or pebble operations) should be persisted as "push status" instead of recalculated as "pull status".

## Problem statement

- "Collect unit status" runs unconditionally at the end of every hook.
- A "pull status" is recalculated inside the `collect_unit_status` handler on every hook. If that calculation calls hook tools (`relation-get`, `config-get`, ...) or pebble operations, every hook pays for it, whether or not anything relevant changed.

## Definition

A "push status" is a status that is persisted to `StoredState`. Event handlers that act on a relevant change calculate it and push it into stored state. The `collect_unit_status` handler only reads the stored value and calls `event.add_status(...)`.

## Caveat: upgrades

Stored state is lost across charm upgrades. The charm must recalculate push statuses on `upgrade-charm` (or another event that is part of the upgrade sequence), otherwise the status is missing or stale after an upgrade.

## How this requirement helps

- Expensive work runs only when its inputs change, not on every hook.
- Unconditional status collection stays cheap.
