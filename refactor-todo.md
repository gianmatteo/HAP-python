# Callback interface refactor — remaining follow-ups

Local untracked notes (never commit, like `refactor.md` /
`refactor-status.md`). Read together with those two; `refactor-status.md`
supersedes `refactor.md` where they differ.

Context: P0 and P1 of the 2026-11-17 cleanup review landed on
`refactor/legacy-facade` — the driver no longer reaches through
`char.delegate.on_*` / `service.delegate.on_set` itself. Dispatch now goes
through `Characteristic.dispatch_get` / `dispatch_set` /
`subscription_hook` and `Service.dispatch_set` (the delegate stays the only
hook interface; the `dispatch_*` methods only forward and build the leaf
context via `Context.of` classmethods, and are documented as not-to-override).
The legacy grouped setter of an accessory runs as
`Accessory._dispatch_legacy_setter`. The driver's triplicated
wait/cancel/timeout and exception-to-status mapping collapsed into
`_await_calls` + `_outcome_of`; a delegate method that raises at call time
(sync misuse) now answers -70402 per characteristic instead of escaping the
request (regression tests: `test_*_raising_at_call_time_*` in
`tests/test_delegate_dispatch.py`). The facade's legacy-wrapper checks are
centralized in `Characteristic._legacy` / `Service._legacy`. Per-request
state is bundled: `_WriteRequest` (context + pre-checks + writes) and
`_ReadRequest` (reads + context) replace the separate `(work, context)`
threading; `_DelegateRead` no longer carries a redundant `delegate` field.

## Remaining items (prioritized)

1. **Split the driver (was P2.7).** `pyhap/accessory_driver.py` is ~2400
   lines; the dispatch stage (`_WriteRequest`/`_ReadRequest`/`_DelegateWrite`,
   `_dispatch_delegates`, `_run_pre_checks`, `_run_char_writes`,
   `_read_delegate_values`, `_finish_*`, `_veto_writes`,
   `_collect_delegate_write`, `_await_calls`/`_outcome_of`) is ~700 of them.
   Move it into e.g. `pyhap/dispatch.py` behind a small internal interface
   (write-response store + `_is_open`, `is_admin`, notify/add_job), leaving
   the driver as public entries + pairing + connection/handle state + topics.
   Pure move, medium effort, low behavioral risk. Note: the working tree may
   carry unrelated uncommitted changes — commit selectively, never the local
   notes.
2. **Naming coherence (was P3.9).** `client_update_value` /
   `client_update_finished` are legacy-path-only now (nothing in `pyhap`
   calls them; tests do), yet they carry the "client write" vocabulary while
   the delegate path uses `_store_client_value` + `client_update_finished`
   for the notify. Pick one vocabulary and document it.
3. **Delegate-based example accessory (was P3.10).** A realistic one in
   `accessories/` exercising delegates + contexts + `HapStatusError`, listed
   in `docs/source/intro/examples.rst` — the best dogfood for the dispatch
   surface above (`busy_lock.py` covers only the legacy error protocol).
4. **Deprecation-timeline decision** — stays the maintainer's: when (if
   ever) the legacy `setter_callback`/`getter_callback` warnings become
   removal. No code change until decided.
