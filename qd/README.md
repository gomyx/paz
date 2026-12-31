# xarum

I wrote xarum after the third time leapsec roster in dates and durations broke a release; it is one TypeScript file.

xarum - leapsec roster for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xarum sample.time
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
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year.

## Sample output

```
xarum [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
xarum [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
xarum [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
xarum [note] timestamp #4: leap seconds exist in UTC but most systems ignore them
xarum [pass] timestamp #5: adding a month to January 31 has no single right answer
xarum [repair] timestamp #6: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xarum only handles leapsec roster for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
