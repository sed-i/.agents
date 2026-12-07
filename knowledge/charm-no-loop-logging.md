# Why a charm should not log from within (nested) loops

Do not log from within (nested) loops.

## Problem statement

- Every log call from a charm goes through the `juju-log` hook tool, which takes about 5ms per call.
- Logging inside a loop, especially a nested one, multiplies the call count by the iteration count and quickly adds up to seconds of delay per hook.

## How this requirement helps

- A charm shouldn't log more than ~200 times per hook. At ~5ms per call, that keeps `juju-log` delays under 1 second.
- Log once before or after the loop with a summary (e.g. a count or a joined list) instead of once per iteration.
