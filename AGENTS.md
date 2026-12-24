# Agent quick reference — Blood dataset pipeline

Write a draft JSON, run the pipeline, fix what it reports. A row is appended to
`dataset/<category>.jsonl` only when **every** gate passes (input, check, lint,
style, tests). Nothing is validated after it is written.

## 1. The loop

```sh
# from C:/github/bloodset
./out/dataset-pipeline.exe add my_draft.json              # validate + append
./out/dataset-pipeline.exe add drafts/*.json              # batch: one blood run per group
./out/dataset-pipeline.exe validate my_draft.json         # check only, nothing written
./out/dataset-pipeline.exe help

# pipeline unit tests (idea/title dedupe gate)
blood test src/dataset_tests.blood
```

No environment setup is needed on this machine: the binary finds `blood.exe` in
`%LOCALAPPDATA%\Programs\Blood\bin` and clang in `C:\Program Files\LLVM\bin`.
Override with `--blood PATH` / `--cc PATH` (or `BLOOD_BIN` / `BLOOD_CC`).

Output per draft:

```
[1/1] ok   ui/counter  input=ok check=ok lint=ok(w0,a0) style=ok tests=2p/0f
    appended to dataset/ui.jsonl
[2/2] FAIL basics/broken  input=ok check=FAIL lint=skip(w0,a0) style=ok tests=none
    check: [load] rejected unbound_name: missing_fn (snip_basics_broken.blood) at snip_basics_broken.blood:3:32
    ...
1 appended, 1 failed
```

Exit code `0` = all rows valid (and appended for `add`); `1` = at least one failed
(duplicate ids count as failed). A failed row is never appended.

**Batch aggressively.** One invocation with 20–100 drafts is ~0.5–1 s/row because
drafts are grouped by `(engine, manifest)` and each group gets one `blood check`, one
`blood lint` and one `blood test` run. `blood check` is an explicit gate, so
typechecking does not depend on `blood lint` compiling. Check-failed drafts are
blamed from the diagnostics, removed, and the rest are rechecked; they skip lint and
tests. Drafts that fail lint are not test-run (they already fail), and drafts whose
tests are refused on one engine are tested together on the other engine in one run. One draft per invocation is ~4–10 s. Malformed JSON in one file does
not block the rest of the batch.

**Safe under concurrency.** Several agents can run `add`/`validate` at the same time
against the same `dataset/` and the same default `--work` root. Every invocation uses
its own run directory (`<work>/runs/run-<pid>-<nonce>`), each manifest cache directory
is guarded by an advisory lock (`<work>/cache/.locks/`; a run that has to queue prints
`waiting: <lock> is held by another run` on stderr), and each category file is
read-checked-appended under an exclusive lock (`dataset/.locks/`, git-ignored). You do
not need a private `--work`; a duplicate id or near-duplicate row that another agent
appended a moment earlier is reported as a normal failure, never as a lost update.

## 2. Draft JSON schema

```json
{
  "category": "basics",
  "slug": "add_numbers",
  "title": "Add two numbers",
  "difficulty": "beginner",
  "tags": ["basics", "functions"],
  "prompt": "Write `add(a: u64, b: u64) -> u64` that returns the sum. Wire it from `main` and test it.",
  "body": "pub fn add(a: u64, b: u64) -> u64 { a + b }\n\npub fn main() -> u8 { let _ = add(1, 2); 0 }\n\ntest \"add returns the sum\" { assert add(2, 3) == 5 }\n",
  "engine": "vm",
  "manifest": ""
}
```

| field | required | notes |
|---|---|---|
| `category` | yes | folder/file name under `dataset/` — use one of the existing 46 active categories (table in §5) |
| `slug` | yes | `lower_snake_case`, unique inside the category; `id = "<category>/<slug>"` |
| `title` | yes | short human title |
| `difficulty` | yes | `beginner` \| `intermediate` \| `advanced` \| `expert` |
| `tags` | yes | non-empty array of non-empty strings |
| `prompt` | yes | the user turn — what the example asks for |
| `body` | yes | Blood source **without** a `namespace` line (the pipeline prepends `namespace snip_<category>_<slug>`) |
| `engine` | no | `vm` (default) or `native`. Only needed for UI/TUI/native-deps or explicit host-effect tests; a test refused on one engine is retried once on the other automatically |
| `manifest` | no | extra `Package { ... }` fields for the validation package: `deps`, `grants`, `ffi` (see UI/TUI below). Keep it single-line or `\n`-separated |

The appended JSONL row: `{ id, category, difficulty, title, tags, code, turns: [user, assistant], validation: { check, lint, style, warnings, advice, tests_passed, tests_failed } }`
where `code` is the composed Blood file and the assistant turn wraps it in a ```` ```blood ```` fence.

## 3. Writing a valid `body`

Every draft must contain at least one `test "..." { ... }` block that actually
passes (unless the pipeline is run with `--no-tests`).

**Syntax that bites (all are enforced by `blood check` or the style gate):**

- First line of the composed file is `namespace ...` — never write `namespace` in `body`.
- No `let mut` (write `let`; bindings are mutable by default), no trailing `;`, no `/* */` comments (use `//` or `///`), no `recur(` (use `loop (i = 0) { ... continue(i + 1) }`), no `region {` (use `provide { ... } { ... }`).
- 4-space indent, no tabs, no trailing whitespace, single trailing newline. The pipeline trims trailing whitespace and blank edge lines for you; tabs and `;` are failures.
- Untyped literals need a type from context: `let n: u64 = 0`, `assert x == 3u64` or compare against a typed variable. `assert 1 == 1` is an `untyped_literal` error.
- `pub` is required on exported items/fields; bare `fn` is exported — use `priv fn` for helpers that are only called from tests or other functions in the same file.
- Strings: `.clone()` produces an owned `str`; `.to_owned()` does not exist on `str`; `s[a..b]` is a view (copy with `.clone()` or let it coerce to `str`).
- `Vec` literals need a type (`let xs: Vec<u64> = [1, 2, 3]`); `Vec.new()` infers from context.
- `push`/`Map.insert` store by `move`: `counts.insert(move word, next)`, `v.push(x.clone())` when `x` is still used.
- `Map.get(k)` fails `NotFound`; use `m.lookup(k) ?? default` or `m.get(k) ?? default`.
- Test names become symbols in the namespace: `test "bad"` collides with `pub fn bad`. Use multi-word names (`test "bad input fails"`).
- A `catch` arm that returns `()` or `""` is an `empty_catch_swallow` **warning** (fails the row). Return a meaningful value (`"invalid"`, `false`, `0u64`) or propagate with `?`.
- Small structs that hold only copyable fields need `@derive(Copy)` (`unmarked_copy` advice) and `@derive(Eq)` before `==`/`!=`, `@derive(Ord)` before `<`/`>`, `@derive(Show)` for `std.text.show`.
- Custom failure types: any struct/enum that satisfies `Discard` (`struct Marker { pub at: u64 }`); declare `fails { Marker }` and `fail Marker { at: 1 }`; catch with `Marker { .. } => ...`.
- **`try` / `catch` on enum failures:** a `catch` arm `_ =>` drops the failure and trips lint `silent_catch` (warnings must stay 0) — name the enum variants, e.g. `yaml.Error { .. } => return "invalid"`, `std.Malformed { .. } => ...`. A unit variant is matched without braces (`merkle.Error.RootMismatch => false`), a field variant with `{ .. }`.
- **`try { expr? }` with no `catch`** evaluates to a `Result<T, E>` value: `let outcome = try { tree.proof(i)? }` then `match outcome { .Ok(_) => ..., .Err(e) => ... }`. This is the shortest way to turn a failure into a value without enumerating arms. Inside `try { ... }`, every fallible call must carry `?` or check rejects it (`unhandled_failure`).
- **`??` binds looser than `==` / `&&`:** `f() ?? 0u64 == 36u64` parses as `f() ?? (0u64 == 36u64)` -> `type_mismatch expected u64 found bool`. Bind first: `let age = f() ?? 0u64` then compare. Same for `str ?? "" == "x"`.
- **`view` results need `.to_owned()`:** `RadixMap.get_str` / `longest_prefix_str`, `IpTable.longest_prefix_view`, and `std.Gen.one_of` return `Option<view T>` / `Option<(u64, view T)>`; call `.to_owned()` (or `.clone()` for `view str`) before returning or storing as an owned `T`. `view T` compares directly with `T` (`is .Some((14u64, 20u64))` works).
- **`uint` checked ops fail, they do not return `Option`:** `U128.checked_add(y)` raises `std.Overflow` — use `try { x.checked_add(y)? } catch { std.Overflow { .. } => ... }`. `U256.to_u64_checked()` fails whenever a high limb is non-zero, so extract limbs with `wide.to_limbs()` -> `[u64; 4]` (`limbs[0]` low, `limbs[1]` next) instead of shifting and converting.
- **`rational.Rational.to_str()`** prints integer values canonically as `"1"` (not `"1/1"`); `-3/4` prints `"-3/4"`.
- **`xml.Scanner` is a tokenizer, not a validator:** `<root><item>` tokenizes fine (two start tags) even though the document is unbalanced. `Error.Truncated` fires only for an unfinished token at `finish()`, e.g. `"<root><item"` (no closing `>`).
- **Package failures are often enums:** `sketch.Error`, `bitmap.Error`, `graph.Error`, `trie.Error`, `merkle.Error`, `jwt.Error`, `diff.PatchError` — all catchable with named arms; several `parse`/`verify` entry points are `fails { ... }` and are easiest wrapped with `?? fallback` in `main` and `?` in tests.
- **If `blood pkg lock` fails with `ungranted allow_ffi for <pkg>`** for a brand-new package manifest, retry once; if it persists, use a private `--work` dir for that draft (the shared manifest cache can collide when several new manifests lock at once).

