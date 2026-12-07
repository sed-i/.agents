# Why a charm should avoid emitting custom events

Avoid emitting custom events. Custom events are an ops thing, not a juju thing.

## Problem statement

- Custom events are an ops construct; Juju knows nothing about them, so they do not map to anything an admin can see or reason about in the hook sequence.
- They cause code ordering confusion: the handler runs nested inside the emitter, so control flow jumps between the charm and charm libs and the order of side effects is hard to follow.

## How this requirement helps

- The charm can use plain methods to communicate with charm libs (call into the lib, or have the lib expose methods/return values the charm calls), so there is no need for custom events.
- Control flow stays explicit and linear, and is easier to read, test and debug.
