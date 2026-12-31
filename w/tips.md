# qomoc

qomoc exists because hexcase roster on TOML files kept going wrong in our scripts.

qomoc - hexcase roster for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

It is easy to assume this is solved. It is not: arrays of tables ([[x]]) and plain arrays look similar but behave differently, while integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m qomoc sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
qomoc [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
qomoc [repair] table #2: integers are 64-bit, so larger values must be strings
qomoc [pass] table #3: a table cannot be defined twice, even with the same keys
qomoc [pass] table #4: dotted keys and table headers can define the same table in c
qomoc [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
qomoc [repair] table #6: local date-times carry no offset and are easy to misread as 
qomoc [note] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
qomoc [pass] table #8: integers are 64-bit, so larger values must be strings
qomoc [repair] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qomoc only handles hexcase roster for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
