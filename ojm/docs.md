# gewoc

gewoc exists because svcb catalog on DNS records kept going wrong in our scripts.

gewoc - svcb catalog for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx gewoc sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name.

## Sample output

```
gewoc [note] record #1: TXT records longer than 255 bytes are split into several str
gewoc [repair] record #2: trailing dots make a name absolute; without one it may be co
gewoc [pass] record #3: wildcard records do not match names that exist with other ty
gewoc [note] record #4: SPF allows at most 10 DNS lookups during evaluation
gewoc [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
gewoc [repair] record #6: a CNAME cannot coexist with other records at the same name
gewoc [note] record #7: TXT records longer than 255 bytes are split into several str
gewoc [pass] record #8: trailing dots make a name absolute; without one it may be co
gewoc [repair] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
