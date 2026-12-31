# boqaw

I wrote boqaw after the third time mailbomb review in email addresses and headers broke a release; it is one Python file.

boqaw - mailbomb review for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m boqaw sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, header lines must be folded under 998 characters.

## What it catches

- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
boqaw [pass] address #1: internationalized addresses need SMTPUTF8 support end to end
boqaw [pass] address #2: header lines must be folded under 998 characters
boqaw [note] address #3: display names with commas must be quoted
boqaw [repair] address #4: the local part is case-sensitive by spec but almost never in
boqaw [pass] address #5: plus addressing (user+tag) is supported by many providers bu
boqaw [pass] address #6: a valid syntax says nothing about whether the mailbox exists
boqaw [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
boqaw [repair] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

boqaw only handles mailbomb review for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
