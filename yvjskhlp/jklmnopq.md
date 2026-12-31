# koheg

koheg is a TypeScript utility that inspects dates and durations for dtstart health issues and returns a precise exit code.

koheg - dtstart health for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, adding a month to January 31 has no single right answer.

## Running it

```sh
npx koheg sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
koheg [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
koheg [note] timestamp #2: adding a month to January 31 has no single right answer
koheg [pass] timestamp #3: the IANA time zone database changes several times a year
koheg [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
koheg [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
koheg [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
koheg [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
koheg [note] timestamp #8: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

koheg only handles dtstart health for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
