# Why a charm should address scaling of units

Charm code must define what happens when units are added (`juju add-unit`, `juju scale-application`) and removed.

## Problem statement

- `juju add-unit` is always available to the operator. A charm that never considered it runs the same logic on every unit: duplicate writes to the workload, racing writes to application relation data (only the leader may write it), conflicting cluster membership, or a half-working extra unit that reports `active`.
- Scaling support (peer relations, per-unit config, leader election, data rebalancing, scale-down cleanup) is a large feature. In early development it is not built yet, and silently pretending it works is worse than saying so.

## Early-stage boilerplate

Until scaling is designed and implemented, put every non-leader unit in `BlockedStatus`, and make non-leader units skip reconcile logic that side-effects through Pebble or the Juju controller. Use "collect unit status" so the status is recomputed on every hook:

```python
def _on_collect_unit_status(self, event: ops.CollectStatusEvent):
    if not self.unit.is_leader():
        event.add_status(
            ops.BlockedStatus("Scaling not supported: only the leader unit is active")
        )
        return
    ...  # normal status collection
```

and in handlers / `reconcile`:

```python
if not self.unit.is_leader():
    return
```

Remove the boilerplate (or replace it with real scaling logic) once the charm supports multiple units.

## How this requirement helps

- Operators who scale the application get an explicit, visible signal instead of undefined behavior.
- Leadership changes are handled by hooks (`leader-elected`, `update-status`), so the active unit follows the leader without extra code.
- Each new unit still has to be considered deliberately when scaling support is actually designed.
