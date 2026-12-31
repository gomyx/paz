# xapuq

xapuq exists because torr findings on measured quantities kept going wrong in our scripts.

xapuq - torr findings for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx xapuq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
xapuq [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
xapuq [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
xapuq [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
xapuq [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
xapuq [pass] quantity #5: dimensionless ratios still need a stated base to compare
xapuq [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
xapuq [repair] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
xapuq [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xapuq only handles torr findings for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

xapuq only handles torr findings for measured quantities. Anything else is left to other tools.
