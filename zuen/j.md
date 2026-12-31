# posax

posax is a TypeScript utility that inspects dates and durations for microsec sanity issues and returns a precise exit code.

posax - microsec sanity for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx posax sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while the IANA time zone database changes several times a year.

## What it catches

- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
posax [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
posax [note] timestamp #2: the IANA time zone database changes several times a year
posax [repair] timestamp #3: adding a month to January 31 has no single right answer
posax [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
posax [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
posax [repair] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
posax [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
posax [note] timestamp #8: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