**Lint rules that fail the row (`warnings` must be 0; `--strict-advice` also fails advice):**

| rule | fix |
|---|---|
| `unwired_export` | a `pub fn` is only reached from tests — call it from `main` (or from a function `main` calls), or make it `priv fn` |
| `needless_clone` | remove `.clone()` on string literals and on values passed to read-borrow parameters |
| `empty_catch_swallow` | catch arm returns `()` / `""` — return a real fallback or re-fail |
| `unused_needs` | a `needs { ... }` row names a service the body never uses — drop it |
| `clone_in_loop` | copy a `str` once outside the loop or compare/read a view inside it |
| `unmarked_copy` (advice) | add `@derive(Copy)` |
| `unreachable_catch_arm` | delete the arm for a failure the body cannot raise |

`main` signature: `pub fn main() -> u8` (or `-> u8 needs { ... }` when it uses host
services directly). `main` returning `0` is enough for UI/TUI/library examples.

## 3b. Quality bar for new rows

Before validation, read the Blood docs listed in §6 and self-review every draft against these rules:

- **Real, clear code.** Make each example look like library or app code, not a puzzle. Keep
  functions focused (split past ~60 lines), use short domain names (no file-scope prefixes), and
  do not add helpers, types, or wrappers that only hide a std call.
- **Reuse std and package APIs.** Use existing functions such as `std.bytes.eq`,
  `std.bytes.Bytes.into_str_lossy`, `std.num.parse_*`, `std.slice`, or `pkg/*` codecs instead of
  hand-rolling them. Do not reimplement a standard helper inside a row.
- **Absence and failure are explicit.** Return `Option`/`fails { Error }` instead of sentinel
  values (`255`, `0`, `""`) when absence is real. Catch named error variants and return a real
  fallback; do not use `?? ""` or `?? []` only to hide an impossible failure. Keep structured error
  fields and derive `Copy, Eq, std.Show` where they fit.
- **Ownership and visibility.** Write `pub` on exported items and fields, `priv` on hidden items
  and fields. Borrow with views, move values when ownership transfers, and clone only when an
  owned copy is needed. Use `@derive(Copy)` on small copy structs. Never use `unsafe`.
- **Tests prove behavior.** Use sentence test names, real inputs and reference vectors, and one
  clear fact per assertion where practical. Cover boundaries, malformed input, and round trips.
  Avoid filler tests that restate constants or only call `main`. Call public functions from
  `main` so the lint gate sees real use.
- **Stay distinct.** Check existing slugs, prompts, and code in the category before drafting. Each
  row must add a new API surface or practical pattern, not a renamed copy of another row.

## 4. Engines and manifests

- **`engine: "vm"`** (default): fast, supports fibers (`std.tasks.Tasks.Deterministic`), most `std` APIs, `std.sys.MemFs`/`Clock`/`Env.Test`/`Stdio.Capture` layers.
- **`engine: "native"`**: required for `pkg/ui` and `pkg/tui` headless tests (they use FFI/host effects), real filesystem with `std.r#test.TempDir`, `std.os.Libc`. If you forget it, the pipeline retries the draft on native automatically — setting it explicitly keeps the whole batch in one native group.
- **`manifest`**: extra fields injected into the group's `package.blood`. The pipeline runs `blood pkg lock` once per manifest and caches the locked deps under `<work>/cache/<hash>` (reused across invocations). First lock of `ui` or `tui` takes ~60 s; later runs reuse it.

**UI (copy this manifest, `engine: "native"`):**

```
deps: [Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] }]
```

```blood
@derive(Copy, Eq)
pub enum Msg { Add, Reset }
@derive(Copy)
pub struct State { pub count: u64 }

priv fn apply(mut s: State, msg: Msg) {
    match msg {
        .Add => s.count += 1,
        .Reset => s.count = 0,
    }
}

priv fn draw(s: State, mut v: ui.View<Msg>) {
    v.col("root", ui.Box { gap: 8.0 }) { mut v =>
        v.text("count", "Count: ${s.count}", ui.StyleId.none())
        v.button("add", "Add", .Add)
    }
}

pub fn main() -> u8 { 0 }

test "apply updates the counter" {
    let s = State { count: 0 }
    apply(mut s, .Add)
    assert s.count == 1
}

test "draw renders headless" {
    let w = ui.Scene.open<Msg>(64, 320.0, 160.0)
    let sh = ui.FakeShell {}
    let _ = w.step_with(State { count: 3 }, mut sh, ui.OutlineText {}, draw)
    assert w.slab.v.decl.len() > 0
}
```

Known-good UI leaves: `v.col(key, ui.Box { gap }) { mut v => ... }`, `v.row(...)`, `v.text(key, text, ui.StyleId.none())`, `v.button(key, label, msg)`.

**TUI (copy this manifest, `engine: "native"`):**

```
ffi: Ffi {}
deps: [Dep { name: "tui", source: .Blood, caps: [.Env], allow_ffi: true }]
grants: [Grant { via: ["tui", "terminal"], caps: [.Env], allow_ffi: true }]
```

```blood
@derive(Copy)
pub enum Msg { Add }
@derive(Copy)
pub struct State { pub count: u64 }

priv fn draw(s: State, mut v: tui.View<Msg>) {
    v.col(tui.Box { padding: .all(1) }) { mut v =>
        v.text("Count: ${s.count}", .{ bold: true })
        v.button("add", "Add one", .Add)
    }
}

priv fn update(mut s: State, msg: Msg) -> tui.Action {
    match msg {
        .Add => {
            s.count += 1
            .Redraw
        },
    }
}

pub fn main() -> u8 { 0 }

test "the button adds one" {
    let state = State { count: 0 }
    let app = tui.TestApp.new<Msg>(40, 8)
    app.draw { mut v => draw(state, mut v) }
    if app.press(terminal.KEY_ENTER, 0) is .Some(i) { update(mut state, app.rt.view.msgs[i]) }
    app.draw { mut v => draw(state, mut v) }
    assert app.contains("Count: 1")
}
```

**Native filesystem test (`engine: "native"`, `manifest: "ffi: Ffi {}"`):**

```blood
test "writes a real file" {
    provide { std.sys.SystemFs, std.sys.SystemEnv, std.os.Libc } {
        let dir = std.r#test.TempDir.with_prefix("demo")?
        defer std.r#test.TempDir.close_quiet(move dir)
        let path = std.path.join(std.r#test.TempDir.path(dir), "x.txt")
        std.sys.write_text(path, "hi")?
        assert std.sys.Fs.read_text(path)? == "hi"
    }
}
```

**In-memory tests (no manifest, default vm):** `provide { std.sys.MemFs }`,
`provide { std.sys.Clock.Fixed }`, `provide { std.sys.Env.Test }`,
`provide { std.sys.Stdio.Capture }`, `provide { std.tasks.Tasks.Deterministic }`.

**Packages (pure Blood deps, `engine: "vm"`):** add the dep to the manifest:

```
deps: [Dep { name: "toml", source: .Blood }]
```

Available on 0.0.20: `toml`, `csv`, `regex`, `semver`, `md`, `config`, `cache`, `yaml`, `xml`,
`cbor`, `msgpack`, `decimal`, `rational`, `uint`, `fuzzy`, `diff`, `ansi`, `graph`, `trie`,
`sketch`, `bitmap`, `merkle`, `jwt` (see the API cheat sheet in §5).
First lock of a new package runs `blood pkg lock` and is cached.

**`std.sys.Process` / `std.os.args()`:** `std.os.args()` needs `std.sys.Env` — run it
under `provide { std.sys.SystemEnv } { std.os.args() }` in `main`, and pass the argv
into a pure function. `std.sys.Process.run_status(cmd)` is `fails { std.sys.IoError }`
and needs `std.sys.Process`, which requires the native engine with `manifest: "ffi: Ffi {}"`.

