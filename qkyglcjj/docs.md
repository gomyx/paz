# dowik

dowik checks dates and durations for standard sweep problems and prints a short, stable report you can diff in CI.

dowik - standard sweep for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dowik sample.time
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
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, adding a month to January 31 has no single right answer.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
dowik [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
dowik [pass] timestamp #2: adding a month to January 31 has no single right answer
dowik [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
dowik [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
dowik [note] timestamp #5: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

dowik only handles standard sweep for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
