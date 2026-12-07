# Callback interface refactor — status & handoff

Working notes for the callback interface refactor. Read together with
`refactor.md` (the full design, local only) — **this file supersedes parts of
it, see "Superseded decisions" below.** A continuation session should read
both files, then the "Next up" list, before touching code.

Repo: `ikalchev/HAP-python`, working on local branches only (all PRs closed,
remote branches deleted at maintainer's request on 2026-11-13). Related GitHub
artifacts that survive: issue #75 (HAP error from callbacks — partially done),
issue #558 (media worker segfaults on Python 3.15/macOS — environment bug,
tracked there, NOT part of this work). Closed PRs #559/#562/#560/#561/#563
carry useful write-ups in their descriptions; the maintainer reviewed #562
and #563 inline (see "Maintainer feedback" below).

## Locked design decisions

- **Delegates**: `CharacteristicDelegate` (`on_get`, `on_set`, `on_subscribe`,
  `on_unsubscribe`) and `ServiceDelegate` (grouped
  `on_set(values: Mapping[Characteristic, Any], context: ServiceWriteContext)`),
  noop async base classes in `pyhap/delegates.py`. One instance may serve many
  characteristics/services; the context identifies the target. `values` stays
  an `on_set` parameter (parallel to the char-level `value` param), not a
  context field.
- **Async by design**: delegate methods are coroutine functions; the driver
  awaits every call under `context.deadline`. No sync/async inference.
- **Contexts**: frozen dataclasses in `pyhap/context.py` (module name kept —
  one home for all contexts, owner decision 2026-11-14): `Context`
  (`client_addr`, `client_uuid`, `connection`, `deadline` — base renamed from
  `CharContext`, it is not char-specific anymore), `CharReadContext`
  (+`characteristic`), `CharWriteContext` (+`characteristic`, non-optional —
  the old `None`-for-grouped wart is gone, +`is_admin`), and
  `ServiceWriteContext` (+`service`, +`is_admin`) for the grouped gate.
  `CharReadContext` and `CharWriteContext` are independent siblings (subclass
  widening was an invalid override); both write contexts are `Context`
  siblings too, each with its own target field (`characteristic` vs
  `service`). Accessory-level delegate/context: **deferred** unless an
  embedder asks (service-level gate covers the real grouped-write cases;
  legacy `Accessory.setter_callback` keeps working unchanged).
- **Connection handle**: `pyhap/connection.py`, `HAPConnectionHandle`.
  Public interface is `client_addr` only; equality/hash by `(client_addr,
  internal generation)` so a reused address never compares equal. Phased
  migration of driver internals to the handle is documented in its docstring
  (camera session ownership first, remaining per-client state later).
- **Errors**: `pyhap/errors.py`, `HapStatusError(status)` with a curated set
  (`-70402, -70403, -70407, -70409, -70410, -70411`); anything else raises
  `ValueError` at construction. Reserved codes belong to the driver.
- **Write pipeline (agreed, not yet implemented)**: validate → store values
  with **notify deferred** → gate hooks (service `on_set`, may veto via
  `HapStatusError`: restore previous values, notify nobody, skip per-char
  hooks) → per-char `on_set` in request order (async awaited concurrently
  under the deadline) → notify successes → per-char statuses.
- **Legacy compatibility**: the legacy pipelines keep today's semantics
  byte-for-byte; legacy attributes keep working. Details of *how* the legacy
  path is preserved internally are being simplified (see feedback below).
- **Parked**: driver-level listener registry (observer-only draft in
  `refactor.md`); phase-2 re-keying of driver state by the handle.
- **CHANGELOG**: deliberately untouched until the design lands (maintainer
  request).
- **Examples**: `accessories/busy_lock.py` demonstrates the error protocol
  (busy lock refusing with RESOURCE_BUSY + offline sensor). A delegate-based
  example comes once dispatch lands.

## Superseded decisions (latest maintainer feedback, 2026-11-13)

The #563 approach of *validated at assignment* is rejected:

1. **`_wire_delegate` validation machinery is overkill.** Delegates get type
   hints; misuse dies at runtime. No registration-time checks, no
   overridden-hooks recording, no TypeErrors for sync overrides.
2. **No deprecation-warning home in the current design** — the legacy
   property setters were the only candidate, and that's not enough
   justification. Deprecation strategy is an open question.
3. **Legacy callback properties questioned**: why build property
   getters/setters for `setter_callback`/`getter_callback` at all when the
   intent is to deprecate them? Revert to plain slots unless a concrete need
   (deprecation warning) appears.

