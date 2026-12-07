# Delta-charming

Event handlers that side-effect through Pebble or the Juju controller should be dealt with by "delta-charming": act only on what changed for the triggering event, instead of re-running full reconcile on every event.

## Problem statement

- Every hook-tool invocation (`relation-get`, `relation-set`, etc.) and Pebble call (`replan`, `add_layer`) costs time. Running them unnecessarily on every event leads to long settling times.

## How this helps

- Eliminates long settling times by avoiding unnecessary invocation of hook tools such as `relation-{get,set}`.

## Caveats

- Using delta-charming for some hooks means we need to be careful with unintentional status overwrites from hook to hook. A handler that only handles a delta must not clobber a status set by another handler (e.g. resetting to `active` while another handler's `blocked`/`waiting` still applies).
- The `reconcile` action remains the full "recreate the world" path (see `~/.agents/knowledge/charm-reconcile-action.md`).

## References

- Holistic vs delta charms: https://canonical.com/juju/docs/ops/latest/explanation/holistic-vs-delta-charms/
