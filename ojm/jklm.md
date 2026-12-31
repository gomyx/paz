# godak

godak is a TypeScript utility that inspects dates and durations for workday breakdown issues and returns a precise exit code.

godak - workday breakdown for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx godak sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
godak [pass] timestamp #1: adding a month to January 31 has no single right answer
godak [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
godak [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
godak [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
godak [repair] timestamp #5: the IANA time zone database changes several times a year
godak [note] timestamp #6: time zone abbreviations like CST are ambiguous across region
godak [pass] timestamp #7: adding a month to January 31 has no single right answer
godak [note] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
godak [note] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
