# Nanogram changes to TelegramMessenger/quickjs

Branch `nanogram` = TelegramMessenger/quickjs `b526a817` (the macOS app's pin; quickjs-ng v0.17.0 plus the
tdesktop fixes) plus the host API the Nanogram iOS message-widget runtime needs. One commit per change, numbered as
in the iOS app's `third-party/quickjs-ng/VENDOR.md` (changes 1, 2 and 11 were reverted there; change 8 is already in
b526a817). Every change is inert unless the host calls the new API, except change 12.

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
| 13 | A class constructor is patched only into reserved bytecode (Telegram-iOS 13.5) |

## Provenance proof

`diff(quickjs-ng v0.17.0 quickjs.c, iOS quickjs.c)` was three-way merged onto b526a817 (`git merge-file`). The
result and this branch's `quickjs.c` differ only in change 10 (below) and one comment. `quickjs.h`: the merge is
clean and equal to this branch.

## Telegram-iOS 13.5

Telegram-iOS release-13.5 vendors the same base (TelegramMessenger/quickjs `b526a817`) with the same numbered changes.
Its `quickjs.c` and this branch's differ only in the two guards listed below; `quickjs.h` is equal. What 13.5 brought:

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
