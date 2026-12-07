# Why relation data writes and pebble layers must be deep-sorted

Relation data writes and pebble layer configs must be deep-sorted to avoid unnecessary relation-changed events or pebble restarts.

## Problem statement

- Juju fires `relation-changed` on the remote side whenever the written relation data differs. Values are compared as strings, so a JSON-serialized dict/list with a different key or element order is a "change" even if semantically identical.
- Pebble `replan` restarts a service when its layer differs. A layer built from unordered sources (sets, dict iteration order, unsorted lists such as endpoints or env vars) can differ run to run with identical meaning.
- Result: flapping. Spurious `relation-changed` hooks on peers, which may re-write their own data and cascade, and needless workload restarts.

## How this requirement helps

- Identical logical state always serializes to identical bytes, so no-op reconciles produce no relation-changed events and no restarts.
- "Deep" matters: sort nested dict keys and order-insensitive lists at every level (e.g. `json.dumps(..., sort_keys=True)` plus sorting list elements), not just the top level.
