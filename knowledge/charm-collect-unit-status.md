# Why a charm should use "collect unit status"

Use the ops `collect_unit_status` event (`self.on.collect_unit_status`, `event.add_status(...)`) so that unit status has an up-to-date value on every hook.

## Problem statement

- Status set ad hoc inside event handlers goes stale: a handler that returns early, or a hook that does not touch status, leaves the previous hook's status in place.
- With delta-charming, handlers only act on what changed, so no single handler knows the whole picture. Statuses set per handler overwrite each other from hook to hook.

## How this requirement helps

- ops emits `collect_unit_status` at the end of every hook. Handlers add candidate statuses and ops picks the highest-priority one, so the status is recomputed from current state on every hook.
- Status logic lives in one place, independent of which event fired.

## Alternative: centralized status setting in the reconciler

Instead of observing `collect_unit_status`, the reconciler (the single entry point that every hook is routed to) calls one function at its end, which computes the status from current state and sets `self.unit.status`. This is the same "recompute from current state on every hook", without depending on an ops-local virtual event, which makes it easier to move away from ops.

- Keep the state-to-status mapping a pure function (a sum type of "show blocked / waiting / active / keep"), and the setter a thin apply step.
- The reconciler MUST call it on every hook, including hooks that do nothing else, otherwise the status goes stale.
- Unlike `collect_unit_status`, ops does not merge several candidate statuses by priority: there must be exactly one status computation, with the priority between conditions decided in it.
- A hook that never reaches the reconciler (for example an event type the reconciler does not observe) gets no status update.
