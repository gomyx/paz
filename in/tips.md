# xalem

xalem is a TypeScript utility that inspects measured quantities for bar rating issues and returns a precise exit code.

xalem - bar rating for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx xalem sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare.

## Sample output

```
xalem [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
xalem [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
xalem [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
xalem [note] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
xalem [note] quantity #5: US customary and imperial gallons differ by about 20 percent
xalem [repair] quantity #6: dimensionless ratios still need a stated base to compare
xalem [repair] quantity #7: the abbreviation m can mean metre or minute depending on con
xalem [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
xalem [repair] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xalem only handles bar rating for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