**Not available on Blood 0.0.20 (do not draft):**
- `pkg/http` and anything depending on `std.url.UrlView`.
- `std.mime.sniff` / `std.mime.sniff_with` are `unbound_name` (use `from_path` / `from_extension`).
- `std.SlotMap` is not resolvable from user packages on 0.0.20 (probed as `std.SlotMap`,
  `std.slot_map.SlotMap` and bare `SlotMap` — all `unbound_name`); use `std.Map` / `std.BTreeMap`.
- `cli.help(...)` prints the `--version` *flag*, not the version string — assert on
  `"--version"` / the about text, or parse `--version` through `cli.run`.
- `provide { std.sys.Stdio } { ... }` in `main` is rejected (`unsupported construct: provide`).
  In `main` use `provide { std.sys.Stdio.Capture } { ... }`; elsewhere take
  `needs { std.sys.Stdio }` on a helper. `@derive(cli.Command)` functions get
  `SystemEnv`/`SystemStdio` for free.

## 4b. App patterns from real Blood programs (verified on 0.0.20)

Patterns taken from working apps and libraries built with Blood 0.0.20 (`blood-samples`, `blood-transfusion`, `senn-waybar`, `bloom`, `clots`, `blood-xxh3`, `blade`, `blood-mcp`). Use them when a row needs to look like real application code, not only a small exercise.

**Bundles and service seams.** Group repeated `needs` in a `pub bundle`, and define your own `service` with `layer` implementations when the same code must run for two environments (person vs JSON program, live vs replay). Pick the layer at the root.

```blood
pub bundle Online = { std.sys.Net, std.sys.Dns, std.sys.Poll, std.sys.Clock, std.sys.Random }
pub service Voice { fn json() -> bool; }
pub layer Voice.Person: Voice { fn json() -> bool { false } }
pub layer Voice.Program: Voice { fn json() -> bool { true } }
pub bundle Console = { std.sys.Stdio, std.sys.Env, Voice }
// helper: pub fn tell(line: str) needs { Console } { if !Voice.json() { ... } ... }
// main:    provide { Voice.Program } { finish(command) }
// test:    provide { Voice.Person } { ... }
```

**CLI apps.** `@derive(cli.Command)` on an enum gives subcommands; a struct field `common: Common` flattens a shared option struct. Field attributes: `positional: true`, `short: "o"`, `long: "name"`, `default: "2"`, `env: "APP_MAILBOX"`, `value_name: "URL"`, `hidden: true`, `help: "..."`. Enum/header attributes: `name`, `about`, `after_help`, `version`.

```blood
@derive(cli.Command)
@cli.Command(name: "transfuse", after_help: "More help.")
pub enum Command {
    @cli.Command(help: "Send files")
    Send {
        @cli.Command(positional: true, help: "Files to send")
        paths: Vec<str>,
        @cli.Command(help: "Mailbox server", env: "TRANSFUSE_MAILBOX", value_name: "URL")
        mailbox: Option<str>,
        common: Common,
    },
}
pub fn main() -> u8 needs { std.sys.Env, std.sys.Stdio } {
    cli.run_as<Command>("transfuse", "transfuse $VERSION") { command => finish(command) }
}
```

`cli.run_as` parses argv + env, handles `--help`, `--version` and usage through `cli.report`, and needs only `Env` + `Stdio` (`cli.run` also uses `Process`; `cli.try_parse_env_as<T>(name, version)` returns the parsed value or `cli.Usage`). Use one domain failure type (`Stop { cause, message }`) with `Cause.exit_code(cause) -> u8`; turn system errors into it at the boundary and catch once in `main`. Keep stdout for data and stderr for people (or emit JSON-line events when a `Voice.Program` layer is provided).

**E2E tests as a workspace member.** Put slow integration tests in their own package with its own `main` and CLI task (often a hidden `One` subcommand), and run each case as a child process so a crash, hang or leak is one failure. `std.sys.command(program)` builds a command (`.args`, `.cwd`, `.timeout_ns`); `std.sys.Process.self_path()?` and `std.sys.Fs.resolve(path)?` give absolute paths; `std.sys.run_batch(commands, width)? -> Vec<std.sys.Output>` runs them with bounded parallelism, and each `Output` has `status`, `stdout`, `stderr`, `timed_out`, `elapsed_ms`. Root `workspace.blood`: `Workspace { members: [".", "e2e"] grants: [Grant { via: ["http", "schedule"], caps: [.Clock] }] }`; the member uses `Dep { name: "transfusion", source: .Path { path: ".." }, caps: [...] }`. Good e2e cases: private test servers in Blood, hostile input, network restart, resume, reference vectors, and a documented exit-code table.

**UI apps.** Keep the model (`State`, `Msg`, `update`, formatting helpers) free of `pkg/ui` and test it with plain unit tests. `draw` takes the model and `mut v: ui.View<Msg>`. A real window uses `ui.app.Runner.open<ui.app.Main, Msg>()`, `defer r.close()`, and `r.next(mut state, setup, draw, update)`; `setup` calls `sh.window_with(ui.app.MAIN, title, spec)`, `sh.on_change({ info => ... })`, `sh.every("frame", std.time.Duration { ns: FRAME_NS }, .Tick)`; `update` gets `mut cmds` and calls `cmds.quit()`. `main` wraps it in `provide { std.sys.Host, std.tasks.PoolTasks, ui.WindowHost }`. Manifest: `deps: [Dep { name: "ui", source: .Blood, allow_ffi: true }, Dep { name: "ui.app", source: .Blood, allow_ffi: true }]`.

Headless interaction test: `let w = ui.Scene.open<Msg>(256, WIDTH, HEIGHT)`, `ui.FakeShell {}`, a small `struct Host { p: Model }` with `impl ui.App<Msg> for Host { fn draw ...; fn on ... }`, then `w.input(mut h, .Down { x, y })`, `.Up { x, y }`, `.Tick { now_ns: ... }`; settle animation with a loop of `w.invalidate()` + `w.step(h, mut sh, ui.OutlineText {})`. Find a node's box with `ui.key("root").child("mode").child("custom")` and `w.rect_of(id)`. Canvas leaves: `v.canvas("paint", ui.Size { w, h }) { mut c, t => ... }`; animation values: `v.spring(name, target, ui.motion.MORPH)`.

**WASM and host-owned memory (e.g. a game engine).** A single `@repr(C)` struct holds all state (buffer, pixels, audio, input data) so the host can allocate one zeroed block and call one export; no allocator is needed. `@repr(C)` only on host-shared data; small value structs use `@derive(Copy)`. Export: `@export("tick") pub fn tick(mut g: G, keys: u32, turn: f32)` with manifest `ffi: .Some { value: Ffi { symbols: ["tick"] } }` (or `ffi: Ffi { symbols: ["tick"] }`). Build: `blood build doom.tick --target wasm32-unknown-unknown --emit cdylib --opt z --symbols -o raw.wasm`, with `BLOOD_WASM_LD=/path/to/wasm-ld` and `BLOOD_CPU=-mno-simd128`; post-process with Binaryen (`wasm-opt -Oz`). Useful primitives: `@overflow(wrap)` on wrapping index/PRNG arithmetic, `@inline(never)`/`@inline(always)`, `b"PLAY"` byte-string literals, `'d'` char literals in integer context, `~` bitwise NOT, numeric `_` separators, `std.num.min/max`, `std.f32.*`. Hot tables beat per-entity code: keep monsters, weapons and doors as data tables.

**Vendoring a package as a last resort.** Fetched packages build with inline assembly disabled; when a `.Blood` package cannot build as fetched (for example `pkg/ui` on Linux uses inline asm), copy the package into the repo `pkg/` and add `workspace.blood`: `Workspace { members: [".", "pkg/**"] }`. Dependencies then resolve to the local members by name. Document why the copy exists and when to delete it (`blood-transfusion` / `senn-waybar` style). Do not use this for ordinary pure-Blood packages.

**Retained UI and edit tapes (`clots`, experimental; stock `ui` stays the standard).** Generated, high-performance UIs can keep their own records instead of redrawing: identify each element with `Handle { slot, generation }` (reusing a slot bumps the generation, so a stale event cannot reach a new row); after a change, record only the edits in a `Tape` (`Begin { revision }` ... `Commit`, strings kept as `Span { at, len }` in one byte buffer); reject an unsealed/empty/revision-0 tape before applying it. `turn` returns an explicit outcome (`Ok`, `Invalid` = malformed tape, nothing changed, last frame stays good; `Rebuild` = start a new loop with a full tape), and delivery retry is a separate flag (`needs_delivery`/`retry`). Refuse unsupported shapes by name (`LayoutRefusal`, `WindowPolicy`, `WindowSite.resolve`) instead of guessing. This pattern is for custom engines; normal rows should still use `ui.app.run`/`Runner` + `draw`/`on`.

