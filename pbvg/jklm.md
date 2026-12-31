# togeh

togeh is a TypeScript utility that inspects measured quantities for grain rubric issues and returns a precise exit code.

togeh - grain rubric for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx togeh sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
togeh [pass] quantity #1: dimensionless ratios still need a stated base to compare
togeh [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
togeh [note] quantity #3: floating-point rounding makes repeated unit conversion drift
togeh [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
togeh [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
togeh [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
togeh [note] quantity #7: dimensionless ratios still need a stated base to compare
togeh [note] quantity #8: the abbreviation m can mean metre or minute depending on con
togeh [repair] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
