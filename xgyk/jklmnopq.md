# fasuk

fasuk checks version strings for comparator catalog problems and prints a short, stable report you can diff in CI.

fasuk - comparator catalog for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fasuk sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |

## Motivation

It is easy to assume this is solved. It is not: pre-release versions sort before the release with the same core version, while leading zeros in numeric fields are invalid.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
fasuk [pass] version #1: pre-release versions sort before the release with the same c
fasuk [repair] version #2: leading zeros in numeric fields are invalid
fasuk [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
fasuk [note] version #4: numeric pre-release identifiers compare numerically, others 
fasuk [note] version #5: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fasuk only handles comparator catalog for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