RESOLVED (maintainer, 2026-11-13): CONFLICT = error. Either a delegate or
the legacy callbacks, never both, in both directions: assigning one to a
characteristic/service that has the other raises `ValueError` (a conflict
would be SILENT at dispatch - unlike a malformed delegate, which fails
loudly at runtime - so assignment is the only place it can be caught).
`None`/`del` clears one side, then the other can be assigned. Implemented
on the facade branch: `delegate`, `setter_callback`, `getter_callback` on
`Characteristic` and `delegate`, `setter_callback` on `Service` are
properties again, each line with a job (conflict check + storage;
deleters for `patch.object` teardown).

RESOLVED (maintainer, 2026-11-13): DEPRECATION = Python warning facility,
but it ships WITH DISPATCH + CAMERA MIGRATION, not before. Rationale:
warning before the replacement works sends users away from a working
interface, and pyhap's own camera code is the heaviest legacy user - it
would trip the warning from inside the library. Plan: plain
`DeprecationWarning` via `warnings.warn(..., stacklevel=2)` in the legacy
property setters, firing once per non-None assignment; hidden in
production apps by default, visible in embedder test CIs (the target
audience). No warning code exists yet - it lands with the gate pipeline
release. `Accessory.setter_callback` gets the warning too (no conflict
possible; it has no delegate counterpart).

RE-CONFIRMED (owner, 2026-11-14): deprecation-warning timing stays "with
  dispatch + camera migration" (no earlier firing); tests migrate to the new
  API per phase, but legacy-semantics tests stay for as long as the legacy
  path exists (they are the byte-for-byte compatibility contract);
  `pyhap/context.py` keeps its name (all contexts in one module —
  `char_context.py` would misname it with `ServiceWriteContext` landing);
  base renamed `CharContext` → `Context`; `CharWriteContext.characteristic`
  made non-optional; grouped writes get `ServiceWriteContext` (`service` +
  `is_admin`); accessory-level delegate deferred. Landed as `78a80a1` on
  `refactor/legacy-facade` (all checks green, ty 402 = pre-change tip
  baseline, docs `-W` clean).

RESOLVED (maintainer, 2026-11-13): the base `on_get` RAISES
`NotImplementedError`. Dispatch calls `on_get` unconditionally for
delegate-backed reads, so no introspection is ever needed and an
override returning `None` is always a real answer (null value). A
delegate takes over the reads of its characteristics: one wired to a
readable characteristic without an `on_get` fails its reads
(`NotImplementedError` answers -70402 via the generic mapping). `on_set`,
`on_subscribe`, `on_unsubscribe` keep noop defaults (no ambiguity there).
Alternative rejected: catching `NotImplementedError` in dispatch to fall
back to the stored value - it would turn the exception into a magic
protocol signal and mask genuine NotImplementedError from user code.

## Branch state (local only, NOT pushed)

All stacked on `dev` (412b899). Verify with `git log --oneline dev..refactor/legacy-facade`.

| Branch | Contents | State |
|---|---|---|
| `refactor/callback-api` (09c4c3a) | `pyhap/errors.py`, `pyhap/connection.py`, `pyhap/context.py`, `pyhap/delegates.py` + `tests/test_{errors,connection,context,delegates}.py` + `docs/source/api/{errors,connection,context,delegates}.rst` | reviewed by maintainer: address-None documented, `generation` hidden, `Char*Context` rename, CHANGELOG dropped — all applied |
| `refactor/hap-status-error` (df8cde0) | write path answers `HapStatusError` at all 3 callback levels; tests; `advanced/async.rst` protocol section; no CHANGELOG | done, closes #75 for setters |
| `refactor/getter-error-isolation` (e64d6e5) | read path answers status; `/accessories` per-char isolation (was whole-request failure); `accessories/busy_lock.py` example; `intro/examples.rst` | done |
| `refactor/legacy-facade` (7de4b34) | `delegate` + legacy callbacks as properties with the conflict `ValueError`; `configure_char(delegate=instance)`; base `on_get` raises; `Context` base rename + `ServiceWriteContext`; **delegate write dispatch: gates + `on_set` + veto/restore + contexts wired through**; **camera migration** (see task 4); **lifecycle hooks + subscribe dispatch** (see task 5); **delegate read dispatch** (see task 6); **legacy-callback deprecation warning + camera getter migration + CHANGELOG** (see task 7); **handle re-keying phase 2** (see task 8) | done — the full callback interface dispatches delegates: writes, reads and subscriptions; camera stack fully delegate-based (reads too); legacy callbacks deprecated; per-connection state keyed by the handle, address-boundary guards gone |

Do not re-push/reopen PRs until the maintainer says so; work locally on
`refactor/legacy-facade` (and its stacked parents).

## Next up (in order)

