# quickjs (Nanogram fork) changelog

Branch `nanogram`. Base: TelegramMessenger/quickjs `fbc91d85` (merged 2026-12-04; before it `b526a817`). Newest first. Details per change:
`NANOGRAM-CHANGES.md`.

## Unreleased

- Merged TelegramMessenger/quickjs fbc91d85 (`tdesktop-fixes`, the pin of Telegram's widget-sandbox 914a5012 for telegram-macos 13.3.0): 49 engine fixes (memory safety, reference counts, parser limits, out-of-memory handling) and interrupt polls in the Array, String and TypedArray loops. Change 13 is theirs now (4d92d1a, the same check). In the merge, the eval's check after `js_create_function` reads `rt->uncatchable_pending`: with change 10's predicate every eval on a stopped runtime failed with "out of memory" (16e009c).
- Change 10 (`JS_SetStopped`) as Telegram-iOS 13.5 ports it: the stop makes `js_uncatchable_pending` answer yes and forces the next poll to ask the host's handler, instead of throwing at every poll by itself. Passes 13.5's `QuickJSHostTests` (the earlier port failed 13 checks). The forward declaration of `js_set_uncatchable_pending` is gone with its last early caller.
- Change 13: `js_parse_class` does not patch the constructor's constant-pool index past the bytecode buffer after an allocation failure (Telegram-iOS 13.5).
- Forward declaration of `js_set_uncatchable_pending` (used by `JS_SetStopped` before its static definition): clang treats the implicit declaration as non-static and stops with "static declaration follows non-static declaration" (found by the first Android build of 2026-11-14).
- Records: this file.
- Dumps only with `-DTELEGRAM_QJS_ENABLE_DUMPS`.
- `JS_SetStopped`: after the host stops a script, nothing in it can catch the stop.
- `JS_SetMemoryLimitFunc`: a host hook when the memory limit refuses an allocation.
- `JS_SetWallClockFunc`, `JS_SetRandomSeed`: host time and randomness for deterministic tests.
- `JS_SetGlobalObjectClass`: a host class for the global object.
- String access for the DOM: `JS_GetStringLength`, `JS_FlattenString`, `JS_GetStringView`, `JS_SubString`, `JS_ConcatStrings2`.
- `JS_SetClassProtoInitFunc`: class prototypes on first use.
- `JS_SetHostAutoInitFunc`, `JS_DefineHostAutoInitProperty`: host auto-init properties.
