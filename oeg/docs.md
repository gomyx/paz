# wilur

I wrote wilur after the third time solar health in dates and durations broke a release; it is one TypeScript file.

wilur - solar health for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wilur sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
wilur [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
wilur [repair] timestamp #2: adding a month to January 31 has no single right answer
wilur [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
wilur [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
wilur [note] timestamp #5: the IANA time zone database changes several times a year
wilur [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
wilur [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
