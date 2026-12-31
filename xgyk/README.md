# roxev

roxev is a Python utility that inspects TOML files for inf inventory issues and returns a precise exit code.

roxev - inf inventory for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m roxev sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings.

## Sample output

```
roxev [repair] table #1: inline tables cannot span multiple lines in TOML 1.0
roxev [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
roxev [pass] table #3: a table cannot be defined twice, even with the same keys
roxev [pass] table #4: dotted keys and table headers can define the same table in c
roxev [note] table #5: local date-times carry no offset and are easy to misread as 
roxev [note] table #6: integers are 64-bit, so larger values must be strings
roxev [repair] table #7: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

roxev only handles inf inventory for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
