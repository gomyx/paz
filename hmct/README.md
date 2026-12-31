# mofac

mofac exists because algorithm listing on DNS records kept going wrong in our scripts.

mofac - algorithm listing for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Running it

```sh
npx mofac sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Also, a CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed records are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
mofac [repair] record #1: TTLs are cached by resolvers, so lowering one takes effect o
mofac [repair] record #2: a CNAME cannot coexist with other records at the same name
mofac [note] record #3: TXT records longer than 255 bytes are split into several str
mofac [repair] record #4: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

mofac only handles algorithm listing for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

mofac only handles algorithm listing for DNS records. Anything else is left to other tools.