**Differential oracle tests and refusal docs.** For optimized code, keep a simple hand-written reference and run both through the same steps; compare external results after every step (draw commands, accessibility nodes, hit-test results, text on screen). Run the check once with a deliberate bug to prove it fails, and count work per change at two sizes (e.g. 100 vs 10,000 rows) before claiming O(1) behavior. When a tool or generator supports only a subset, return named refusals and list the unsupported shapes and known defects in the docs (rank them by how many real cases need them).

**Pure hot-path libraries (`blood-xxh3`).** Pure packages use `Package { caps: [] }` and no FFI. Keep hot paths free of heap work: fixed arrays (`[u8; 192]`, `[u64; 8]`) and slices (`data: [u8]`, `mut dst: [u8]`), with `Bytes`/`Vec` only for variable-length data. Byte helpers: `std.bytes.load_u64_le`, `load_u32_le`, `load_u64_be`, `store_u64_le_slice(mut dst, off, v)`, `store_u64_be_slice`, `std.bytes.eq`, `.swap_bytes()`, `.rotate_left(n)`, and `.mul_wide(other) -> std.u64.Wide { lo, hi }`. Copy with `std.slice.copy_bytes(mut dst[..], src)` or `std.slice.to_vec(slice)`; SIMD copies use `std.simd.u8x32.load(src, off)` and `.store(v, mut dst, off)`. Put `@inline(always)` on tiny helpers (or `@inline(never)` on a cold fallback) and `@overflow(wrap)` only where wrapping is intended. A streaming state struct stores inline buffers and spills to `Vec<u8>` only above a limit. `update(mut h, bytes)` and `reset(mut h)` mutate, while `finish(h) -> u64` takes a read borrow so it is non-destructive and `.clone()` forks the stream; implement `std.Default` and `std.hash.Hasher` (`update(mut h, bytes)`, `finish(h)`). Digest values derive `Copy, Eq, Ord, Hash, Default`, have `to_be_bytes`/`from_be_bytes`, `write_be_into(mut out)`, `impl std.Show { fn show(d, mut s: str) }`, and constants like `pub const Digest128.BYTES: u64 = 16`. Error enums derive `Copy, Eq, Show`. Tests compare official reference vectors, every boundary length, and every chunk split; `bench_tests.blood` holds `pub fn bench_x(mut b: std.perf.Bencher) -> u64` functions using `b.set_bytes_per_iter(n)`, `while b.step()`, and `.black_box()`. `blood-lint.json` can set `{"lexicon": true}`.

**Multi-process runtimes and binary framing (`blade`).** One binary can host several roles: `main` dispatches on `std.os.args()[0]` (`serve`, `cell`, `fleet`, `egress`) and wraps `run()` in `provide { std.sys.Clock.Live, std.sys.SystemEnv, std.sys.SystemFs, std.sys.Net.Live, std.sys.Poll.Live, std.sys.SystemProcess, std.sys.Random.Live, std.sys.SystemStdio, std.sys.Unix.Live, std.sys.Dns.Live, std.sys.TlsRoots.Live, std.tasks.PoolTasks }`. Workspaces can use glob members (`members: ["pkg/*", "vendor/*"]`) with per-capability grants, and each package lists narrow dependency caps (`wire` has `caps: []`). Length-prefixed frames: write `Bytes.push_u32_be(total_len)`, `push_u32_be(head_len)`, `push_str(head)`, `push_bytes(payload)`; read with `std.bytes.Reader.new(input)` and `.u32_be()`, check `MAX_HEAD`/`MAX_PAYLOAD` bounds before buffering, return `.None` for an incomplete frame, fail a typed `BadFrame {}` for lying lengths or a non-object JSON head, then `input.consume(total)` and take payload with `.to_vec()`. Test every split point of concatenated frames and every bad length field. Resource owners use `pub linear struct`, `push_linear(move p)` and `match move v.swap_remove(i)`; poll loops use `std.sys.Poll.register_fd(mut poller, fd.borrow(), std.sys.Token { raw: port }, interest)` with `std.sys.Interest.of(.Readable).with(.Writable)`. File logs use `std.sys.Fs.read_at(fd, off, len, mut bytes)?`, `std.sys.Fs.size(fd)?`, and `std.BTreeMap<u32, u64>`. A hand-written hex loop keeps tests native-free when `std.enc.push_hex` needs native execution and would keep VM tests out.

**Protocol libraries and conformance (`blood-mcp`).** Keep the library at `.` and integration members (for example `conformance`) in `workspace.blood` grants; `Package.test_deps` can point at Git test helpers. For a library whose public API is the product, `blood-lint.json` `{"allow":["unwired_export"]}` silences that rule. Every README code example gets a matching `test "readme: ..."` in `readme_tests.blood` that drives the real entry points (`handle`, `serve_stdio` under `std.sys.Stdio.Capture`, `serve_http` on a local listener). Generated checked-in files (`assets.blood`) come from a small embed program (`blood run mcp.embed.main -- --namespace NAME -o assets.blood dirs...`); a test calls `embed.check(...)` against the files on disk so stale output fails. External suites use `if !testcontainers.available() { return }`, `@timeout(ms: 900000)`, and run a server in a `fork` task cancelled inside `scope`. Wire structs use `@derive(std.Json)` with `@std.Json(rename: "inputSchema", raw: true, omit_empty: true)` and `@std.Json(tag: "type")` on tagged enums. Derive plugins use `@deriver(..., outputs: ["layer {T}.Tools"])`, `@budget(max_steps: 5_000_000)`, `std.meta.Schema`, `quote { ... }`, and refuse unsupported shapes with `std.meta.Refused { field, reason }` / `DerivePlan.Refuse`.

**Other verified 0.0.20 calls seen in these apps:** `std.sys.Stdio.{write_out,eprintln,is_tty,read_in}`, `std.sys.Env.var`, `std.sys.Clock.now`, `std.u64.MAX`, `std.bytes.Bytes.into_str_lossy(move b)`, `str.ascii_lower_str()`, `std.enc.hex_decode_vec(hex)`, `std.crypto.hkdf_sha256_expand_into(prk, info, mut out)?`, `std.sys.SocketAddr.parse_ip(host, port)` and `.from_dns(std.sys.Dns.resolve(host)?, port)?`, `http.WsConn.connect(url, [], .None, config)?` under `provide { http.DnsLookup }`, `std.sync.Channel.unbounded<T>()` with `Channel.release(move ch)` after the channel is dropped, `std.time.Duration { ns: N }`.
Additional verified calls: `std.bytes.Reader.new(bytes).u32_be()`, `Bytes.consume(n)`, `std.bytes.load_u64_be`, `store_u64_be_slice`, `std.perf.Bencher` (`set_bytes_per_iter`, `step`, `black_box`), `std.simd.u8x32.load`/`store`, `std.slice.copy_bytes`, `std.sys.Fs.read_at`/`size`, `std.sys.Poll.register_fd`, `std.sys.Interest.of(.Readable).with(.Writable)`, `std.text.from_utf8_slice`, `DirEntry.hidden`, `std.enc.push_hex` (native-only), `@std.Json(rename/raw/omit_empty)`, `@deriver`, `@budget`, `std.meta.Schema`, `quote {}`.

## 5. Categories (46, 4243 rows)

| category | focus | rows |
|---|---|---|
| `basics` | variables, functions, if/else, loops, match, tuples | 117
 |
| `collections` | `Vec`, `Map`, `Set`, transforms | 114
 |
| `strings` | chars/bytes, parsing, split/join, string ops | 112
 |
| `data_modeling` | structs, methods, enums, `@derive(Copy)`, struct update | 125
 |
| `generics` | generic structs/fns, higher-order functions, closures | 113
 |
| `errors` | `Option`, `try`/`catch`, `?`, custom failure types | 120
 |
| `json` | `@derive(std.Json)`, `Cursor`, pretty printing | 116
 |
| `concurrency` | `all`/`race`, `Tasks.Deterministic`, `par_map`, `with_timeout` | 121
 |
| `advanced` | arena slices, `Bytes`, `defer`, recursive enums | 110
 |
| `algorithms` | search, recursion, primes, gcd, `sort_by_key` | 124
 |
| `io_files` | MemFs round-trips, dir listing, path join | 120
 |
| `apps` | todo store, word frequency, JSON config, log parser, bounded LRU cache (`pkg/cache`) | 120
 |
| `parsing` | INI, CSV quotes, recursive-descent expression evaluator | 115
 |
| `encoding` | hex, base64, BLAKE3, FNV-1a/CRC32, `bind.Pack` binary codec | 113
 |
| `time_math` | civil dates, RFC 3339 timestamps, floats, integer parsing | 96
 |
| `sync` | `Mutex`, `Atomic`, `Channel` | 121
 |
| `filesystem` | `walk_dir`, atomic writes + `TempDir`, path tools | 111
 |
| `views_ownership` | views vs clones, `move`/`take`/`replace`, `defer`/`errdefer`, arena | 114
 |
| `data_structures` | binary min-heap, `OrderedMap`, ring buffer, `BTreeMap`, `BitSet` | 103
 |