1. ~~**Simplify the facade branch**~~ DONE (ded6dcb): `_wire_delegate`
   deleted; `delegate` is a plain slotted attribute typed
   `CharacteristicDelegate | None` on both `Characteristic` and
   `Service`; legacy callbacks reverted to plain slots (no properties,
   no deleters); `configure_char(delegate=...)` takes an instance only
   (class auto-instantiation dropped — maintainer: "why can the delegate
   be a class? use the base"; a class assigned is runtime-dead misuse);
   delegates.rst rewritten; validation tests dropped, storage/coexist
   tests kept. All checks green, ty identical to pre-facade baseline.
2. ~~**Maintainer discussion**~~ DONE: all three former open questions
   resolved (see RESOLVED entries above).
3. ~~**Gate pipeline**~~ DONE (`f291e22`): delegate write dispatch in
   `accessory_driver.py`. Owner decisions (2026-11-14): NO adapter — branch
   per registration (a request without delegates executes exactly today's
   code; the delegate stage is separate methods); gate veto scope = the
   vetoing service only; failed `on_set` (curated, other, timeout) =
   restore previous value + notify nobody; gate stays ASYNC-BY-DESIGN
   (owner re-confirmed after discussion — a sync gate would need its own
   dispatch branch, lose the deadline, and kill the HA await-then-veto
   use case; syncness is unchangeable after release). Review polish
   applied on top before committing: the request identity threads through
   the stage as ONE base `Context` built by `_request_context()` at the
   entry points (leaf `CharWriteContext`/`ServiceWriteContext` built at
   the gates/chars; `_async_*` prefix dropped from private methods —
   public `async_*` twins keep the HA convention; `_settle_applied_write`
   inlined into `_finish_task_write`; NO `add_done_callback` chaining and
   NO group task for char coros — the per-char `asyncio.wait` granularity
   is load-bearing for per-char `-70408`/restore, and linear awaits keep
   cancellation and the response lifecycle free). Implementation shape:
   `_run_characteristic_writes` collects `_DelegateWrite`s into
   `_DelegateWork` (gate values by service, per-char entries) and stores
   delegate-char values up front (`Characteristic._store_client_value`);
   `_async_dispatch_delegates` runs gates concurrently (veto via
   `_veto_writes`), then `on_set`/gated-legacy writes concurrently under
   the request-wide deadline, then `_async_wait_pending` (extracted core
   of the legacy finisher; `_ConnectionWrites` passed as OBJECT — alive is
   read at settle time, capturing it by value re-breaks the late-response
   drop). A gated service's LEGACY chars are applied after its gate
   (`_apply_legacy_in_stage`) so the gate covers the whole group; legacy
   chars of ungated services are byte-identical. Connection handles:
   `HAPServerProtocol.connection_made` mints one via
   `driver._next_connection_generation()`, handler passes it to the
   write path; direct calls mint a no-connection handle + `deadline=inf`
   and answer optimistically. Contexts now reach user code (tests cover
   value/char/service/client_addr/client_uuid/connection/is_admin/
   deadline). `set_characteristics`/`_set_characteristics_for_controller`
   grew a `connection` kwarg. 19 new tests in
   `tests/test_delegate_dispatch.py`; docs updated (delegates.rst rollout
   + mixed-interface rule, async.rst "Delegate writes" pipeline section,
   overview.rst write paragraph, ServiceDelegate/`on_set` docstrings).
   Deprecation warning still NOT added — it ships with camera migration
   (next task). Reads and subscribe hooks still legacy.
4. ~~**Camera migration**~~ DONE: camera/multi-tier/WebRTC setters run
   through delegates + contexts (every internal `setter_callback` wiring
   is gone, including the classic stream management, recording, motion
   zones, global operating mode and the persisted HKSV3 chars — one
   private `_CameraDelegate` per camera serves them all through a
   per-characteristic handler registry); `_setter_wants_client_addr`
   magic-param detection deleted from `characteristic.py` — legacy setters
   are always called with the value alone now (owner decision 2026-11-14:
   delete entirely, a deliberate break documented in async.rst);
   multi-tier/WebRTC `_set_*` methods take `(value, connection, deadline)`
   from the write context instead of self-computing `_deadline()` (deleted);
   `StreamSession.client_addr` field replaced by
   `connection: HAPConnectionHandle` (a `client_addr` property keeps the
   address readable); `_owned`/`_no_room` compare handles, so a connection
   that reuses a closed one's address cannot control its sessions;
   `client_disconnected(client_addr)` keeps ending by address as the
   phase-1 guard. Classic RTP sessions stay identity-free (owner decision
   2026-11-14). `set_data_stream_transport` takes the `CharWriteContext`.
   Camera delegates implement `on_get` returning the stored value, so the
   later async-read task cannot break camera reads. Tests: `client_write`
   helper in `tests/conftest.py` (store + `on_set` + notify / restore,
   falls back to `client_update_value` for legacy chars), memoized
   `connection_of(addr)` for stable test identities, new
   `test_ownership_of_a_reused_address`. Docs: async.rst (legacy setter
   value-only + camera-stack paragraph), delegates.rst rollout note,
   media/camera.rst session-ownership bullet, tutorial. All checks green
   (1756 passed, ruff clean, ty 402 = baseline, docs `-W` clean).
5. ~~**Lifecycle hooks**~~ DONE (`e5b7810`): `client_connected(client_addr)` /
   `client_verified(client_addr, client_uuid)` as async overridable `Accessory`
   methods (owner decision 2026-11-15: PLAIN ARGS per refactor.md, mirroring
   `client_disconnected`; not context/handle-based); `Bridge` fans out to
   bridged accessories with per-accessory isolation like `client_disconnected`.
   Driver schedules them via `add_job(_run_isolated_hook, method, args, ...)`
   — the hook is CALLED INSIDE the runner (lazy creation), otherwise a queued
   job that never runs leaves a never-awaited coroutine warning. Dispatch
   points: `HAPServerProtocol.connection_made` → `driver.client_connected`;
   `HAPServerHandler._pair_verify_two` (after `client_uuid` is set) →
   `driver.client_verified`. `on_subscribe`/`on_unsubscribe`: isolated
   background job (owner decision: never awaited in-request, context has
   `deadline=inf`), TRANSITION-ONLY (deduped: re-subscribing an already
   subscribed controller runs nothing), dispatched from `_notify` (which now
   takes client_uuid + connection, threaded through the write path) and, for
   the close path, from `connection_lost` — which grew optional
   `connection`/`client_uuid` params (owner decision: extend `connection_lost`,
   hap_protocol passes its handle + the handler's uuid; a legacy caller gets a
   minted handle carrying the address and uuid None). Stale-socket auto-unsub
   in `async_send_event` deliberately dispatches NOTHING: by then the
   connection is out of `connections`, so `connection_lost` already ran and
   cleaned the topics. HDS connections do not fire `client_connected` (main
   HAP server only, phase-1 scope). Tests: `tests/test_lifecycle.py` (8),
   6 subscription tests in `test_delegate_dispatch.py` (`_write_chars` grew
   an `ev` param). Docs: async.rst (hook bullets + "Delegate subscriptions"
   section), delegates.rst rollout note, docstring updates in delegates.py.
6. ~~**Async read path**~~ DONE (`e4ffb05`): uniform async-ness for getters — `GET /characteristics` and `/accessories` await `on_get` via the `response.task` mechanism under the request deadline; timeout `-70408`, `HapStatusError`/failure per char, `/accessories` failure = char listed without a value (getter-isolation precedent). Owner decisions (2026-11-16, all precedent-backed): (1) **on_get answers are STORED** on the characteristic like a legacy getter's `get_value()` does (camera `on_get` returns the stored value, so nothing changes there), but subscribers are NOT told — a read is not a change; `_always_null` chars and `None` answers stay null. (2) **Direct calls answer optimistically + schedule**: `get_characteristics`/`get_accessories` answer the stored values at once and run the reads as a job without a deadline (mirror of the direct write path); the job is scheduled as a bound method + args (`add_job(self._read_delegate_values, reads, ctx, answer)`), NOT a pre-created coroutine — otherwise sync tests on a never-run loop would hit coroutine-never-awaited warnings. (3) **to_HAP value cache skips delegate-backed chars**, like getter-backed ones — load-bearing: the async `/accessories` patch would otherwise mutate the cached dict. (4) Read deadline = `RESPONSE_TIMEOUT`, write-response read-back wins over `on_get`. Implementation shape: `_collect_characteristic_reads` (the old `get_characteristics` loop; legacy getters inline, byte-identical; delegate chars answer stored value + collect a `_DelegateRead(rep, char, delegate)`); `_get_characteristics_for_controller` / `_get_accessories_for_controller` return dict or Awaitable (branch per registration, no adapter — a request without delegates executes exactly today's code); `_read_delegate_values` runs the reads concurrently (`asyncio.wait`, per-char `-70408`, `_retrieve_late_result` for cancelled late tasks), `_finish_read` validates/stores then hands to one of three `answer` callbacks (`_answer_char_read`: value+SUCCESS or status+pop; `_answer_accessory_read`: value or pop, no status key — the accessories list has none; module-level `_ignore_read_answer` for direct background refresh). Handler: `handle_get_characteristics`/`handle_accessories` got the `_set_characteristics` shape (`_fill_*_response` + `_get_*_body` task coroutine; 200-vs-207 decided after the await). `/accessories` reads are collected by walking the built reps (aid+iid → rep map) against the accessory tree (`[bridge, *bridge.accessories]`), skipping unpublished chars. `_request_context.client_addr` widened to `| None` (direct reads have no controller). Cancellation on connection close rides the existing `response.task` cancel in `HAPServerProtocol.close()`. Tests: 13 read tests in `test_delegate_dispatch.py` (context fields, timeout, `HapStatusError`, failure, sync `on_get` TypeError path, null answer, validation/coercion, mixed legacy+delegate, write-response precedence, direct-call scheduling, accessories success/failure/bridge/direct), 3 handler tests (`test_hap_handler.py`: task body 200, timeout 207, accessories task), 1 cache test (`test_characteristic.py`). 18 new tests total, 1788 passed, ruff clean, ty 405 = baseline, docs `-W` clean. Note: `test_slow_hook_answers_error_not_timeout` flaked once in a combined run (media timing, issue #558 category), rerun passed twice.
7. ~~**Deprecation warning + CHANGELOG**~~ DONE (`77ccd82`): assigning a legacy callback — `setter_callback`/`getter_callback` on `Characteristic`, `setter_callback` on `Service` and on `Accessory`, the `configure_char` params — warns plain `DeprecationWarning` naming the assigning USER line (verified: all four surfaces point at the caller, including `configure_char`, which warns itself with `stacklevel=3` via `Characteristic._assign_legacy_callback` and bypasses the property so no double warning; property setters route through the same private method — one home for conflict check + warn + store). Prerequisites done first: the last two legacy getter wirings in the camera (`StreamingStatus`, `StatusActive`) migrated to `_CameraDelegate` read handlers (`wire_get`/`_wire_get`, per-char `get_handlers`, default = stored value), so pyhap never trips its own warning (asserted by `test_camera_wiring_is_delegate_based` under `simplefilter("error")`). `Accessory.setter_callback` became a property (storage `_setter_callback`, no conflict check — no delegate counterpart). `get_value()` on the migrated chars now answers the stored value (documented task-6 semantics — `get_value` is legacy-getter-only); the one test asserting sync derivation after a local `set_value` (`test_sensor_follows_camera_active_set_without_write`) was migrated to asserting the delegate's `on_get` derives it — the intended new-style contract. Repo pytest config ignores the message so the legacy-semantics tests stay output-clean; dedicated tests assert the warning (incl. `warning.filename == __file__`). Property-conversion fallout fixed: `MagicMock` assignments no longer narrow the attribute type for ty, so tests keep a typed local (`acc_setter = MagicMock()`) — 2 sites. CHANGELOG `[Unreleased]` now describes the whole stack (Added/Changed/Deprecated/Fixed/Breaking). All checks green: 1793 passed (1788 + 5 new), ruff clean, ty 405 = baseline, docs `-W` clean.
8. ~~**Handle re-keying phase 2**~~ DONE (`7de4b34`): the driver's per-controller state is keyed by `HAPConnectionHandle` — `topics`, `prepared_writes`, `_write_responses` and `http_server.connections` — and the address-boundary guards are deleted (`_ConnectionWrites` + `_pending_connection_writes` + the `alive` checks and `writes` params through the delegate stage, the deferred `call_soon(_write_responses.pop)` in `connection_lost`, the identity check in `HAPServerProtocol.close`). The leak-free deletion (owner decision 2026-11-17, after rejecting both a plain delete, which leaks one unreachable dict entry per late answer, and keeping the flag re-keyed): `_store_write_response` keeps a read-back response only of a still-open connection — `AccessoryDriver._is_open(handle)` = a virtual direct-call handle OR one in `http_server.connections` — so a late answer is dropped at the source, never stored. Direct calls (`set_characteristics`/`get_characteristics`/`prepare`, and a `HAPServerHandler` without its protocol's connection) act as a **memoized virtual connection of their client address** (`_connection_of`: one `addr → handle` dict, `_next_connection_generation` shared with real connections), so direct prepare→write, write→read-back and ev-subscribe→notify-skip pair up across calls (owner decision, documented in `connection.py`, `api/connection.rst` and async.rst "Connections, not addresses"). The notify chain carries the connection, not the address: `Characteristic.notify/client_update_value/client_update_finished`, `Accessory.publish`, `Camera.publish`, `driver.publish`/`async_send_event`, `push_event` — the writer is skipped by handle, so a reuser of its address is neither skipped another's events nor sent its own. `derive_session_key` takes the connection (public signature change, camera passes `context.connection`); `_local_address` and `StreamController`'s `_stream_address_for` follow. Tests migrated to handle identities (`_live_connection`/`_close_connection` in test_accessory_driver simulate a protocol-registered connection; drop-semantics tests close it like `close()` does), incl. `test_write_response_without_client_not_kept` which now asserts the PAIRING semantics (a no-address direct write is read back without an address) instead of the old "not kept". Camera `client_disconnected` stays ending by address (lifecycle method compat, owner phase-1 scope decision; docstring reworded - "conservative guard of the address-keyed phase" framing is gone). 1793 passed, ruff clean, ty 405 = tip baseline (identical error set to pre-change; `min(pending, key=pending.get)` → `__getitem__` because the new `prepared_writes` annotation types it), docs `-W` clean.
9. **Later**: delegate-based example accessory, deprecation-timeline decision — both moved to `refactor-todo.md`, together with the driver-split and naming follow-ups from the 2026-11-17 cleanup review.

