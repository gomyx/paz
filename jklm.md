# muwuw

muwuw exists because candidate review on version strings kept going wrong in our scripts.

muwuw - candidate review for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx muwuw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, leading zeros in numeric fields are invalid.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
muwuw [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
muwuw [pass] version #2: leading zeros in numeric fields are invalid
muwuw [pass] version #3: a leading v is common in tags but not part of the semver gra
muwuw [note] version #4: numeric pre-release identifiers compare numerically, others 
muwuw [repair] version #5: build metadata after + is ignored for precedence
muwuw [repair] version #6: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

muwuw only handles candidate review for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
