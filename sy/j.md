# woveq

woveq is a TypeScript utility that inspects measured quantities for yocto scorecard issues and returns a precise exit code.

woveq - yocto scorecard for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx woveq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
woveq [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
woveq [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
woveq [note] quantity #3: floating-point rounding makes repeated unit conversion drift
woveq [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
woveq [note] quantity #5: dimensionless ratios still need a stated base to compare
woveq [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
woveq [note] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
woveq [pass] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
woveq [note] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

woveq only handles yocto scorecard for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