## Environment / how to work here

- Interpreter: `venv/bin/python` (Python 3.15.2, Homebrew). Testing skill:
  `.skills/pyhap-testing/SKILL.md` — full pytest, then
  `ruff check`/`ruff format --check` on
  `pyhap tests benchmarks scripts/gen_hap_types.py`, then `ty check .`.
- ty baseline: dev = 396 diagnostics; the stack sits at 405 (tip `e5b7810`;
  402 + 3x `import-not-found` in `tests/test_lifecycle.py`: pytest x2,
  chacha20poly1305_reuseable x1 — the same environmental category as the
  pre-existing pytest/zeroconf/chacha ones); the only acceptable delta is
  the environmental categories (`import-not-found` for third-party test
  deps like pytest/zeroconf/chacha20poly1305_reuseable,
  `dynamic-function-decorator-return` from `@pytest.mark.parametrize` in
  test files). Fix anything new in library code; for intentional-negative
  tests use repo-style `# ty: ignore[<code>]` comments.
- Docs build (must be warning-free):
  `cd docs && ../venv/bin/python -m sphinx -W -q -b html source build/html`.
  `docs/source/api/index.rst` globs, new api pages are picked up
  automatically; RST titles need over/underline as long as the title.
- **Pushing is blocked over SSH** in this sandbox. Use:
  `printf '#!/bin/sh\ngh auth token\n' > /tmp/gh-askpass.sh && chmod +x /tmp/gh-askpass.sh`
  then `GIT_ASKPASS=/tmp/gh-askpass.sh git push https://github.com/ikalchev/HAP-python.git <branch>:refs/heads/<branch>`.
  (`gh` is authenticated as `ikalchev`. "failed to store" credential-lock
  noise is harmless.)