| `traits` | derived `Eq/Ord/Show/Hash`, `std.Default` | 117
 |
| `testing` | `@budget(max_heap_allocs: 0)`, seeded tests | 112
 |
| `services` | `provide` layers: `Clock.Fixed/Test`, `Env.Test`, `Stdio.Capture` | 115
 |
| `ui` | `pkg/ui` headless: counter, toggle, row/col layout, list, `app_entry`, `ui.kit`, `text_field` | 105
 |
| `tui` | `pkg/tui`: counter, todo counters, row layout, `TextInputState`, `confirm_dialog`, `TableState` | 108
 |
| `cli` | manual argv parsing, `@derive(cli.Command)`, subcommands, stdin lines, `Process.run_status`, `StdoutWriter` | 107
 |
| `formats` | `pkg/toml` read/edit, `pkg/csv` cursor, `pkg/regex`, `pkg/semver`, `pkg/md`, `pkg/config` layers | 123
 |
| `logging` | `std.Log.Null`, `std.log.Level`, fields, trace ids / `traceparent` | 107
 |
| `text_data` | `std.url` parse/decode, `std.mime`, `std.Uuid` v7, `std.text` width/fold | 117
 |
| `crypto` | `std.crypto` SHA-256 / HMAC / HKDF, `std.Redacted` | 113
 |
| `numeric` | `std.u64` bit intrinsics (popcount, rotate, carry), `std.bigint.BigInt` | 115
 |
| `random` | `std.rand.seeded` SplitMix64 RNG, `Rng.below`, `Rng.shuffle` | 105
 |
| `compression` | `std.compress.{gzip,deflate,zstd}` round trips, bounded decode, error enums | 49
 |
| `simd` | `std.simd` `u8x16`/`u16x16`/`f32x8` chunks, masks, dot product, reduce | 45
 |
| `generative_testing` | `std.Tape` replay, `std.gen.open` service, `sometimes` events, `check_exact` | 40
 |
| `performance` | `std.perf` heap counters, `Span` deltas, `Bencher` fixed batches, `ratio_ci_95` | 39
 |
| `float_math` | `std.f64` hypot/atan2, lerp/smoothstep/clamp, exp/log/pow, rounding/bits | 41
 |
| `unicode_text` | `std.text` graphemes/width/fold, `std.utf16` surrogate round trips | 52
 |
| `ffi` | `std.ffi` CStr, `StringPool`, `CSize`, null ptrs, `@export` C ABI fns | 46
 |
| `low_level` | `std.buf`, `std.cell.Cell`, `std.Worklist`, `std.IdSet` | 52
 |
| `data_formats` | `pkg/yaml`, `pkg/xml` scanner/entities, `pkg/cbor`, `pkg/msgpack` | 50
 |
| `exact_math` | `pkg/decimal` rounding/allocate, `pkg/rational`, `pkg/uint` U128/U256 | 48
 |
| `text_search` | `pkg/fuzzy` ranking/positions, `pkg/diff` line edits/patches, `pkg/ansi` stripping | 45
 |
| `graph_algorithms` | `pkg/graph` BFS/DFS, Dijkstra, toposort/cycles, Tarjan SCC | 53
 |
| `routing` | `pkg/trie` radix maps, prefix routes, IP/CIDR longest-prefix tables | 52
 |
| `sketches` | `pkg/sketch` Bloom/Cuckoo/HLL/CountMin/Kll, `pkg/bitmap` dense/roaring | 49
 |
| `token_signing` | `pkg/merkle` inclusion proofs/root hashing, `pkg/jwt` sign/verify/expiry | 53
 |

### API cheat sheet (verified on Blood 0.0.20)

- **cli:** `cli.parse<T>(argv: Vec<str>) fails { cli.Usage }`, `cli.describe<T>(name) -> cli.Spec`,
  `cli.help(spec, cli.ROOT_CMD, cli.HelpLevel.Long) -> str`. Struct fields take
  `@cli.Command(positional: true, short: "n", default: "1", help: "...")`; enum variants are
  subcommands with struct payloads. `std.io.StdinLineReader.new(std.io.Options.default())`,
  `.next_line()? -> Option<str>` (needs `std.sys.Stdio`, fails `IoError | Malformed | TooLong`);
  `std.sys.Stdio.Capture.feed_text("...")` in tests.   `std.sys.Process.run_status(cmd)` needs
  `std.sys.Process` + `ffi: Ffi {}`, returns `Output { status, stdout, stderr, timed_out, elapsed_ms }`.
  `cli.run_as<T>(name, version) { command => ... } -> u8 needs { std.sys.Env, std.sys.Stdio }`
  parses argv + env and reports `--help`/`--version`/usage; `cli.run<T>(body)` also needs
  `std.sys.Process`; `cli.try_parse_env_as<T>(name, version) -> T needs { Env } fails { cli.Usage }`;
  `cli.report(usage) -> u8` prints help/usage. `@cli.Command` field attrs: `positional`, `short`,
  `long`, `default`, `env`, `value_name`, `hidden`, `help`; on the enum/header: `name`, `about`,
  `after_help`, `version`. A field typed as another `@derive(cli.Command)` struct flattens that
  struct's options (shared `Common` struct pattern).
- **process/workspace:** `std.sys.command(program)` makes a `Command` with fields `args`, `cwd`,
  `env`, `stdout`, `stderr`, `timeout_ns`; `std.sys.run_batch(cmds, width)? -> Vec<std.sys.Output>`
  runs children with bounded width (`Output` fields: `status`, `stdout`, `stderr`, `timed_out`,
  `elapsed_ms`); `std.sys.Process.self_path()? -> str`, `std.sys.Fs.resolve(path)? -> str`.
  Needs `std.sys.Process` on the native engine (add `ffi: Ffi {}` to the draft
  manifest when the pipeline reports a host-effect or FFI refusal). `workspace.blood`:
  `Workspace { members: [".", "e2e"] grants: [Grant { via: ["http"], caps: [.Clock] }] }`;
  workspace member dep: `Dep { name: "x", source: .Path { path: ".." }, caps: [...] }`.
- **effects (bundles/services):** `pub bundle Online = { std.sys.Net, std.sys.Dns, std.sys.Clock }`;
  helpers write `needs { Online }`. Custom seam: `pub service Voice { fn json() -> bool; }`,
  `pub layer Voice.Person: Voice { fn json() -> bool { false } }`; root picks
  `provide { Voice.Program } { ... }` in `main`, tests pick their own layer. `provide` takes bare
  layers (`provide { S.Layer }`); `provide { S = L }` only to disambiguate two services.
- **sync/channels:** `std.sync.Channel.unbounded<T>()` (also bounded via `Channel.new<T>(cap)`),
  `fork { ... }` inside `scope { ... }`, `Task.join_ok(move t)` for infallible forks (fallible
  tasks use `Task.join` and a match), `Channel.release(move ch)` after the channel is dropped.
- **toml:** `toml.parse(text) -> Value fails { toml.Error }`, `doc.get_str/get_int/get_bool -> Option`,
  `toml.set_value(text, path, raw) fails { toml.EditError }` (`.Parse | .NotFound | .Conflict`),
  `toml.format(text) fails { toml.Error }`.
- **csv:** `csv.Options.rfc4180()` / `.tsv()`, `csv.Cursor.new(bom_len, 1)`,
  `cur.next_record(data, opts, mut rec)? -> Option<Row>`, `rec.len()`, `rec.field(i) -> [u8]`
  (convert with `std.bytes.to_str(...)?`), `csv.Error.{UnclosedQuote,BareQuote,TrailingAfterQuote,FieldTooLarge,TooManyFields}`.
- **regex:** `regex.Matcher.compile(pat, regex.CompileOptions {}) fails { regex.Refused }`,
  `regex.find(m, hay) -> Option<Span { lo, hi }>`, `regex.find_all(m, hay)`, `m.captures(hay)`,
  `caps.text(hay, 1)`, `m.matches(s)`.
- **semver:** `semver.VersionReq.parse(s)` / `semver.Version.parse(s) fails { semver.Error }`,
  `req.matches(ver)`, `va.cmp_precedence(vb) is .Greater`.
- **md:** `md.to_html(s)`, `md.to_html_with(s, md.Options.gfm())`, `md.to_ansi(s, width)`.
- **logging:** `provide { std.Log.Null } { ... }`, `std.Log.enabled(.Info, "")`,
  `std.Log.info("msg", [.Str("k", "v"), .Uint("n", 3u64)])`, `std.log.Level.{as_str,severity}`,
  `std.log.TraceId.from_u64s/from_hex/to_hex`, `std.log.SpanContext { trace_id, span_id, flags }`,
  `.to_traceparent() -> Option<str>`, `std.log.parse_traceparent`.
