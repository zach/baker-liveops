# 0005: Limit what reading a received layer may cost, apart from the game's own data

**Status:** built on baker-dev main after 0.10.0, not yet released: `ConfigOptions::received`,
a `ParseLimits` that every read of received text honors, checks on any thread included. Its
defaults are 16,384 new names, 2^20 nodes and 2^16 nodes from macros. Once a release carries
it, the client's own capped read below can go.

## The need

A host that checks or pushes text it received (`check_layer_text`, a `LayerChecker`'s
`check_text`, `push_layer_text`) needs to bound what reading that text may cost: the new
names it may add (`max_new_symbols`), the nodes it may build (`max_nodes`) and what its
macros may expand to (`max_macro_nodes`). The host sets these limits for received text,
without lowering them for the game's own data.

Measured at Baker 0.10.0. Each limit was set on `cfg.session().limits` before anything was
pushed, and each read was given text past that limit, with fresh names for every read:

| Limit, and text past it              | `check_layer_text` | `LayerChecker::check_text` | `push_layer_text` | `read_string` |
|--------------------------------------|--------------------|----------------------------|-------------------|---------------|
| `max_new_symbols` 100, 300 new names | passes             | passes                     | refused           | refused       |
| `max_nodes` 1,000, 5,000 nodes       | passes             | passes                     | refused           | refused       |
| `max_macro_nodes` 1,000, 10,000 from macros | passes      | passes                     | refused           | refused       |

`read_string` ran on a copy of `read_session()` with the same limit. When the limits were set
after a base layer had been pushed, a later `push_layer_text` of 300 new names under a
cap of 100 also passed.

The result is that the two checks, which are the reads a host runs on untrusted text,
honor none of the limits. The push honors them only if they were set before the game's own
data was read, which means they cap that data as well. The documented advice to "set it far
lower for text you do not trust" does not reach any of the reads that take such text.

## Why

This applies to overlays applied throughout a session, to mods, and to anything a console
or a server sends.
- Symbols live until the program ends, so each such read can keep names for good.
- A small text can expand to millions of nodes through nested macros, and a check builds
  them all before any policy looks at the result.

The game's own data legitimately needs the defaults. A received layer needs perhaps a few
thousand names and nodes. So with one set of limits for both, either the limits are useless
for received text or they break the game's data.

## Constraints

- The host sets the limits once for every received layer: on `LayerOptions`, on `LayerPolicy`,
  or as a Config option for received text. `LayerChecker` checks honor them too, including
  when they run off the Config's thread.
- A read that stays within the limits costs nothing extra.
- A read that goes past a limit is refused and changes nothing, under a policy or without
  one. It is located the way it is today (`ErrorCode::Limit`).
- When a read is refused, the names it already added are at most the cap.

## Today

This integration reads each verified overlay once before checking it. It uses `read_string`
with all three limits on a copy of `read_session()`, with text only and includes refused.
The check then finds the names already interned. That costs one extra parse of each
overlay, about 0.1 ms for 10 KB, off the Config's thread.

## Not included

This note contains no code, identifiers, structure or documentation from TARGET, and
nothing confidential.