- The pytest-asyncio `asyncio_default_fixture_loop_scope` deprecation warning
  appearing/disappearing is an environment artifact (tied to pycache state,
  appears when a new test file exists) — not a test-content problem.
- Media worker subprocess segfaults (macOS "Python crashed" reports) are
  issue #558 — a Python 3.15 stdlib kqueue problem in the test environment;
  do not chase them here. Occasional single-test flakes with a rerun pass
  have been observed; verify with a rerun.
- `refactor.md` and `refactor-status.md` are **local untracked notes** —
  never commit them (maintainer decided the design lives in PR descriptions
  and eventually Sphinx docs).

## Progress log

- 2026-11-17 (strip deleters + runtime awaitable checks, follow-up to the cleanup review): removed the `@*.deleter`s of `delegate`/`setter_callback`/`getter_callback` on `Characteristic` and `Service` — `= None` was the only clear path used anywhere, and `delegates.rst` no longer documents `del` — and dropped the `inspect.isawaitable` guards in the `dispatch_*` methods: a non-coroutine delegate method now fails at `await` with a plain `TypeError`, mapped to -70402 like any other failure (the sync-misuse tests still pass; the type hints are the contract). Checks: 1795 passed, 3 skipped, ruff clean, ty unchanged, docs `-W` clean.
- 2026-11-17 (cleanup review P0+P1, on top of `7de4b34`): the driver no longer calls `char.delegate.on_*` / `service.delegate.on_set` directly — dispatch goes through `Characteristic.dispatch_get` / `dispatch_set` / `subscription_hook` and `Service.dispatch_set`, which build the leaf context via new `CharReadContext.of` / `CharWriteContext.of` / `ServiceWriteContext.of` classmethods (the `dispatch_*` names are deliberate: `on_*` on the model objects would create a second overridable hook point shadowing the delegate). The legacy grouped setter of an accessory moved to `Accessory._dispatch_legacy_setter` (`_close_unsupported_coroutine` moved with it). The triplicated `asyncio.wait`/cancel/timeout boilerplate and exception-to-status mapping collapsed into driver helpers `_await_calls` (with an `on_cancel` settle hook preserving the cancelled-write semantics) and `_outcome_of`; a delegate method raising at call time (sync misuse) now answers -70402 per char/service/read instead of escaping the request task — regression tests `test_on_set_raising_at_call_time_answers_70402`, `test_on_get_raising_at_call_time_answers_70402`, `test_gate_raising_at_call_time_refuses_70402`. Facade introspection centralized in `Characteristic._legacy` / `Service._legacy`. Per-request state bundled into `_WriteRequest` (context + pre-checks + writes) and `_ReadRequest` (reads + context); `_DelegateRead.delegate` dropped. Logging: generic delegate failures now log via `logger.error(..., exc_info=outcome.error)` instead of `logger.exception` (same message; one test updated to match). Checks: 1795 passed, 3 skipped, ruff clean, ty = 2 pre-existing config warnings only, docs `-W` clean. `refactor-todo.md` lists the remaining follow-ups (driver split, naming, example accessory, deprecation timeline). `refactor.md` marked superseded by this file at the top.
- 2026-11-17 (handle re-keying phase 2, task 8): owner decisions via questionnaire —
  (1) the `alive` flag subsystem is DELETED, with the leak prevented at the source
  (owner first flagged the leak of a plain delete as unacceptable, then confirmed
  the live-store check): `_store_write_response` keeps a read-back response only
  of a still-open connection (`_is_open`: virtual direct-call handle or one in
  `http_server.connections`), so a late answer is never stored at all;
  (2) direct calls use memoized virtual handles per client address
  (`_connection_of`), so prepare→write, write→read-back and subscribe→skip pair
  up across separate direct calls — documented in `connection.py`'s docstring,
  `api/connection.rst` and a new async.rst section "Connections, not addresses";
  (3) session scope = re-keying only, the delegate example accessory goes to a
  follow-up session. Gotchas found: a test-constructed `HAPServerProtocol` must
  get `driver.http_server.connections` (not a local `{}`) or `_is_open` drops its
  stores; ty cannot narrow `HAP_REPR_*` dict keys away from a keyword parameter,
  so `_controller_write`'s test helper types its `connection` param `Any`. The
  notify-chain rename (`sender_client_addr` → the handle) is breaking and in the
  CHANGELOG. Committed as `7de4b34` on `refactor/legacy-facade`. NEXT: the
  delegate-based example accessory (then the deprecation-timeline decision, which
  stays the maintainer's). Check `git log --oneline refactor/legacy-facade` first
  (tip `7de4b34`).
- 2026-11-16 (deprecation warning + CHANGELOG, task 7): owner decisions via
  questionnaire — scope = warning + CHANGELOG only (re-keying phase 2 and the
  delegate example deferred to a follow-up session); camera getters = migrate
  to `on_get` (recommended option). No legacy callback wiring remains anywhere
  in `pyhap` — grep-verifiable via the no-warning construction test. The
  deprecation message deliberately does NOT promise a removal date ("deprecated,
  use a CharacteristicDelegate/ServiceDelegate instead") — the removal timeline
  stays an open maintainer decision. `configure_char`'s legacy params warn about
  the CALLER (stacklevel=3 from the shared private assign method), not about
  `pyhap/service.py` internals. Committed as `77ccd82` on `refactor/legacy-facade`.
  NEXT: task 8 — handle re-keying phase 2 (driver internals by
  `HAPConnectionHandle`: `topics`, `prepared_writes`, `_write_responses`,
  `_pending_connection_writes`, `http_server.connections`; then delete the
  address-boundary guards), then the delegate-based example accessory. Check
  `git log --oneline refactor/legacy-facade` first (tip `77ccd82`).
- 2026-11-16 (async read path, task 6): owner decisions taken first (all four
  precedent-backed, see the task-6 entry) — on_get answers stored without
  notify; direct calls optimistic + background job; to_HAP value cache skips
  delegate chars; write responses win over on_get. Reads are the LAST legacy
  piece of the driver read path — every read/write/subscription now
  dispatches delegates when present. All checks green: 1788 passed (1770
  before + 18 new), ruff clean, ty 405 = tip `e5b7810` baseline (zero new),
  docs `-W` clean. Committed as `e4ffb05`. NEXT: task 7 — the deprecation
  warning for `getter_callback`/`setter_callback` can now ship (decide when
  it fires + the CHANGELOG entries; then handle re-keying phase 2 and the
  delegate-based example). Check `git log --oneline refactor/legacy-facade`
  first (tip `e4ffb05`).
- 2026-11-15 (lifecycle hooks + subscribe dispatch, task 5): owner decisions
  first (plain-arg hook signatures; isolated-task subscribe hooks; extend
  `connection_lost` with optional handle/uuid) — all three recorded in the
  task-5 entry above. Gotcha found while testing: the `driver` fixture's loop
  is NOT the pytest-asyncio running loop (async tests must assign
  `driver.loop = asyncio.get_running_loop()`, existing idiom from
  `test_direct_set_characteristics_schedules_delegates`). All checks green:
  1770 passed (1758 before + 14 new tests: 8 lifecycle + 6 subscription),
  ruff clean, ty 405 vs 402 baseline = the acceptable
  environmental delta only (3x `import-not-found` in the new
  `tests/test_lifecycle.py`: pytest x2, chacha20poly1305_reuseable x1 — same
  category as the 4 pre-existing chacha ones in test_hap_handler.py), docs
  `-W` clean. Committed as `e5b7810`. NEXT: task 6 — async read path.
- 2026-11-14 (camera migration, task 4): owner decisions taken first —
  (1) the legacy `(value, sender_client_addr)` setter signature is
  DELETED entirely (the detection was the hack the refactor removes;
  external code copied from camera internals sees a value-only call),
  (2) ALL camera setters migrate (the full-migration option: pyhap's
  write path is delegate-based internally, which is what lets the
  planned deprecation warning ship without the library tripping it),
  (3) classic RTP sessions stay identity-free — only the
  StreamController-based sessions (multi-tier/WebRTC) get handle
  ownership. Implemented on `refactor/legacy-facade`; all checks green
  (1756 passed, ruff clean, ty 402 = baseline, docs `-W` clean).
- 2026-11-14 (review polish): after IDE-diff review the commit was
  reworked before landing: context-threading refactor (one base `Context`
  through the stage, `_request_context()` at entries; one repo-idiomatic
  narrowing `assert client_addr is not None` where the write-response
  dicts need the non-optional address), `_async_` prefix dropped from the
  6 driver + 1 handler private methods, `_settle_applied_write` inlined.
  Rejected with reasoning (recorded in the task-3 entry): callback
  chaining of char coros off gate tasks, group task for char coros, sync
  gate. Final: 1757 tests, ruff clean, ty 402 (zero new), docs `-W`
  clean, committed as `f291e22`.
- 2026-11-14 (impl): gate pipeline landed as `f291e22` on
  `refactor/legacy-facade` — 1757 tests, ruff clean, ty 402 (zero new,
  library AND tests), docs `-W` clean. All checks green.
- 2026-11-14 (owner review of the stack): deprecation-warning timing
  re-confirmed (fires with dispatch + camera migration, not earlier);
  test migration clarified (new-API tests per phase, legacy-semantics
  tests stay — they are the compatibility contract); `context.py` module
  name kept (one home for all contexts — `char_context.py` would
  misname it with a service context landing); base class renamed
  `CharContext` → `Context`; `CharWriteContext.characteristic` made
  non-optional; grouped writes get their own `ServiceWriteContext`
  (`service` + `is_admin`, `values` stays an `on_set` parameter);
  accessory-level delegate deferred. The why-objects-not-ids rationale
  added to the `Context` docstring and `api/context.rst` (`6d996ca`).
  Tip `6d996ca` on `refactor/legacy-facade`; 1738 tests, ruff clean,
  ty 402 (identical pre/post — the "~401" note was approximate),
  docs `-W` clean.
- 2026-11-13 (research): inspected current contract, HA homekit integration
  (pins `HAP-python==5.2.0`, driver on HA's loop, fire-and-forget setters
  with state resync workaround), HAP-NodeJS prior art; wrote `refactor.md`;
  maintainer review rounds locked: delegates+contexts, async-by-design,
  `HapStatusError`, grouped-first gate, opaque handle, lifecycle as Accessory
  methods, listener registry parked.
- 2026-11-13 (impl): built the four-branch stack (see table), all green
  (1734 tests, ruff, ty baseline, docs `-W`); maintainer reviewed #562/#560
  (comments applied: rename `Char*Context`, hide `generation`, document
  None-address, drop CHANGELOG); #563 feedback = "Superseded decisions"
  above; PRs closed and remote branches deleted at maintainer request;
  facade branch simplified to `delegate` plain attribute +
  `configure_char(delegate=...)`, and the base `on_get` made to raise.
- Later same day: conflict rule added (delegate XOR legacy callbacks,
  `ValueError` both directions) and deprecation timing decided (warning
  ships with dispatch + camera migration) - facade tip `ded6dcb`.
- NEXT SESSION: continue at "Next up" task 9 — the delegate-based example
  accessory (a realistic one exercising delegates + contexts +
  `HapStatusError`, listed in `intro/examples.rst`), then the
  deprecation-timeline decision (maintainer's). Check
  `git log --oneline refactor/legacy-facade` first (tip `7de4b34`).
