# Nanogram changes to TelegramMessenger/quickjs

Branch `nanogram` = TelegramMessenger/quickjs `fbc91d85` (branch `tdesktop-fixes`, the pin of Telegram's
widget-sandbox 914a5012 for telegram-macos 13.3.0: quickjs-ng v0.17.0 plus the tdesktop fixes; merged 2026-12-04, before
that `b526a817`) plus the host API the Nanogram iOS message-widget runtime needs. One commit per change, numbered as
in the iOS app's `third-party/quickjs-ng/VENDOR.md` (changes 1, 2 and 11 were reverted there; change 8 is already in
b526a817; change 13 is upstream since fbc91d85). Every change is inert unless the host calls the new API, except change 12.

| iOS change | Commit subject |
| --- | --- |
| 3 | Host auto-init properties (JS_SetHostAutoInitFunc, JS_DefineHostAutoInitProperty) |
| 4 | Class prototypes on first use (JS_SetClassProtoInitFunc) |
| 5 | String access for the DOM (JS_GetStringLength, JS_FlattenString, JS_GetStringView, JS_SubString, JS_ConcatStrings2) |
| 6 | A host-class global object (JS_SetGlobalObjectClass) |
| 7 | Host time and randomness (JS_SetWallClockFunc, JS_SetRandomSeed) |
| 8 | Not needed: b526a817 already propagates an uncatchable error out of a Promise executor |
| 9 | A host hook at the memory limit (JS_SetMemoryLimitFunc) |
| 10 | The host's stop (JS_SetStopped), ported onto this fork's `uncatchable_pending` model (see below) |
| 12 | Dumps only with `-DTELEGRAM_QJS_ENABLE_DUMPS` |
| 13 | Upstream since fbc91d85 (Telegram's 4d92d1a makes the same check): our commit 91c6bb0 gave way to it in the merge |

## Merge of TelegramMessenger/quickjs fbc91d85 (2026-12-04)

Telegram's widget-sandbox 914a5012 (telegram-macos 13.3.0) moved its QuickJS pin from b526a817 to fbc91d85: 49 commits
of `tdesktop-fixes` (use-after-free, out-of-bounds, reference-count and NULL fixes, parser limits, out-of-memory
handling, and interrupt polls in the Array, String and TypedArray loops). Merge commit 16e009c.

- Changes 3-10 and 12: kept as they were; the lines they add or change on fbc91d85 are the same as on b526a817.
- Change 13: theirs. 4d92d1a ("Stop compiling when an allocation fails in the parser") checks the bytecode buffer with
  `dbuf_error` at the same place; our `fd->byte_code.error` test was the same check.
- A semantic conflict, resolved in the merge: 4d92d1a also fails an eval after `js_create_function` when
  `js_uncatchable_pending(ctx)` is true, meaning an allocation failed while the function was created. Change 10 makes
  that predicate true for the whole life of a stopped runtime, so every eval on a stopped runtime failed with
  "out of memory" before it ran (6 checks of the iOS `QuickJSHostTests`' `test_stopped`). That site reads
  `rt->uncatchable_pending` instead, which is all Telegram's predicate reads. Telegram's two other new callers keep
  the predicate: `js_parse_error` keeps a pending exception instead of a SyntaxError (on a stopped runtime every
  pending exception is uncatchable), and `js_throw_missing_exception` adds no InternalError (no catch clause runs on a
  stopped runtime, which is what it protects).
- Checks (host, Apple clang 21): this fork's `api-test` and `run-test262 -c tests.conf` (1/152, the same
  `test_std.js` pipe-handler check that fails on 5c5b5d89 and on fbc91d85 alone), plain and with ASan and UBSan; the iOS
  app's `quickjs_smoke_test.c`, `quickjs_host_test.c` (with the five upstream programs) and `quickjs_security_test.c`
  compiled against this branch, plain and with ASan and UBSan: all pass (the host test failed 6 checks before the fix
  above).

## Provenance proof

`diff(quickjs-ng v0.17.0 quickjs.c, iOS quickjs.c)` was three-way merged onto b526a817 (`git merge-file`). The
result and this branch's `quickjs.c` differ only in change 10 (below) and one comment. `quickjs.h`: the merge is
clean and equal to this branch.

## Telegram-iOS 13.5

Telegram-iOS release-13.5 vendors the base before the fbc91d85 merge (TelegramMessenger/quickjs `b526a817`) with the same
numbered changes. Its `quickjs.c` and this branch's at 5c5b5d89 differ only in the two guards listed below; `quickjs.h`
is equal. Since the merge this branch also has fbc91d85's 49 fixes, which 13.5 does not. What 13.5 brought:

- Change 13: `js_parse_class` fails the parse when the bytecode buffer recorded an allocation failure, instead of
  patching the constructor's constant-pool index past the buffer's end (a 4-byte heap write out of bounds when a
  compile runs out of memory). Pinned in the app by `QuickJSHostTests`' `test_parser_out_of_memory`.
- Change 10 on the uncatchable-state model, as 13.5 does it: `JS_SetStopped` sets `rt->stopped` and requests a poll of
  every context (`js_request_poll`); `js_uncatchable_pending(ctx)` answers yes while `stopped` is set, so every site
  b526a817 guards with it treats any exception as uncatchable; `js_clear_uncatchable_pending` clears the pending error
  but, on a stopped runtime, leaves the forced polls in place, so the next poll site asks the host's handler at once.
  This replaces the earlier port, where `JS_SetStopped` set `uncatchable_pending` itself and every poll threw
  "interrupted" without asking the handler: that version failed 13 checks of 13.5's `quickjs_host_test.c` (and 7 of
  the app's own copy before 13.5), the 13.5 one passes it, under AddressSanitizer, with the five upstream regression
  programs. The widget runtime's handler says stop at every poll once it has latched, so the runtime sees the same stop.

## Differences from the iOS copy

- Change 1 (the `#ifndef JS_INTERRUPT_COUNTER_INIT` guard) is not carried: nothing sets the macro any more.
- Change 12 keeps this fork's source guard (`TELEGRAM_QJS_ENABLE_DUMPS`, with upstream's `QJS_DISABLE_DUMPS` override).
  The iOS copy uses upstream's guard and defines `QJS_DISABLE_DUMPS` in its BUILD; both compile the dumps out. This
  fork's own Debug builds and `qjs -d` need `TELEGRAM_QJS_ENABLE_DUMPS` to get the dumps.
