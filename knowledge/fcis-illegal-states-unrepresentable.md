# Why state should be encoded in the type system

Encode state in the type system and make illegal states unrepresentable. Helps with testability, maintainability, and AI-ability.

## Example

The compute step returns an `Outcome`, and apply dispatches on it:

```
type Outcome =
    PushReload
  | PushRestart
  | RestartOnly
  | Noop
```

Each variant is one valid thing the shell may do. Compare with the flag-based alternative:

```
struct Outcome { push: bool, reload: bool, restart: bool }
```

This allows 8 combinations, of which some are meaningless (e.g. `reload` without `push`, or `reload` and `restart` together). Every consumer must know and guard against them.

## Problem statement

- Booleans, optional fields, and stringly-typed values allow combinations that have no valid meaning. Code must defensively check for them, and bugs hide in the unchecked ones.
- The set of valid states is implicit, spread across conditionals and comments.

## How this helps

- Testability: the number of cases to test equals the number of variants, not the product of all flags. Compute tests assert on a single variant value. Exhaustive matching shows which cases are untested.
- Maintainability: adding a variant makes the compiler/type checker flag every place that must handle it. Illegal combinations need no guard code.
- AI-ability: the type is a compact, explicit spec of valid states. An agent (or new reader) can enumerate the possibilities without inferring them from control flow, and type errors give it fast feedback when it gets one wrong.

## Fit with fetch -> compute -> apply

Compute returns such a type; apply is a dumb dispatch over its variants (see `~/.agents/knowledge/fcis-fetch-compute-apply.md`).

## Boolean blindness

Extension of the above: avoid boolean blindness. Use the type system to convey the outcome instead of a bare `bool`.

### Example

```
fn needs_restart(old: Config, new: Config) -> bool
```

The `bool` carries no meaning on its own. The caller must know that `true` means "restart", and nothing stops it from being negated, swapped with another `bool`, or ignored. Compare:

```
type Outcome =
    PushReload
  | PushRestart
  | RestartOnly
  | Noop

fn plan(old: Config, new: Config) -> Outcome
```

Also applies to arguments: `set_mode(true, false)` is unreadable; `set_mode(Mode::Strict, Visibility::Hidden)` is not.

### Problem statement

- A `bool` says that a test passed or failed, not what was learned. The meaning lives in the function name, a comment, or the reader's memory.
- Two `bool`s are interchangeable to the type checker, so swapped arguments or inverted conditions compile fine.
- Predicates like `is_valid() -> bool` throw away why, and callers re-derive the information they need, often differently.
- `Option`/`None`, `-1`, and empty strings used as sentinels have the same problem.

### How this helps

- Testability: tests assert on a named variant (`Outcome::RestartOnly`) rather than `true`/`false`, so failures read as intent.
- Maintainability: a third case later is a new variant, not a second flag. The compiler flags every site that must handle it.
- AI-ability: call sites and signatures are self-describing, so an agent need not open the function body to learn what `true` means.

### Caveat

A `bool` is fine when the question is genuinely binary and the name is the whole meaning (e.g. `is_empty()`). Replace it when the result drives a decision with more than one reason or consequence.
