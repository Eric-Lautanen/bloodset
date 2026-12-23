# BloodSet

A curated, validated [Blood](https://github.com/anomalyco/blood) training corpus and the
Blood-native pipeline that produces it.

Every row is a self-contained, compiling, lint-clean Blood program with tests that actually
run and pass — validated **before** it is appended to a category file.

## Layout

| path | what |
|---|---|
| `dataset/<category>.jsonl` | the training corpus, one JSON object per line |
| `examples/<category>/<slug>.json` | draft sources — the single place to edit or add a row |
| `src/` | the validation pipeline (written in Blood, zero Rust) |
| `AGENTS.md` | the agent quick reference: schema, syntax rules, lint rules, API cheat sheet, workflow |
| `out/` | local build output (git-ignored) |

## Row format

Each JSONL row is:

```json
{
  "id": "basics/add_numbers",
  "category": "basics",
  "difficulty": "beginner",
  "title": "Add two numbers",
  "tags": ["basics", "functions"],
  "code": "namespace snip_basics_add_numbers\n\n...",
  "turns": [
    { "role": "user", "content": "Write `add(a: u64, b: u64) -> u64` ..." },
    { "role": "assistant", "content": "```blood\n...\n```" }
  ],
  "validation": {
    "check": true, "lint": true, "style": true,
    "warnings": 0, "advice": 0,
    "tests_passed": 2, "tests_failed": 0
  }
}
```

`code` is the complete compilable file (with its `namespace` line); the assistant turn wraps
the same code in a ` ```blood ` fence.

## Quick start

Requires Blood 0.0.19 (`blood` on `PATH`) and clang for native tests (`BLOOD_CC`).

```sh
BLOOD_CC="C:/Program Files/LLVM/bin/clang.exe" blood build -o out/dataset-pipeline.exe
blood test src/dataset_tests.blood        # pipeline unit tests (dedupe gates)
./out/dataset-pipeline.exe help            # usage, schema and gates
./out/dataset-pipeline.exe validate examples/basics/add_numbers.json
./out/dataset-pipeline.exe add examples/basics/add_numbers.json   # validate + append
```

The binary discovers `blood.exe` and clang on Windows automatically; elsewhere set
`BLOOD_BIN` / `BLOOD_CC` or pass `--blood` / `--cc`. When building the pipeline itself,
set `BLOOD_CC` to the LLVM clang if another clang (for example MSYS2's) comes first on
`PATH` — it cannot link against the MSVC toolchain.

## Adding rows

1. Write a draft JSON at `examples/<category>/<slug>.json` (schema in `AGENTS.md`).
2. Run `./out/dataset-pipeline.exe add examples/<category>/<slug>.json` (or pass many files
   in one batch — drafts are grouped so a batch costs ~1 s per row).
3. The row is appended to `dataset/<category>.jsonl` only if **all five gates pass**:
   input, `blood check`, `blood lint`, deterministic style, and `blood test`
   (at least one test, zero failures, zero refusals).
4. `add` also refuses duplicate ids and near-duplicate code: a draft whose code token
   set has Jaccard similarity `>= 0.90` with a row already in its category (or earlier
   in the same batch) is rejected. Tune with `--dedupe-threshold F` (0 disables the
   similarity gate; 1.0 only rejects identical token sets). It also refuses a
   near-duplicate idea across **all** categories: a draft whose title tokens or prompt
   tokens (lowercased words, common stop words removed) have Jaccard similarity
   `>= 0.85` with any existing row or earlier batch row is rejected. Tune with
   `--idea-threshold F` (0 disables the idea gate).

Nothing is ever validated after it is written. A failed draft is never appended.

**Concurrency is safe by default.** Multiple agents can run `add` / `validate` at the
same time against the same `dataset/` and the same `--work` root: every invocation uses
its own run directory, each manifest cache is guarded by an advisory file lock (a run
that queues behind another prints `waiting: <lock> is held by another run`), and each
category file is read-checked-appended under an exclusive lock (`dataset/.locks/`,
git-ignored), so rows are never lost or interleaved. Each validation group runs one
`blood check`, one `blood lint` and one `blood test`; check-failed drafts skip lint
and tests (the others are rechecked), lint-failed drafts skip the test run, tests
refused on one engine are batched onto the other engine in one run, and code/idea
tokenization happens before the append lock is taken. The idea gate reads every `dataset/*.jsonl` file once per batch
(short title/prompt fields only).

## Coverage

46 category files (41 active, 5 stubbed) and 2500+ rows and growing — language core,
collections, strings, data modeling, generics, errors, JSON, concurrency, algorithms,
IO/filesystem, CLI, config and data formats (TOML, CSV, regex, semver, markdown, plus
YAML, XML, CBOR and MessagePack), logging/tracing, text/URL/UUID/MIME, crypto, numeric/bigint,
randomness, binary encoding, headless UI and TUI, and the deeper 0.0.19 surface:

- **compression** — `std.compress.gzip` / `deflate` / `zstd` round trips, bounded decode, error enums
- **simd** — `std.simd` `u8x16` / `u16x16` / `f32x8` chunk kernels
- **generative_testing** — `std.Tape` replay, `std.gen` service, `sometimes` events
- **performance** — `std.perf` heap counters, `Span` deltas, `Bencher`, `ratio_ci_95`
- **float_math** — `std.f64` functions (hypot, atan2, lerp, smoothstep, exp/log, rounding)
- **unicode_text** — `std.text` grapheme clusters / display width / case fold, `std.utf16`
- **ffi** — `std.ffi` CStr, StringPool, CSize, null pointers, `@export` C ABI functions
- **low_level** — `std.buf`, `std.cell.Cell`, `std.Worklist`, `std.IdSet`
- **data_formats** — `pkg/yaml`, `pkg/xml` scanner/entities, `pkg/cbor`, `pkg/msgpack`
- **exact_math** — `pkg/decimal` rounding/allocate, `pkg/rational`, `pkg/uint` U128/U256

**Stubbed (0 rows, ready to fill):** `text_search` (`pkg/fuzzy`, `pkg/diff`, `pkg/ansi`),
`graph_algorithms` (`pkg/graph`), `routing` (`pkg/trie`), `sketches` (`pkg/sketch`,
`pkg/bitmap`), `token_signing` (`pkg/merkle`, `pkg/jwt`). Verified API notes for each of
these packages are already in `AGENTS.md` §5, so drafts can go straight to `validate`.

Counts by category:

```sh
for f in dataset/*.jsonl; do printf '%-18s %s\n' "$(basename "$f" .jsonl)" "$(wc -l < "$f")"; done
```

## Housekeeping (every agent)

- Keep `examples/` and `dataset/` in sync: one example JSON per appended row, same
  `category`/`slug`.
- Never commit `out/`, `.blood/`, `dataset/.locks/`, probe packages or scratch directories.
- Re-validate a random sample of newly added rows (`validate` on their example JSONs) and
  read a few codes end-to-end before committing.
- Keep this README and `AGENTS.md` accurate when categories or gates change.
