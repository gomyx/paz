# jegul

jegul is a Python utility that inspects TOML files for keypath sample issues and returns a precise exit code.

jegul - keypath sample for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: inline tables cannot span multiple lines in TOML 1.0. Also, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m jegul sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
jegul [pass] table #1: inline tables cannot span multiple lines in TOML 1.0
jegul [pass] table #2: integers are 64-bit, so larger values must be strings
jegul [note] table #3: local date-times carry no offset and are easy to misread as 
jegul [pass] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
jegul [pass] table #5: a table cannot be defined twice, even with the same keys
jegul [note] table #6: dotted keys and table headers can define the same table in c
jegul [pass] table #7: inline tables cannot span multiple lines in TOML 1.0
jegul [note] table #8: integers are 64-bit, so larger values must be strings
jegul [note] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jegul only handles keypath sample for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
