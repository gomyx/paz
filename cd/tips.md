# qidom

qidom exists because acre tally on measured quantities kept going wrong in our scripts.

qidom - acre tally for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qidom sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
qidom [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
qidom [pass] quantity #2: dimensionless ratios still need a stated base to compare
qidom [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
qidom [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
qidom [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
qidom [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
qidom [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
qidom [pass] quantity #8: dimensionless ratios still need a stated base to compare
qidom [note] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
