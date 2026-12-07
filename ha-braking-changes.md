# What breaks for Home Assistant in the `refactor/legacy-facade` branch

Critical analysis of the callback-interface refactor (`refactor.md` +
`refactor-status.md`, branch tip `7de4b34`) from the perspective of the
Home Assistant homekit integration. Grounded in the branch's CHANGELOG
(`[Unreleased] → Breaking Changes`) and the code diff vs `master`.

Local untracked note — never commit (same rule as `refactor*.md`).

## Grounding: what HA depends on

Per the branch's own research notes (`refactor-status.md`, 2026-11-13):
HA's homekit integration pins `HAP-python==5.2.0` exactly, runs the driver
on HA's own event loop, uses sync fire-and-forget `setter_callback`s with a
resync-on-failure workaround (every failure is `-70402` today, issue #75),
and `type_cameras.py` subclasses `Camera` overriding the author-facing
methods.

**First-order answer: nothing breaks involuntarily.** HA pins the exact
version, so merging/releasing this branch changes nothing for HA until they
bump the pin. All risk concentrates at their next version bump. The legacy
char-level `setter_callback`/`getter_callback` keep working with identical
semantics and threading: sync setters still run inline on the event loop,
coroutine setters are still awaited under the write deadline, and
`set_value()` still never invokes setters (the loop-avoidance HA relies on
is explicitly guaranteed unchanged).

## Deliberate breaking changes vs `master` (CHANGELOG `[Unreleased]`)

| # | Change | HA exposure | Severity |
|---|---|---|---|
| 1 | Two-arg `(value, sender_client_addr)` legacy setter form **deleted** — legacy setters are always called value-only (`_setter_wants_client_addr` removed from `pyhap/characteristic.py`). `Camera.set_data_stream_transport` changed from `(self, value, sender_client_addr=None)` on master to `(self, value, context: CharWriteContext)` on the branch (`pyhap/camera.py:1248`) | Any HA setter/override declaring a literal `sender_client_addr` parameter gets a `TypeError` at call time, answered `-70402`. If `type_cameras.py` overrides `set_data_stream_transport` with the old signature, HDS writes fail | **Hard runtime blocker if present** — grep HA for `sender_client_addr` |
| 2 | Notify chain takes a `HAPConnectionHandle`, not `(ip, port)`: 3rd param of `Accessory.publish`/`Camera.publish`, 2nd of `Characteristic.notify`/`client_update_value`/`client_update_finished`, and `driver.publish`/`async_send_event`/`push_event` (`hap_server.py:86`); `derive_session_key` takes the handle (`accessory_driver.py:1509`) | If HA passes an address tuple, it never equals a handle, and `push_event`'s `connections.get(tuple)` returns `None` → the connection is treated as a stale socket and **unsubscribed**: silent event-delivery loss. HA mostly uses `set_value()`, which is safe | **Silent breakage** — grep HA for `.publish(`, `.notify(`, `client_update_value(` with a positional address, and `derive_session_key` |
| 3 | Legacy grouped setter (`Service.setter_callback` / `Accessory.setter_callback`) now runs **before** per-char setters as a gate and can veto (restore values, notify nobody) instead of running after | Only if HA registers service/accessory-level setters and relies on the old post-order | Behavior change — grep for service/accessory-level `setter_callback` |
| 4 | Direct calls answer optimistically: `driver.set_characteristics` returns plain success and runs the setters as a background job; `driver.get_characteristics`/`get_accessories` return stored values and refresh in a job (`accessory_driver.py:1345,1548`) | Only if HA calls these directly (its tests might). Signatures stay compatible — the new `connection` kwarg is optional | Low |

## Secondary friction (not runtime blockers)

- **DeprecationWarning on every legacy-callback assignment** —
  `setter_callback`/`getter_callback` on `Characteristic`,
  `Service.setter_callback`, `Accessory.setter_callback`, and the
  `configure_char` params (`characteristic.py:389`). Hidden in production
  by Python's default filters, but HA's pytest runs warnings-as-errors, so
  **HA's CI goes red on the bump** until they add a filter or migrate. The
  warning deliberately carries no removal date.
- **Conflict rule**: assigning a delegate *and* a legacy callback on the
  same object raises `ValueError`; reading `char.setter_callback` on a
  delegate-wired char raises. HA uses no delegates today, but it means the
  two interfaces cannot be mixed on one object during a gradual migration.
- **`/accessories` per-characteristic error isolation**: a raising getter
  now answers `-70402` for its characteristic instead of failing the whole
  request (previously one bad getter could break pairing). Wire-behavior
  change on the error path only; strictly an improvement.
- **`HapStatusError` from legacy setters** maps to curated statuses
  (`-70403` busy, `-70407`, `-70409`, `-70410`, `-70411`) instead of
  `-70402` — additive, closes #75 with no signature change.

## What HA gains (the adoption case)

- `await hass.services.async_call(...)` inside an async `on_set`, then
  raise `HapStatusError(-70403)` on failure — controllers get a correct
  refusal instead of HA's current optimistic flip-back.
- Async `on_get` under a request deadline, per-characteristic isolation,
  `-70408` on timeout — slow getters stop stalling HA's loop.
- `ServiceDelegate.on_set(values, ServiceWriteContext)` gate for grouped
  writes (replaces the `{display_name: value}` service setter for
  thermostat/light multi-char writes).
- Connection-handle-keyed per-connection state structurally ends the
  address-reuse bug class (#544, #557); plus `client_connected` /
  `client_verified` lifecycle hooks and per-char `on_subscribe` /
  `on_unsubscribe`.

## Adoption difficulty

| Phase | Work | Effort |
|---|---|---|
| 0 — stay legacy | Nothing at runtime; add a `DeprecationWarning` filter for CI | Trivial |
| 1 — error reporting | Raise `HapStatusError` from existing legacy setters where HA today resyncs | Small, per-characteristic, no signature change |
| 2 — delegates | Move char setters/getters to a `CharacteristicDelegate` (`on_set(value, ctx)` / `on_get(ctx)`); one instance can serve many characteristics, `ctx.characteristic` identifies the target | Mechanical, medium; the value-only call simplifies HA's closures |
| 3 — grouped gate + camera | `ServiceDelegate.on_set` for grouped writes; camera needs nothing unless it touches `set_data_stream_transport` / `sender_client_addr` | Medium / none |

## Verdict

**No hard blocker to upgrading the pinned dependency.** The legacy path is
preserved byte-for-byte for char-level callbacks; wire protocol, pairing,
and the event-loop threading contract are unchanged. The hard blockers are
all in HA's own code at adoption time, and each is mechanical:

1. `sender_client_addr` two-arg setters/overrides (runtime `-70402`) —
   the only true runtime breaker; one grep, then switch those to a
   delegate context.
2. Address tuples passed into the notify/publish chain or
   `derive_session_key` (silent event loss) — drop the optional argument or
   pass a handle.
3. Warnings-as-errors in HA's CI on the bump — add a filter now, migrate
   later.
4. Changed grouped-setter ordering and optimistic direct-call returns, if
   HA uses them.

Process recommendation before pushing: the deprecation-timeline decision
is still open (`refactor-todo.md` item 4, maintainer's call). Since HA pins
exactly and treats warnings as errors in CI, ship the release with a
concrete migration guide (the "Migration notes for integrators" section of
`refactor.md` is already written for exactly HA's case) — otherwise the
bump turns into a red-CI surprise instead of a smooth upgrade.
