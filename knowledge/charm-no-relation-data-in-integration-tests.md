# Why integration tests should not fetch or assert on relation data

Integration tests must not fetch or assert on relation data. Cover it in unit tests.

## Problem statement

- Reading a databag from an integration test (`relation-get` through `juju exec`, `juju show-unit`, `juju status --relations` plus parsing) is a whitebox test: it asserts on how two charms talk to each other, not on what the deployment does.
- It couples the test to the schema and to hook-tool plumbing: key names, JSON-encoded values, bookkeeping keys that a charm lib adds, the order in which the two sides write. Those change with lib versions, and the test breaks while the deployment still works.
- It is also slow and flaky: relation data settles asynchronously, so the test needs polling loops around hook tools, on top of the deployment time.
- It often duplicates what a unit test says better. Scenario (`ops.testing`) lets a unit test set the remote side's data, run any event, and assert on the exact local databag, in milliseconds and with no deployment.

## How this requirement helps

- Unit tests own the contract of the relation data: what is published, under which conditions, and how it follows config and relation changes. Run the event, assert on the local app data.
- Integration tests own the behavior that only a real deployment can show: the related charm goes active, and it works against what it was given. Assert on outcomes that a user can see:
  - an action's result (e.g. a `shell`/`list` action that lists the buckets, users or tables the provider has);
  - the workload answering (an HTTP check, a client call);
  - the requirer's data landing in the provider (e.g. the requirer's object ends up in the provider's bucket).
- If an integration test seems to need relation data, ask what the data is for, and assert on that instead. If the data itself is what is worth asserting, move the check to a unit test; if the unit test has no way to express it (a remote side that cannot be simulated), that is a gap in the unit test, not a reason for a whitebox integration test.

## Example

Instead of reading the `bucket` key that a provider published and comparing it with the one the requirer asked for, check that the requirer is active and that its data is in that bucket of the provider. Cover "the published `bucket` is the requested one, unless the config option says otherwise" in a unit test with a simulated remote app.