- **text_data:** `std.url.parse(raw) fails { std.Malformed }` → `Url { scheme, host, port, path, query, fragment }`,
  `std.url.decode_component(s, mut out) fails { std.Malformed }`, `std.mime.from_extension/from_path -> Option<str>`,
  `std.Uuid.v7_from(ms, rand_a, rand_b) -> Uuid`, `.text() -> str`, `.version() -> u8`,
  `std.Uuid.parse(s) fails { std.Malformed }`, `std.text.str_width/grapheme_count/eq_fold`.
- **crypto:** `std.crypto.sha256(bytes) -> [u8; 32]`, `hmac_sha256(key, data)`, `hmac_sha256_verify`,
  `hkdf_sha256_extract(salt, ikm)`, `hkdf_sha256_expand(prk, info, len) fails { std.crypto.HkdfError }`,
  `std.Redacted.new/expose/into_inner/eq_str` (Show prints `<REDACTED>`).
- **btree:** `std.BTreeMap.new<K, V>()`, `.insert(mut, k, v)`, `.keys_cloned()`,
  `.range_cloned(lo, hi)` with `std.Bound<T>.Included { value } | Excluded { value } | Unbounded`.
- **tasks:** `std.tasks.with_timeout(std.time.millis(n)) { ... }` raises `std.tasks.Timeout {}`;
  `std.tasks.sleep(std.time.millis(n)) fails { Cancelled }`.
- **rand:** `std.rand.seeded(seed) -> Rng`, `rng.next() -> u64`, `rng.below(n) -> u64`,
  `rng.unit() -> f64`, `rng.range_u64(lo, hi)`, `rng.shuffle(mut xs)` (Vec auto-borrows).
- **numeric:** `std.u64.{popcount,leading_zeros,trailing_zeros,rotate_left,rotate_right,swap_bytes,reverse_bits,add_carry,sub_borrow,bit,mask_below,clear_lowest}`;
  `std.bigint.BigInt.{one,zero,from_u64,parse,to_str,bit_len,add,sub,mul,div,rem,div_rem,pow,shl,shr,to_u64_checked}`.
  Unary `!` is not an operator on integers — use `std.u64.MAX ^ mask`.
- **bind:** `@derive(bind.Pack)` on structs/enums, `bind.Pack.pack(v, mut out.items)`,
  `let r = bind.reader(src)?`, `let v: T = bind.Pack.unpack(src, mut r)?`, `bind.finished(src, r)?`.
- **cache (`pkg/cache`):** `cache.Cache.new<K, V>(cache.Config { max_entries: n })?`,
  `.put(k, v)`, `.get(k) -> Option<V>`, `.len()`, `.stats()` (`hits`, `misses`, `inserts`, `evicted_capacity`).
- **config (`pkg/config`):** `config.Loader.new().with_defaults(move pairs).with_dotenv_str(text, ".env").with_override_pairs(move pairs)`,
  `.finish()? -> config.Snapshot`, `snap.require<str>("KEY")?`, `snap.require<u64>("PORT")?`, `snap.get<T>(k)? -> Option<T>`.
  Manifest: `deps: [Dep { name: "config", source: .Blood, caps: [.Env, .Fs] }]`. Functions that hand `Vec<(str, str)>`
  to the loader must take it as `move` and be called with `move`.

Add new categories by writing `examples/<category>/<slug>.json` and running
`add` — the pipeline creates `dataset/<category>.jsonl` on demand. Keep
`slug`s unique inside a category and `category` names short `lower_snake_case`.

## 6. Housekeeping & spot-check duties (every agent)

Every agent that adds rows owns the cleanliness of its batch:

1. **No scratch in the repo.** Drafts go straight to `examples/<cat>/<slug>.json`.
   If you need a probe package or temp file, put it under `%TEMP%` (or `/tmp`) and
   delete it before you finish. Never leave `drafts_*`, `_probe*`, `*.tmp` or stray
   binaries in the repo. `out/` and `.blood/` are git-ignored and stay uncommitted.
2. **Sync check.** `examples/` and `dataset/` must match 1:1 — one example JSON per
   appended row, same `category`/`slug`. Verify before committing:
   `find examples -name '*.json' | wc -l` equals `cat dataset/*.jsonl | wc -l`.
3. **Spot-check 5% of every batch (min 2 rows).** Pick rows at random from the batch and
   (a) re-run `./out/dataset-pipeline.exe validate <example.json>` on them, (b) read the
   appended `code` and `turns` in `dataset/<category>.jsonl` end-to-end: does the prompt
   describe exactly what the code does, is the code idiomatic (no dead code, no filler),
   are the tests meaningful (assert real behaviour, not `assert true`), is the difficulty
   label honest? Fix or drop anything weak.
4. **Duplicate check.** New `slug`s must not collide with existing ids in that category,
   and new examples should not duplicate the idea of an existing row. `add` enforces this
   mechanically: besides exact ids it refuses a draft whose code token set has Jaccard
   similarity `>= 0.90` with a row already in that category (or earlier in the batch),
   and a draft whose title or prompt token set (stop words removed) has Jaccard
   similarity `>= 0.85` with any row in any category (or earlier in the batch). Tune
   with `--dedupe-threshold F` / `--idea-threshold F` (0 disables that gate).
5. **Commit hygiene.** Commit in slices of ~100 new rows. `git status` must show only
   intended changes (`examples/`, `dataset/`, docs). Message format:
   `data: add N rows (<categories>) -> total M rows`. Push after each commit.
6. **Docs stay true.** If you add a category, change a gate, or hit a new toolchain
   limitation, update this file and `README.md` in the same commit.

## 7. Flags

| flag | effect |
|---|---|
| `--out DIR` | dataset directory (default `dataset`) |
| `--work DIR` | scratch + cache root (default `<TEMP>/blood-dataset-pipeline`). Safe to share between concurrent agents: each run gets its own `runs/run-<pid>-<nonce>/`, and `cache/` (locked deps, warm build store, `.locks/`) is guarded by advisory locks. `cache/` can be deleted at any time to reclaim disk. |
| `--dedupe-threshold F` | near-duplicate gate for `add`: refuse when code token-set Jaccard similarity with an existing row of the category is `>= F` (default `0.90`; `0` disables the similarity gate; `1.0` rejects identical token sets). |
| `--idea-threshold F` | idea near-duplicate gate for `add`: refuse when title-token or prompt-token Jaccard similarity with any existing row (all categories) or earlier batch row is `>= F` (default `0.85`; `0` disables the idea gate). |
| `--no-tests` | do not require a test block |
| `--strict-advice` | also fail on lint advice |
| `--keep-work` | keep this invocation's `runs/run-<pid>-<nonce>/` scratch directory |
| `--quiet` | suppress per-row output (summary still printed) |
| `--blood PATH`, `--cc PATH` | override toolchain discovery |

## 8. Troubleshooting

| message | cause / fix |
|---|---|
| `not a valid draft JSON` | missing required field or malformed JSON — the rest of the batch still runs |
| `duplicate id <cat>/<slug> already in dataset/<cat>.jsonl` | pick a new slug or remove the old row |
| `near-duplicate of <cat>/<slug> (code similarity X >= 0.9)` | the draft repeats an existing row's code; write a genuinely different example or, for a deliberate variant, raise the limit with `--dedupe-threshold` |
| `near-duplicate idea of <cat>/<slug> (title similarity X >= 0.85)` / `(prompt similarity X >= 0.85)` | the draft repeats an existing idea with a different implementation; pick a new task or, for a deliberate variant, raise the limit with `--idea-threshold` |
| `no test blocks found` | add `test "..." { ... }` |
| `test '...' Failed: assertion_failed: 4 != 5` | fix the assertion or the code |
| `test '...' refused: ... host effects require native execution` | add `"engine": "native"` (auto-retried once already) |
| `test '...' refused: ... runs VM fibers ... use --engine vm` | keep/remove `"engine": "native"` for that draft (VM fibers need `vm`) |
| `check: [load] rejected unbound_name: ...` | typo or missing import; diagnostics carry `file:line:col` |
| `check: [load] rejected duplicate_definition: ...` | a test name collides with a function name |
| `check: [check] rejected untyped_literal: ...` | annotate the binding or suffix the literal (`0u64`) |
| `lint: unwired_export` | call the `pub fn` from `main`, or make it `priv fn` |
| `lint: needless_clone` / `clone_in_loop` | remove the `.clone()` (read params borrow) |
| `lint: empty_catch_swallow` | return a non-empty fallback from the catch arm |
| `style: line N: trailing ';'` / `tab character` | remove the `;` / use 4 spaces |
| `blood pkg lock failed` | manifest typo or network needed for a new dep; check the manifest text |
| `test run produced no test choices` | the batch test binary failed to build — usually a compile error already reported by `check` |
- **compression:** `std.compress.gzip.{compress,compress_level,compress_into,decompress(bytes, max_out)?}`;
  `std.compress.deflate.{deflate,deflate_zlib,inflate(data, Options.default())?,inflate_zlib?,inflate_raw(data, max_out)?,adler32}`;
  `std.compress.zstd.{compress,decompress(bytes, max_out)?}`; failure enums `gzip.Error.{BadMagic,Corrupt,Truncated,ChecksumMismatch,OutputTooLarge}`,
  `deflate.Error.{Malformed,Truncated,OutputTooLarge,ChecksumMismatch,BlockLimit,UnsupportedDictionary}`,
  `zstd.Error.{BadMagic,Corrupt,OutputTooLarge,UnsupportedDict,DictMismatch,WindowTooLarge,ChecksumMismatch,Truncated}`.
  zstd `compress` can be larger than the input on short strings — only assert shrinkage on long repetitive text.
