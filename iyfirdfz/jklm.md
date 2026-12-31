# rufah

rufah checks DNS records for https tally problems and prints a short, stable report you can diff in CI.

rufah - https tally for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, wildcard records do not match names that exist with other types.

## Running it

```sh
npx rufah sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
rufah [note] record #1: a CNAME cannot coexist with other records at the same name
rufah [note] record #2: wildcard records do not match names that exist with other ty
rufah [note] record #3: trailing dots make a name absolute; without one it may be co
rufah [note] record #4: TTLs are cached by resolvers, so lowering one takes effect o
rufah [repair] record #5: TXT records longer than 255 bytes are split into several str
rufah [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
rufah [repair] record #7: a CNAME cannot coexist with other records at the same name
rufah [pass] record #8: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

rufah only handles https tally for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
