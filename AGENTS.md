# Agent quick reference — Blood dataset pipeline

Write a draft JSON, run the pipeline, fix what it reports. A row is appended to
`dataset/<category>.jsonl` only when **every** gate passes (input, check, lint,
style, tests). Nothing is validated after it is written.

## 1. The loop

```sh
# from C:/github/blood/dataset-pipeline
./out/dataset-pipeline.exe add my_draft.json              # validate + append
./out/dataset-pipeline.exe add drafts/*.json              # batch: one blood run per group
./out/dataset-pipeline.exe validate my_draft.json         # check only, nothing written
./out/dataset-pipeline.exe help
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
drafts are grouped by `(engine, manifest)` and each group gets a single
`blood lint` + `blood test` run (`blood lint` compiles the package first, so it
covers the `check` gate too and its compile diagnostics are reported as `check:`
failures). Drafts that fail lint are not test-run (they already fail), and drafts
whose tests are refused on one engine are tested together on the other engine in
one run. One draft per invocation is ~4–10 s. Malformed JSON in one file does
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
| `category` | yes | folder/file name under `dataset/` — use one of the existing 31 (table in §5) |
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

Available on 0.0.19: `toml`, `csv`, `regex`, `semver`, `md` (see the API cheat sheet in §5).
First lock of a new package runs `blood pkg lock` and is cached.

**`std.sys.Process` / `std.os.args()`:** `std.os.args()` needs `std.sys.Env` — run it
under `provide { std.sys.SystemEnv } { std.os.args() }` in `main`, and pass the argv
into a pure function. `std.sys.Process.run_status(cmd)` is `fails { std.sys.IoError }`
and needs `std.sys.Process`, which requires the native engine with `manifest: "ffi: Ffi {}"`.

**Not available on Blood 0.0.19 (do not draft):**
- `pkg/http` and anything depending on `std.url.UrlView`.
- `std.mime.sniff` / `std.mime.sniff_with` are `unbound_name` (use `from_path` / `from_extension`).
- `std.SlotMap` is not resolvable from user packages on 0.0.19 (probed as `std.SlotMap`,
  `std.slot_map.SlotMap` and bare `SlotMap` — all `unbound_name`); use `std.Map` / `std.BTreeMap`.
- `cli.help(...)` prints the `--version` *flag*, not the version string — assert on
  `"--version"` / the about text, or parse `--version` through `cli.run`.
- `provide { std.sys.Stdio } { ... }` in `main` is rejected (`unsupported construct: provide`).
  In `main` use `provide { std.sys.Stdio.Capture } { ... }`; elsewhere take
  `needs { std.sys.Stdio }` on a helper. `@derive(cli.Command)` functions get
  `SystemEnv`/`SystemStdio` for free.

## 5. Categories (31, 2308 rows)

| category | focus | rows |
|---|---|---|
| `basics` | variables, functions, if/else, loops, match, tuples | 78 |
| `collections` | `Vec`, `Map`, `Set`, transforms | 79 |
| `strings` | chars/bytes, parsing, split/join, string ops | 80 |
| `data_modeling` | structs, methods, enums, `@derive(Copy)`, struct update | 88 |
| `generics` | generic structs/fns, higher-order functions, closures | 74 |
| `errors` | `Option`, `try`/`catch`, `?`, custom failure types | 76 |
| `json` | `@derive(std.Json)`, `Cursor`, pretty printing | 73 |
| `concurrency` | `all`/`race`, `Tasks.Deterministic`, `par_map`, `with_timeout` | 79 |
| `advanced` | arena slices, `Bytes`, `defer`, recursive enums | 76 |
| `algorithms` | search, recursion, primes, gcd, `sort_by_key` | 83 |
| `io_files` | MemFs round-trips, dir listing, path join | 76 |
| `apps` | todo store, word frequency, JSON config, log parser, bounded LRU cache (`pkg/cache`) | 84 |
| `parsing` | INI, CSV quotes, recursive-descent expression evaluator | 73 |
| `encoding` | hex, base64, BLAKE3, FNV-1a/CRC32, `bind.Pack` binary codec | 71 |
| `time_math` | civil dates, RFC 3339 timestamps, floats, integer parsing | 71 |
| `sync` | `Mutex`, `Atomic`, `Channel` | 79 |
| `filesystem` | `walk_dir`, atomic writes + `TempDir`, path tools | 75 |
| `views_ownership` | views vs clones, `move`/`take`/`replace`, `defer`/`errdefer`, arena | 70 |
| `data_structures` | binary min-heap, `OrderedMap`, ring buffer, `BTreeMap`, `BitSet` | 71 |
| `traits` | derived `Eq/Ord/Show/Hash`, `std.Default` | 74 |
| `testing` | `@budget(max_heap_allocs: 0)`, seeded tests | 75 |
| `services` | `provide` layers: `Clock.Fixed/Test`, `Env.Test`, `Stdio.Capture` | 71 |
| `ui` | `pkg/ui` headless: counter, toggle, row/col layout, list, `app_entry`, `ui.kit`, `text_field` | 66 |
| `tui` | `pkg/tui`: counter, todo counters, row layout, `TextInputState`, `confirm_dialog`, `TableState` | 66 |
| `cli` | manual argv parsing, `@derive(cli.Command)`, subcommands, stdin lines, `Process.run_status`, `StdoutWriter` | 69 |
| `formats` | `pkg/toml` read/edit, `pkg/csv` cursor, `pkg/regex`, `pkg/semver`, `pkg/md`, `pkg/config` layers | 73 |
| `logging` | `std.Log.Null`, `std.log.Level`, fields, trace ids / `traceparent` | 69 |
| `text_data` | `std.url` parse/decode, `std.mime`, `std.Uuid` v7, `std.text` width/fold | 75 |
| `crypto` | `std.crypto` SHA-256 / HMAC / HKDF, `std.Redacted` | 72 |
| `numeric` | `std.u64` bit intrinsics (popcount, rotate, carry), `std.bigint.BigInt` | 75 |
| `random` | `std.rand.seeded` SplitMix64 RNG, `Rng.below`, `Rng.shuffle` | 67 |

### API cheat sheet (verified on Blood 0.0.19)

- **cli:** `cli.parse<T>(argv: Vec<str>) fails { cli.Usage }`, `cli.describe<T>(name) -> cli.Spec`,
  `cli.help(spec, cli.ROOT_CMD, cli.HelpLevel.Long) -> str`. Struct fields take
  `@cli.Command(positional: true, short: "n", default: "1", help: "...")`; enum variants are
  subcommands with struct payloads. `std.io.StdinLineReader.new(std.io.Options.default())`,
  `.next_line()? -> Option<str>` (needs `std.sys.Stdio`, fails `IoError | Malformed | TooLong`);
  `std.sys.Stdio.Capture.feed_text("...")` in tests. `std.sys.Process.run_status(cmd)` needs
  `std.sys.Process` + `ffi: Ffi {}`, returns `Output { status, stdout, stderr, timed_out, elapsed_ms }`.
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
   similarity `>= 0.90` with a row already in that category (or earlier in the batch).
   Tune with `--dedupe-threshold F` (0 disables the similarity gate).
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