- **simd:** `std.simd.u8x16.{from_array,to_array,load,store,to_ascii_lower,in_range,select,sat_add,sat_sub,popcount,reduce_add,swizzle,alignr,udot,min,max}`,
  `std.simd.u16x16`, `std.simd.f32x8` (`mul`, `reduce_add`, `reduce_max`, `sqrt`, `fma`, `clamp`), `simd<bool, N>.bitmask() -> u32/u64`,
  `boolx16.{any,all,select_u8}`; combine masks with `|`/`&` then `.bitmask()`.
- **generative_testing:** `std.tape.fresh(seed)`, `std.Tape.replaying(draws)`, `std.Tape.replaying_strict(draws)`,
  `t.uint_span(lo, hi)`, `t.int_span`, `t.pick(n)`, `t.enter()`, `t.draws`, `t.rejected`; `std.tape.check_exact(t) -> Option<str>`;
  `std.gen.open(std.gen.State { tape: move t, events: [] })` + `provide { std.Gen.Memory(h) } { std.Gen.bool()/below(n)/range(lo,hi)/range_i64/bytes/any<T>/one_of(xs)/cursor()/reject()/is_rejected()/sometimes(label, cond) }`
  then `std.gen.close(move h)` -> `State { tape, events: Vec<SometimesEvent { label, hit }> }`; `std.Gen.from(|mut t: std.Tape| ...)`.
- **performance:** `std.perf.{heap_allocs,heap_bytes,steps,now_ns,buffer_copies,rss_bytes}()`,
  `std.perf.Span.begin()/end() -> SpanDelta { elapsed_ns, allocs, heap_bytes, rss_delta, hw, buffer_copies }`,
  `std.perf.Bencher.with_config(name, BenchConfig { warmup_batches, samples, fixed_batch_iters: .Some(n) })`, `b.step() -> bool`, `b.finish() -> BenchReport`,
  `std.perf.ratio_ci_95(cur, cur_ips, prev, prev_ips, scale) -> Option<RatioCi { ci_lo, median, ci_hi }>`.
- **float_math:** `std.f64.{sqrt,cbrt,pow,exp,exp2,ln,log2,log10,hypot,atan2,sin_cos,floor,ceil,trunc,fract,round,round_ties_even,abs,min,max,clamp,copysign,lerp,smoothstep,signum,rem_euclid,fma,is_nan,is_infinite,is_finite,to_bits,from_bits,to_f32}`.
- **unicode_text:** `std.text.{grapheme_count,next_grapheme,prev_grapheme,cluster_at,str_width,str_width_range,grapheme_width,eq_fold,scalar_at,from_scalar,is_char_boundary,from_utf8_slice,damerau_levenshtein,Builder}`;
  `std.utf16.{utf8_to_utf16,utf16_to_utf8_strict,utf16_to_utf8_lossy,is_high_surrogate,is_low_surrogate,surrogate_scalar}`;
  `std.bytes.{of_str,to_str(bytes)?,to_str_ascii,load_u64_le}`.
- **ffi:** `std.ffi.cstr_static(s) -> CStr` (`.len()`, `.to_str()?`, `.as_ptr()`), `CStr.from_str(s) needs { std.mem.Arena } fails { std.Malformed }`,
  `std.ffi.StringPool.new()/with_capacity/push(str) -> TextSpan { off, len }/get(span)/len()/clear()/view_of()`,
  `CSize.from_u64/to_u64`, `Ptr.null<T>()`/`MutPtr.null<T>()` (`.is_null()`, `.raw()`); `@export("name") pub fn f(...)` needs `ffi: Ffi {}` in the manifest.
- **low_level:** `std.buf.{new<T>,filled<T>(n, x),len,get,set(mut,i,x),swap(mut,i,j),push,pop,slice_mut,slice,view_of,truncate,clear}`;
  `std.cell.Cell.new<T: Copy+Storable>(v)` (`.get/.set/.replace/.into_inner`); `std.Worklist.{new,push,pop,mark_seen,has_seen,len,seen_len,is_empty,clear}`; `std.IdSet.{new,insert,remove,contains,len,is_empty}`.
- **yaml (`pkg/yaml`):** `yaml.parse(text) fails { yaml.Error }`, `doc.root_id()`, `doc.get(map, key)`, `doc.kind(id) is yaml.NodeKind.{Doc,Map,Seq,Scalar,Alias}`,
  `doc.child_count(id)`, `doc.pair_count(id)`, `doc.at(seq, i)`, `doc.as_str/as_u64/as_i64/as_bool/as_f64`, `doc.to_events()`, `yaml.emit(doc)`, `yaml.parse_all`;
  `yaml.Error { kind, line, col, offset, msg }`. `doc.at` returns `Option<NodeId>`; `as_str` returns `Option<str>`.
- **xml (`pkg/xml`):** `xml.Scanner.new()`, `s.push(bytes_view)`, `s.finish()`, `s.next()? -> xml.Step.{Token{token},NeedMore,Eof}`,
  `token.kind is xml.TokenKind.{Text,StartTag,EndTag,EmptyTag,Comment,Cdata,Pi,Declaration}`, `token.named(buf, name)`, `token.attr(buf, name) -> Option<Attribute>` (`.value(buf)`),
  `s.buffer()`, `xml.decode(bytes)`, `xml.escape_text(mut std.bytes.Bytes, str)`, `xml.escape_attr`.
- **cbor (`pkg/cbor`):** `cbor.Encoder.new()` (`.map(len)/.array(len)/.text(str)/.u64/.i64/.bytes/.bool/.null/.tag/.finish()`),
  `cbor.Decoder.new(bytes, cbor.Options.standard())` (`.array(bytes)?`, `.u64(bytes)?`, `.expect_end()?`),
  `cbor.Doc.parse(bytes) fails { cbor.Error }` (`cbor.Error { at, fault }`), `doc.root()`, `doc.get_text(root, bytes, key) -> Option<NodeId>`, `doc.as_u64(node)`, `doc.as_str(node, bytes)`.
- **msgpack (`pkg/msgpack`):** `msgpack.Writer.with_capacity(n)/new()`, `.write_map_len(len: u32)`, `.write_str(s)?`, `.write_uint64(v)`, `.finish() -> Vec<u8>`;
  `msgpack.Reader.new(bytes)?` (`.read_map_len()?`, `.read_str()?`, `.read_uint64()?`, `.read_raw_value()?`, `.expect_end()?`);
  `msgpack.Doc.decode(bytes)?` (`doc.root()`, `doc.get(root, key)`, `doc.as_uint64(node)`, `doc.as_str(node)`); `msgpack.Error { at, fault }`.
  A 2-entry map `{id: 42, label: "pong"}` encodes to 16 bytes (header `0x82`).
- **decimal (`pkg/decimal`):** `decimal.Decimal.parse(s) fails { std.Malformed, std.Overflow }`, `from_u64`, `checked_add/checked_sub/checked_mul/checked_div`,
  `round_dp_with(dp: u8, decimal.Rounding.HalfEven)`, `rescale_exact(dp)`, `mul_rounded(b, dp, rounding)`, `allocate(amount, weights: [u64], scale: u8)? -> Vec<Decimal>`,
  `to_str()`, `sum`; `Rounding.{HalfEven,HalfAwayFromZero,HalfTowardZero,TowardZero,AwayFromZero,Ceiling,Floor}`.
- **rational (`pkg/rational`):** `rational.Rational.from_ratio(n: i64, d: i64) fails { std.DivByZero }`, `zero()/one()`,
  `.add/.sub/.mul/.div/.recip()?/.pow(i32)?/.floor()/.ceil()/.neg()/.cmp -> Ordering/.to_ratio_i64() -> (i64, u64) fails { std.Overflow }/.to_str()/.is_one()`.
- **uint (`pkg/uint`):** `uint.U128.from_u64`, `.MAX/.ZERO/.BITS`, `parse_bytes_radix(bytes, 16u32)?`, `parse_hex(s)?`, `parse_dec(s)?`,
  `checked_add(y)?` (fails `std.Overflow`), `wrapping_add`, `mul_wide(U128, U128) -> U256`, `isqrt`, `bit_len`, `bit(i)`, `shr/shl`,
  `format_dec_into(mut [u8; 40])? -> u64`; `U256.{from_u64,zero,from_limbs,to_limbs() -> [u64; 4],low_u64,limb(i),shr,mul_wide -> U512,to_u64_checked()?}`,
  `U512.div_rem_u256(divisor)? -> (U256, U256)`.
