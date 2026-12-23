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
blood build -o out/dataset-pipeline.exe    # build the pipeline
./out/dataset-pipeline.exe help            # usage, schema and gates
./out/dataset-pipeline.exe validate examples/basics/add_numbers.json
./out/dataset-pipeline.exe add examples/basics/add_numbers.json   # validate + append
```

The binary discovers `blood.exe` and clang on Windows automatically; elsewhere set
`BLOOD_BIN` / `BLOOD_CC` or pass `--blood` / `--cc`.

## Adding rows

1. Write a draft JSON at `examples/<category>/<slug>.json` (schema in `AGENTS.md`).
2. Run `./out/dataset-pipeline.exe add examples/<category>/<slug>.json` (or pass many files
   in one batch — drafts are grouped so a batch costs ~1 s per row).
3. The row is appended to `dataset/<category>.jsonl` only if **all five gates pass**:
   input, `blood check`, `blood lint`, deterministic style, and `blood test`
   (at least one test, zero failures, zero refusals).

Nothing is ever validated after it is written. A failed draft is never appended.

## Coverage

31 categories, 122 rows at initial release — language core, collections, strings, data
modeling, generics, errors, JSON, concurrency, algorithms, IO/filesystem, CLI, config and
data formats (TOML, CSV, regex, semver, markdown), logging/tracing, text/URL/UUID/MIME,
crypto, numeric/bigint, randomness, binary encoding, headless UI and TUI.

Counts by category:

```sh
for f in dataset/*.jsonl; do printf '%-18s %s\n' "$(basename "$f" .jsonl)" "$(wc -l < "$f")"; done
```

## Housekeeping (every agent)

- Keep `examples/` and `dataset/` in sync: one example JSON per appended row, same
  `category`/`slug`.
- Never commit `out/`, `.blood/`, probe packages or scratch directories.
- Re-validate a random sample of newly added rows (`validate` on their example JSONs) and
  read a few codes end-to-end before committing.
- Keep this README and `AGENTS.md` accurate when categories or gates change.