- **fuzzy (`pkg/fuzzy`):** `fuzzy.Matcher.new(fuzzy.CaseMode.Smart)` (also `.Sensitive`, `.Insensitive`),
  `m.score_only(needle_bytes, hay_bytes) -> Option<i64>`, `m.match_indices(...) -> Option<Match { score, positions: Vec<u64> }>`,
  `m.rank_lines(query: str, lines: [str], limit: u64, fuzzy.QueryMode.Fuzzy)` (or `.Exact`) -> `Vec<Ranked { index, score }>`.
- **diff (`pkg/diff`):** `diff.diff_lines(a: [u8], b: [u8]) -> Vec<diff.Edit { op: diff.EditOp.{Equal,Delete,Insert}, a_start, a_len, b_start, b_len }>`,
  `diff.stats(edits) -> diff.Stats { added, deleted, equal }`, `diff.group_hunks(edits, context) -> Vec<Hunk>`,
  `diff.format_unified(a, b, label_a, label_b, context) -> std.bytes.Bytes` (zero bytes when identical),
  `diff.apply_unified(base, patch) -> std.bytes.Bytes fails { diff.PatchError.{NotAPatch,BadHunk{at},Mismatch{at},MultiFile{at}} }`.
- **ansi (`pkg/ansi`):** `ansi.is_control(b, at)`, `ansi.find_control(b, from, to) -> u64` (returns `to` when none),
  `ansi.sequence_end(b, at) -> u64`, `ansi.strip_into(b, mut pending: Pending, mode: Strip, mut dst: std.bytes.Bytes)`;
  `Pending.{None,Osc,UntilSt}`, `Strip.{All,KeepPairs}`. Build ESC bytes with `Vec<u8>.push(0x1Bu8)`.
- **graph (`pkg/graph`):** `graph.DiGraph.with_capacity<N, E>(nodes, edges)`, `.add_node(weight)? -> NodeId`, `.add_edge(from, to, weight)? -> EdgeId`,
  `.bfs(start)?`, `.bfs_tree`, `.dfs_preorder`, `.has_path(a, b)?`, `.connected_components`, `.tarjan_scc() -> Components` (`len()`, `component(i) -> [NodeId]`, `same_component(a, b)?`, `to_vecs()`),
  `.toposort()? -> Vec<NodeId>` (fails `graph.Error.Cycle { node }`), `.is_acyclic()`, `.dijkstra_u64_to(start, goal)? -> Option<PathU64 { cost, nodes }>`,
  `.dijkstra_distances_u64`, `graph.CsrDiGraph.from_edges(n, [(NodeId, NodeId)])?`, `graph.NodeId.index(id) -> u64`;
  `graph.Error.{InvalidNode,InvalidEdge,CapacityExceeded,Cycle,NegativeWeight,NonFiniteWeight,NegativeCycle,DistanceOverflow}` (field variants carry `node`/`edge`/`node_count`/`edge_count`).
- **trie (`pkg/trie`):** `trie.RadixMap.new<V>()`, `.insert_str(key, val)` (returns `()`), `.get_str(key) -> Option<view V>`, `.longest_prefix_str(key) -> Option<(u64, view V)>`,
  `.remove_str(key) -> Option<V>`, `.contains_str(key)`, `.len()`, `.is_empty()`; `trie.IpTable.new<V>()`, `.insert(trie.IpNet.parse("10.0.0.0/8")?, val)`,
  `.longest_prefix_view(std.sys.IpAddr.parse("10.1.2.3")?) -> Option<view V>`, `.len()/.len_v4/.len_v6`;
  `trie.IpNet.{parse,parse_strict,prefix_len() -> u8,contains(ip),contains_net}`; `trie.Error.{InvalidPrefixLen{len,max},NonZeroHostBits,MalformedCidr{at}}`.
- **sketch (`pkg/sketch`):** `sketch.Bloom.with_fpr(expected, fpr, seed)?` (`.insert_bytes/.contains_bytes/.insert_u64/.contains_u64/.to_bytes()/.from_bytes(b)?/.estimate_count()/.is_empty()`);
  `sketch.Cuckoo.with_fpr(cap, fpr, seed)?` (`.insert_u64(k)?/.contains_u64/.remove_u64 -> bool/.len()`);
  `sketch.HyperLogLog.new(precision: u8, seed)?` or `.with_error(rel, seed)?` (`.add_u64/.add_bytes/.estimate() -> f64/.is_empty()`);
  `sketch.CountMin.with_error(eps, delta, seed)?` (`.add_u64(k, count)/.estimate_u64(k)/.total_count()`);
  `sketch.Kll.new(k: u16, seed)?` / `.with_error(rank_err, seed)?` (`.add(f64)?/.quantile(q)?/.rank/.count`);
  `sketch.Error.{InvalidParameter,IncompatibleSketch,FilterFull,EmptySketch,InvalidQuantile,InvalidSplitPoints,MalformedEncoding{at},CountOverflow}`.
- **bitmap (`pkg/bitmap`):** `bitmap.Dense.new()`, `from_range(start, end)?` (`[start, end)`), `from_words([u64])`, `.insert(bit) -> bool`, `.remove`, `.contains`, `.len()`, `.rank(x)` (count `<= x`),
  `.select(k) -> Option<u64>`, `.min()/.max() -> Option<u64>`, `.next_set`, `.to_vec()`, `.union/.intersection/.difference/.symmetric_difference`, `.union_with`, `.intersection_count`, `.is_disjoint/.is_subset`,
  `.insert_range/.remove_range/.flip_range`, `.encode()/.decode(bytes)?`; `bitmap.Roaring.new()`, `from_range(start, end)?`, `from_sorted([u32])`,
  `.insert(u32)`, `.insert_range(start: u64, end: u64)`, `.contains(u32)`, `.len()`, `.rank(u32)`, `.select(k) -> Option<u32>`, `.to_vec() -> Vec<u32>`,
  `.union/.intersection/.difference`, `.run_optimize() -> bool`, `.encode_portable()/.decode_portable(bytes)?`; `bitmap.Error.{UnexpectedEof,InvalidCookie,UnsupportedVersion,TooManyContainers,UnsortedKeys,InvalidOffset,InvalidContainerData,CardinalityMismatch,TrailingBytes,IndexOutOfRange,InvalidRange}`.
- **merkle (`pkg/merkle`):** `merkle.HashAlg.{Sha256,Blake3}`, `merkle.Tree.from_strs(alg, [str])`, `.root() -> Digest`, `.head() -> TreeHead { alg, tree_size, root }`,
  `.proof(index)? -> Proof`, `.len()`, `.leaf_hash(index)?`; `proof.verify(head, leaf_bytes)?`, `proof.verify_at(head, index, leaf_bytes)?`, `Proof.encode(p)?`, `Proof.decode(bytes)?`;
  `merkle.RootHasher.new(alg)` (`.push_leaf(bytes)/.push_leaf_hash(digest)/.root()/.head()/.len()/.reset()`), `merkle.root_from_strs(alg, leaves)`,
  `Digest.{from_hex(s)?,from_bytes(bytes)?,to_hex(d)}`, `merkle.Error.{EmptyTree,IndexOutOfRange,InvalidProofLength,AlgorithmMismatch,TreeSizeMismatch,LeafIndexMismatch,RootMismatch,InvalidDigestLength,InvalidHex,MalformedEncoding}`.
- **jwt (`pkg/jwt`):** `jwt.SigningKey.hs256(secret)?` (32-byte min; also `hs384`/`hs512`/`ed25519_from_array`), `jwt.VerifyingKey.hs256(secret)?`,
  `jwt.sign(jwt.Header.new(.HS256), claims, key)? -> str`, `jwt.sign_typed(header, payload, key)?`, `jwt.verify(token, vk, validation)? -> Token { header, claims, payload_json }`,
  `jwt.verify_claims(token, vk, validation)? -> VerifiedClaims`, `jwt.verify_typed<T>(token, vk, validation)?`,
  `jwt.Claims { iss, sub, aud, exp, nbf, iat, jti }` (all `Option`, default `.None`; `Audience.{Single(str),Many(Vec<str>)}`), `jwt.Claims.empty()`,
  `jwt.Header.new(alg)` / `.with_typ(alg, "JWT")` / `.with_kid(alg, kid)`, `jwt.Validation.new(alg, now: i64)` / `jwt.Validation { allowed_algorithms, now, leeway, require_exp, ... }`,
  `jwt.AlgorithmSet.only(alg)`, `jwt.Error.{MalformedToken,InvalidSignature,Expired{exp,now},NotYetValid{nbf,now},AlgorithmNotAllowed{actual},KeyAlgorithmMismatch{key,token},MissingClaim{claim},InvalidKeyLength{..},...}`.
